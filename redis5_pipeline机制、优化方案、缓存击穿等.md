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
