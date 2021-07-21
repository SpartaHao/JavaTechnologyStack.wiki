## 29. Redis的pipeline机制有了解过？集群下怎么实现？
• pipeline即管道的意思，在Redis中，它表示的是**一次性执行多条命令**。一次请求/响应服务器能实现处理新的请求，即使旧的请求还未被响应。这样就可以**将多个命令发送到服务器，而不用等待回复，最后在一个步骤中读取该答复**。pipeline模式能够极大的降低耗时。

在原生模式下，每执行一次redis命令，都需要经过**发送命令(I/O)、执行命令(内存)和返回结果(I/O)**)三个阶段。其中，**主要耗时在发送命令与返回结果**。

**在pipeline模式下，一次性执行多条命令，而不等待上一条命令执行的结果，只需要一次发送命令和一次返回结果**。不仅减少了RTT（Round Time Trip），同时也减少了IO调用次数（IO调用涉及到用户态到内核态之间的切换）。如下图：

要支持Pipeline，其实既要服务端的支持，也要客户端支持。对于服务端来说，所需要的是能够处理一个客户端通过同一个TCP连接发来的多个命令，可以理解为，这里将多个命令切分，和处理单个命令一样（之前老生常谈的黏包现象），Redis就是这样处理的。而客户端，则是要将多个命令缓存起来，缓冲区满了就发送，然后再写缓冲，最后才处理Redis的应答。

注意事项:
• 原生模式的每个操作都是原子操作；**pipeline模式的操作是非原子性**的。
• 为了保证pipeline的批量操作的原子性，可以通过Redis提供的简单事务控制命令multi和exec进行控制。
• 因为Redis是单线程的，如果单操作耗时太长会阻塞后续请求，所以**要控制每次pipeline处理的命令数量，防止执行时间太长**。

### 实现方式：
`//Jedis 获取pipeline`

`Pipeline pipeline = jedis.pipelined();`

`for (int i = 0; i < size; i++) {`

            `pipeline.zadd(zSetKey + i, i, String.valueOf(i));`

            `pipeline.zadd(zSetKey, i + 1, String.valueOf(i + 1));`

        `}`

`pipeline.sync();`

***

`//redisson pipeline`

`RBatch redisBatch = redisson.createBatch();`

`for (int i = 0; i < size; i++) {`

            `redisBatch.getScoredSortedSet(zSetKey + i).addAsync(i,String.valueOf(i));`

            `redisBatch.getScoredSortedSet(zSetKey).addAsync(i + 1,String.valueOf(i + 1));`

        `}`

`redisBatch.execute();`

### 集群实现方式：
Redis的pipeline是一种效果很明显的加快获取数据速度的手段，但是有一个缺点, 我们**一旦使用了Redis的Cluster集群, 就没有办法对整个集群使用Pipeline功能**。去查了JedisCluster的文档，并没有发现提供有像Jedis一样的获取Pipeline对象的 pipelined()方法。**因为Redis的Pipeline的原理是在一个连接中持续的进行命令发送, 需要持有一个稳定的连接，但是一旦使用了集群, 我们每个连接只能连接一个Node节点, 可是Pipeline中发送的数据键的数据落点未必会落到我们当前连接的集群节点上去**，那经过Pipeline发送过去的key就很明显不能正确的拿到内容。

### 如何基于JedisCluster扩展pipeline？
####设计思路
1. 首先要根据key计算出此次pipeline会使用到的节点对应的连接（也就是jedis对象，通常每个节点对应一个Pool）。
1. 相同槽位的key，使用同一个jedis.pipeline去执行命令。
1. 合并此次pipeline所有的response返回。
1. 连接释放返回到池中。

也就是将一个JedisCluster下的pipeline分解为每个单节点下独立的jedisPipeline操作，最后合并response返回。具体实现就是通过JedisCluster CRC16.getSlot(key)计算key的slot值，通过每个节点的slot分布，就知道了哪些key应该在哪些节点上。再获取这个节点的JedisPool就可以使用pipeline进行读写了。

参考文件：

https://blog.csdn.net/hanchao5272/article/details/99721068

## 30. 常见的Redis的优化方案？
### 非必须的情况下关闭持久化
最有效的提高 Redis 性能的方案就是在没有必要开启持久化的情况下，关闭 Redis 的持久化功能，这样每次对 Redis 的操作就无需进行 IO 磁盘写入了，因此性能会提升很多。

### 缩短键值对的存储长度
在 key 不变的情况下，value 值越大操作效率越慢，因为 Redis 对于同一种数据类型会使用不同的内部编码进行存储，比如字符串的内部编码就有三种：int（整数编码）、raw（优化内存分配的字符串编码）、embstr（动态字符串编码），这是因为 Redis 的作者是想通过不同编码实现效率和空间的平衡，然而数据量越大使用的内部编码就越复杂，而越是复杂的内部编码存储的性能就越低。

这还只是写入时的速度，当键值对内容较大时，还会带来另外几个问题：
* 内容越大需要的持久化时间就越长，需要挂起的时间越长，Redis 的性能就会越低；
* 内容越大在网络上传输的内容就越多，需要的时间就越长，整体的运行速度就越低；
* 内容越大占用的内存就越多，就会更频繁的触发内存淘汰机制，从而给 Redis 带来了更多的运行负担。

因此**在保证完整语义的同时，我们要尽量的缩短键值对的存储长度，必要时要对数据进行序列化和压缩再存储**，以 Java 为例，序列化我们可以使用 protostuff 或 kryo，压缩我们可以使用 snappy。

### 不使用耗时长的 Redis 命令
* 避免使用 keys 命令； keys *, 这个命令是阻塞的，即操作执行期间，其它任何命令在你的实例中都无法执行。当redis中key数据量小时到无所谓，数据量大就很糟糕了。所以我们应该避免去使用这个命令。可以使用 scan 命令进行分批的，游标式的遍历。
* 通过机制严格控制 Hash、Set、Sorted Set 等结构的数据大小；
* 将排序、并集、交集等操作放在客户端执行，以减少 Redis 服务器运行压力；
* 删除 (del) 一个大数据的时候，可能会需要很长时间，所以建议用异步删除的方式 unlink，它会启动一个新的线程来删除目标数据，而不阻塞 Redis 的主线程。

### 想要一次添加多条数据的时候可以使用管道

### 主从复制不要用图状结构，用单向链表结构更稳定
即主从关系为：Master<--Slave1<--Slave2<--Slave3.......，这样的结构也方便解决单点故障问题，实现Slave对Master的替换，也即，如果Master挂了，可以立马启用Slave1做Master，其他不变，master稳定性更高

### SLOWLOG [get/reset/len]
> * slowlog-log-slower-than 它决定要对执行时间大于多少微秒(microsecond，1秒 = 1,000,000 微秒)的命令进行记录。
> * slowlog-max-len 它决定 slowlog 最多能保存多少条日志，当发现redis性能下降的时候可以查看下是哪些命令导致的。

参考文件：

https://www.jianshu.com/p/02c889c72203

https://blog.csdn.net/weixin_44098139/article/details/88972180

## 31. Redis如何做内存优化？
1. 可以好好利用Hash,list,sorted set,set等集合类型数据，因为通常情况下很多小的Key-Value可以用更紧凑的方式存放到一起。**尽可能使用散列表**（hashes），散列表使用的内存非常小，所以你应该尽可能的将你的数据模型抽象到一个散列表里面。比如你的 web 系统中有一个用户对象，不要为这个用户的名称，姓氏，邮箱，密码设置单独的 key,而是应该把这个用户的所有信息存储到一张散列表里面。
1. 设置key有效期；我们应该尽可能的利用key有效期。比如一些临时数据（短信校验码），过了有效期Redis就会自动为你清除！
1. 选择合适的回收策略；如果对key设置了超时的话，建议使用volatile-lru策略，否则的话可以考虑使用allkeys-lru
1. 使用bit位级别操作和byte字节级别操作来减少不必要的内存使用
> bit位级别操作：GETRANGE, SETRANGE, GETBIT and SETBIT

> byte字节级别操作：GETRANGE and SETRANGE
