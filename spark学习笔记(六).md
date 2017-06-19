## tuning & debug

### 配置
spark应用的配置有如下几种方式:
- `SparkConf`
	```java
	SparkConf conf = new SparkConf();
	conf.set("spark.app.name", "My Spark App");
	conf.set("spark.master", "local[4]");
	conf.set("spark.ui.port", "36000"); // Override the default port

	// Create a SparkContext with this configuration
	JavaSparkContext sc = JavaSparkContext(conf);
	```

- 通过`spark-submit`脚本提交任务时可通过`--conf`来进行配置
	```shell
	bin/spark-submit \
	--class com.example.MyApp \
	--master local[4] \
	--name "My Spark App" \
	--conf spark.ui.port=36000 \
	myApp.jar
	```

- 通过`spark-submit`指定的配置文件. 其默认的配置文件为`$SPARK_HOME/conf/spark-defaults.conf`. 可通过`--properties-file`来指定加载的配置文件, 并在此配置文件中配置

优先级顺序为`SparkConf > spark submit指定参数 > spark submit指定配置文件`

一些常用的配置项为:
![spark-conf-1](attachment/img/6/spark-conf-1.png)
![spark-conf-2](attachment/img/6/spark-conf-2.png)

### job, task和stage
spark在执行任务时, 分为如下几个步骤:
- 用户代码定义一个DAG(无回路有向图)的RDD集合
- action操作将DAG转换为执行计划
- 任务在集群中被调度和执行
- 