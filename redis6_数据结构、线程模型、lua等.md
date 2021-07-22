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

