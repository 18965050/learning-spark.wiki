## KV Pair
KV Pair参数再构建很多程序时都会用到. 在Java中, 由于没有原生的tuple类型, 可以使用`scala.Tuple2`类型

### transformation
pair rdd的transfor操作和rdd的transformation操作规则一样, 只是其针对的是tuple而不是单个元素
![pair-rdd-transformation-1](attachment/img/3/pair-rdd-transformation-1.png)
![pair-rdd-transformation-2](attachment/img/3/pair-rdd-transformation-2.png)

![pair-rdd-transformation-3](attachment/img/3/pair-rdd-transformation-3.png)

### action
![pair-rdd-action](attachment/img/3/pair-rdd-action.png)

### partition
对于像join这类的操作, 如果不对key进行partition, 其默认会到每个node上去计算key的hash,并发给join进行操作. 
![join-without-partition](attachment/img/3/join-without-partition.png)

但如果我们对上述的userData partition以下:
```scala
val userData = sc.sequenceFile[UserID, UserInfo]("hdfs://...")
.partitionBy(new HashPartitioner(100)) // Create 100 partitions
.persist()
```

其情况就会变为:
![join-with-partition](attachment/img/3/join-with-partition.png)

RDD是否被partition可以通过scala的partitioner属性或java的partitioner()方法获取

有些操作后会自动partition, 比如`cogroup(), groupWith(), join(), leftOuterJoin(), rightOuterJoin(), groupByKey(), reduceByKey(), combineByKey(), partitionBy(), sort(),mapValues() (if the parent RDD has a partitioner), flatMapValues() (if parent has a partitioner), and filter() (if parent has a partitioner)`.但有些操作不会, 比如map(这是由于map后key会变化).
如果一个二元操作的两个操作数key都partition了, 则选择第一个key的partition

除了使用HashPartitioner或RangePartitioner之外, 我们还可以自定义Partitioner, 只需要实现`org.apache.spark.Partitioner`接口即可