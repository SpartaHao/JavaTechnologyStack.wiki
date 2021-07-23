## 36. Hyperloglog有使用过？为什么使用HyperLogLog而不是set或者bitmap？怎么实现的？
### Hyperloglog简介
**基数统计: 通常来统计一个集合中不重复的元素个数。HyperLogLog为实现一种基数统计的算法**，redis采用HyperLogLog来进行基数统计。

应用场景
* 统计某个网站的的UV（独立用户访问量）
* 统计网站的日活、月活

### 和set与bitmap对比
如果我们使用set来进行基数统计，那么假设每一个元素大小为32Bit(2^24 ≈ 1600万; 2^32 ≈ 42亿)，
假设我们存储1亿个不重复的元素那么我们需要 100 000 000 * 32 /8/1024/1024 ≈ 381MB;
如果我们用bitmap来进行基数统计,每个元素对应一位(bit),假设我们存储1亿个不重复的元素那么我们需要
100 000 000 /8/1024/1024 ≈ 12MB;
然而我们**使用HyperLogLog, 一个键占用的内容空间是12KB，并且这个键可以处理海量数据，只需要12K内存就能统计2^64个数据**。

* 也就是说HyperLogLog的场景是海量数据，可以忍受0.81%误差的场景。
* 而bitmap（位图）是元素连续的(自增的用户主键id)，数据量不大，不能忍受误差。
* set的元素没有规律，数据量不大，不能忍受误差，并且需要返回实际的单个元素。

### 实现原理
这个很复杂，简单来说是以**伯努利实验**的原理为基础，不同的value在存入时，会被hash成64bit的比特字符串，前14位用来分桶(通过调和平均数降低误差)，后50位用来计算k_max,然后通过一定的运算计算出统计值

### Redis HyperLogLog 命令
* PFADD key element [element ...]

添加指定元素到 HyperLogLog 中。

* PFCOUNT key [key ...]

返回给定 HyperLogLog 的基数估算值。

* PFMERGE destkey sourcekey [sourcekey ...]

将多个 HyperLogLog 合并为一个 HyperLogLog

## 37. Redis线程模型（reactor模型/IO多路复用模型）
Redis基于Reactor模式开发了网络事件处理器，这个处理器被称为**文件事件处理器（file event handler）。它的组成结构为4部分：多个套接字、IO多路复用程序、文件事件分派器、事件处理器**。因为文件事件分派器队列的消费是单线程的，所以Redis才叫单线程模型。epoll监听事件是操作系统层面的。

![reactor](https://img2020.cnblogs.com/blog/1140467/202007/1140467-20200701171414676-262569387.png)
文件事件处理器使用 I/O 多路复用（multiplexing）程序来同时监听多个套接字， 并根据套接字目前执行的任务来为套接字关联不同的事件处理器。**IO即为网络I/O，多路即为多个TCP连接，复用即为共用一个线程或者进程，模型最大的优势是系统开销小，不必创建也不必维护过多的线程或进程**。

当被监听的套接字准备好执行连接应答（accept）、读取（read）、写入（write）、关闭（close）等操作时， 与操作相对应的文件事件就会产生， 这时文件事件处理器就会调用套接字之前关联好的事件处理器来处理这些事件。 虽然文件事件处理器以单线程方式运行， 但通过使用 I/O 多路复用程序来监听多个套接字， 文件事件处理器既实现了高性能的网络通信模型， 又可以很好地与 redis 服务器中其他同样以单线程方式运行的模块进行对接， 这保持了 Redis 内部单线程设计的简单性。

IO多路复用是经典的Reactor设计模式，核心是可以同时处理多个连接请求。Redis支持select/poll/epoll-这三种机制，**默认使用epoll机制**。

### 客户端与redis进行通信大致流程：
1. 首先在**redis启动初始化的时候，redis会先将事件处理器中的连接应答处理器和AE_READABLE事件关联起来**;

1. 如果客户端向redis发起连接，会产生AE_READABLE事件(步骤A)，产生该事件后会被IO多路复用程序监听到(步骤B)，然后IO多路复用程序会把监听到的socket信息放入到队列中(步骤C)，事件分配器每次从队列中取出一个socket(步骤D)，然后事件分派器把socket给对应的事件处理器(步骤E)。由于连接应答处理器和AE_READABLE事件在redis初始化的时候已经关联起来，所以由连接应答处理器来处理跟客户端建立连接，然后**通过ServerSocket创建一个与客户端一对一对应的socket**，如叫socket01，**同时将这个socket01的AE_READABLE事件和命令请求处理器关联起来**。

![reactor](https://img2020.cnblogs.com/blog/1140467/202007/1140467-20200701171506622-1116916682.png)  
1. 当客户端向redis发生请求时(读、写操作)，首先就会在对应的socket如socket01上会产生AE_READABLE事件(步骤A)，产生该事件后会被IO多路复用程序监听到(步骤B)，然后IO多路复用程序会把监听到的socket信息放入到队列中(步骤C)，事件分配器每次从队列中取出一个socket(步骤D)，然后事件分派器把socket给对应的事件处理器(步骤E)。由于命令处理器和socket01的AE_READABLE事件关联起来了，然后对应的命令请求处理器来处理。这个命令请求处理器会从事件分配器传递过来的socket01上读取相关的数据，如何执行相应的读写处理。操作执行完之后，redis就会将准备好相应的响应数据(如你在redis客户端输入 set a 123回车时会看到响应ok)，并**将socket01的AE_WRITABLE事件和命令回复处理器关联起来**。

![reactor](https://img2020.cnblogs.com/blog/1140467/202007/1140467-20200701171521810-1791305196.png)  
1. 当客户端会查询redis是否完成相应的操作，就会在socket01上产生一个AE_WRITABLE事件，会由对应的命令回复处理器来处理，就是将准备好的相应数据写入socket01(由于socket连接是双向的),返回给客户端，如读操作，客户端会显示ok。

![reactor](https://img2020.cnblogs.com/blog/1140467/202007/1140467-20200701171532563-480655141.png)  

1. **如果命令回复处理器执行完成后，就会删除这个socket01的AE_WRITABLE事件和命令回复处理器的关联**。

1. 这样客户端就和redis进行了一次通信。由于连接应答处理器执行一次就够了，如果客户端再次进行操作就会由命令请求处理器来处理，反复执行。

参考文件：

https://www.cnblogs.com/lm970585581/p/13220299.html

https://www.cnblogs.com/gxyandwmm/p/13056487.html


## 38. Redis结合lua有什么作用？Eval和evalsha的区别？
Lua是一种功能强大，高效，轻量级，可嵌入的脚本语言。其设计目的是为了嵌入应用程序中，从而为应用程序提供灵活的扩展和定制功能。Lua由标准C编写而成，几乎在所有操作系统和平台上都可以编译，运行。Lua并没有提供强大的库，这是由它的定位决定的。所以Lua不适合作为开发独立应用程序的语言。redis中Lua 脚本功能是 Reids 2.6 版本的最大亮点， **通过内嵌对 Lua 环境的支持， Redis 解决了长久以来不能高效地处理 CAS （check-and-set）命令的缺点， 并且可以通过组合使用多个命令**， 轻松实现以前很难实现或者不能高效实现的模式。  

>redis中lua脚本应用：使用lua脚本实现分布式锁的释放。如：
String script = "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end";

### redis中引入lua的优势：
1. **减少网络开销**：可以将多个请求通过脚本的形式一次发送，减少网络时延和请求次数。
1. **原子性的操作**：Redis会将整个脚本作为一个整体执行，中间不会被其他命令插入。因此在编写脚本的过程中无需担心会出现竞态条件，无需使用事务。
1. **代码复用**：客户端发送的脚步会永久存在redis中，这样，其他客户端可以复用这一脚本来完成相同的逻辑。
1. 速度快：与其它语言的性能比较, 还有一个 JIT编译器可以显著地提高多数任务的性能; 对于那些仍然对性能不满意的人, 可以把关键部分使用C实现, 然后与其集成, 这样还可以享受其它方面的好处。
1. 可以移植：只要是有ANSI C 编译器的平台都可以编译，你可以看到它可以在几乎所有的平台上运行:从 Windows 到Linux，同样Mac平台也没问题, 再到移动平台、游戏主机，甚至浏览器也可以完美使用 (翻译成JavaScript).
1. 源码小巧：20000行C代码，可以编译进182K的可执行文件，加载快，运行快。

### redis和lua整合详解：
#### 1、调用Lua脚本的语法：

   `$ redis-cli --eval path/to/redis.lua KEYS[1] KEYS[2] , ARGV[1] ARGV[2] ...`

    --eval，告诉redis-cli读取并运行后面的lua脚本
    path/to/redis.lua，是lua脚本的位置
    KEYS[1] KEYS[2]，是要操作的键，可以指定多个，在lua脚本中通过KEYS[1], KEYS[2]获取
    ARGV[1] ARGV[2]，参数，在lua脚本中通过ARGV[1], ARGV[2]获取。
    注意： KEYS和ARGV中间的 ',' 两边的空格，不能省略。

#### 2、在脚本中调用redis命令

   在脚本中可以使用redis.call函数调用Redis命令

   `redis.call('set', 'foo', 'bar')`

   `local value=redis.call('get', 'foo') --value的值为bar`

   redis.call函数的返回值就是Redis命令的执行结果。**redis还提供了redis.pcall函数，功能与redis.call相同，唯一的区别是当命令执行出错时，redis.pcall会记录错误并继续执行，而redis.call会直接返回错误，不会继续执行**。在脚本中可以使用return语句将值返回给客户端，如果没有执行return语句则默认返回nil

#### 3、脚本相关命令

   EVAL语法： eval script numkeys key [key ...] arg [arg ...]

>    通过key和arg这两类参数向脚本传递数据，它们的值在脚本中分别使用KEYS和ARGV两个表类型的全局变量访问。

>    script： 是lua脚本

>    numkeys：表示有几个key，分别是KEYS[1],KEYS[2]...，如果有值，从第numkeys+1个开始就是参数值，ARGV[1],ARGV[2]...

   注意： EVAL命令依据参数numkeys来将其后面的所有参数分别存入脚本中KEYS和ARGV两个table类型的全局变量。当脚本不需要任何参数时，也不能省略这个参数(设为0)

`ep:`
`192.168.127.128:6379>eval "return redis.call('set',KEYS[1],ARGV[1])" 1 name liulei`

`OK`

#### 4、 EVALSHA命令
在脚本比较长的情况下，如果每次调用脚本都需要将整个脚本传给Redis会占用较多的带宽。为了解决这个问题，Redis提供了**EVALSHA命令，允许开发者通过脚本内容的SHA1摘要来执行脚本，该命令的用法和EVAL一样，只不过是将脚本内容替换成脚本内容的SHA1摘要**。  
Redis在执行EVAL命令时会计算脚本的SHA1摘要并记录在脚本缓存中，**执行EVALSHA命令时Redis会根据提供的摘要从脚本缓存中查找对应的脚本内容**，如果找到了则执行脚本，否则会返回错误："NOSCRIPT No matching script. Please use EVAL."

在程序中使用EVALSHA命令的一般流程如下。  
1）、先计算脚本的SHA1摘要，并使用EVALSHA命令执行脚本。  
2）、获得返回值，如果返回“NOSCRIPT”错误则使用EVAL命令重新执行脚本。  
虽然这一流程略显麻烦，但值得庆幸的是很多编程语言的Redis客户端都会代替开发者完成这一流程。**执行EVAL命令时，先尝试执行EVALSHA命令，如果失败了才会执行EVAL命令**。

SCRIPTLOAD "lua-script"  将脚本加入缓存，但不执行， 返回：脚本的SHA1摘要  
SCRIPT EXISTS lua-script-sha1   判断脚本是否已被缓存

#### 5、 SCRIPT FLUSH（该命令不区分大小写）
清空脚本缓存，redis将脚本的SHA1摘要加入到脚本缓存后会永久保留，不会删除，但可以手动使用**SCRIPT FLUSH命令清除脚本缓存**。
#### 6、SCRIPT KILL（该命令不区分大小写）
强制终止当前脚本的执行。 但是，如果当前执行的脚步对redis的数据进行了写操作，则SCRIPT KILL命令不会终止脚本的运行，以防止脚本只执行了一部分。脚本中的所有命令，要么都执行，要么都不执行。
#### 7、lua-time-limit 5000（redis.conf配置文件中）
为了防止某个脚本执行时间过长导致Redis无法提供服务（比如陷入死循环），**Redis提供了lua-time-limit参数限制脚本的最长运行时间，默认为5秒钟。当脚本运行时间超过这一限制后，Redis将开始接受其他命令但不会执行**（以确保脚本的原子性，因为此时脚本并没有被终止），而是会返回“BUSY”错误。
