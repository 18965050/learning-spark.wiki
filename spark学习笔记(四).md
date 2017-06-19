## load & save

### file format
spark支持多种格式的文件, 包括非结构化的text文件, 半结构化的json和结构化的csv, sequencefile等等

#### text
text文件可通过`SparkContext.textFile()`来加载, 或通过`SparkContext.wholeTextFiles()`来加载某个目录下的所有文件. 保存可通过RDD对象的`saveAsTextFile()`方法

#### json
例子可参考`BasicLoadJson.java`

#### csv和tsv
例子参考`BasicLoadWholeCsv.java`

#### sequencefile
例子参考`BasicLoadSequenceFile.java`和`BasicSaveSequenceFile.java`

#### object file

#### hadoop input & output format
spark支持老式的和新式的Hadoop文件格式api, 分别为`SparkContext.newAPIHadoopFile()`和`SparkContext.hadoopFile()`

#### file compression

### file system
spark支持对多种文件系统的文件加载

#### local
```scala
val rdd = sc.textFile("file:///home/holden/happypandas.gz")
```

#### s3
需要先获取AWS_ACCESS_KEY_ID 和 AWS_SECRET_ACCESS_KEY, 然后以`s3n://`开头进行访问

#### hdfs
以`hdfs://`开头. 注意spark需要和对应的hadoop版本相协同

### database
spark支持从多种数据库加载数据,包括hive,关系型数据库,NoSQL等等

## advanced spark programming

### accumulator
当我们使用spark的函数, 比如`map()`或`filter()`时, 这些函数对应外部变量的使用是拷贝一份, 而不是引用外部函数. 这种情况下, 我们就可以使用accumulator来共享外部变量
```java
final Accumulator<Integer> count = sc.accumulator(0);
rdd.foreach(new VoidFunction<String>() {
	@Override
	public void call(String line) {
		if (line.contains("KK6JKQ")) {
			count.add(1);
		}
	}
});
System.out.println("Lines with 'KK6JKQ': " + count.value());
```

注意, 不要使用accumulator替换action操作. 这是由于运行transformation操作的节点可能崩溃或由于比其他节点慢, 而导致transformation操作会重复在其他节点中运行, 这样, accumulator的值就不准确了. 一般情况下, accumulator用于debug

### broadcast variables
有时候, 一个变量会在多个并行的任务或不同的任务中需要执行. spark默认是将此变量拷贝到每个工作节点中, 这样会非常浪费资源. 这时候, 我们就可以使用broadcast变量了, 其保证只会发送到各个节点一次, 但要求此变量是只读的. 

在拷贝broadcast变量到每个节点需要注意不同的序列化方式引起的性能差异很大.

### mappartition
与map方法类似，map是对rdd中的每一个元素进行操作，而mapPartitions(foreachPartition)则是对rdd中的每个分区的迭代器进行操作。如果在map过程中需要频繁创建额外的对象(例如将rdd中的数据通过jdbc写入数据库,map需要为每个元素创建一个链接而mapPartition为每个partition创建一个链接),则mapPartitions效率比map高的多。

### RDD数字操作
![numeric-rdd-operation](attachment/img/4/numeric-rdd-operation.png)