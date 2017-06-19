## cluster

spark的集群结构由三部分组成, driver和executor和cluster manager

![cluster-architecture](attachment/img/5/cluster-architecture.png)

### driver
driver用以创建SparkContext,RDD, 执行transformation和action操作. 当driver运行时, 其干两件事:
- 将用户程序转变为task
- 调度executor上的task

### executor
executor运行时, 也干两件事:
- 执行其上的task
- 通过Block Manager缓存执行结果

### cluster manager
其为spark中的一个插件, 用于启动driver和executor. 可以是hadoop yarn, mesos或者spark的standalone集群

#### standalone


### spark-submit
部署一个应用到spark集群可以通过spark-submit脚本来完成.其可以部署java, scala或python任务到hadoop yarn, mesos或spark集群上. 此脚本的使用格式为:
```shell
bin/spark-submit [options] <app jar | python file> [app options]
```

其支持的参数有:
![spark-submit-param-1](attachment/img/5/spark-submit-param-1.png)
![spark-submit-param-2](attachment/img/5/spark-submit-param-2.png)

### standalone部署
事实上, spark standalone集群部署并没有成功. 这个问题困扰了我有一天的时间, 虽然最终未能解决, 但还是写下来, 期待以后能解决掉. 步骤如下:

- 确定集群部署环境
	
|  机器  |  主机名  | master | slave |
| ----- |:-------:| -----:|-----:|
| 192.168.56.101 | centOS1 | Y | N |
| 192.168.56.102 | centOS2 | N | Y |
| 192.168.56.103 | centOS3 | N | Y |

- 安装spark环境, 注意spark的scala编译版本需要和client一致. 这里我使用的是spark-1.3.1-bin-hadoop2.6.tgz. 解压到指定目录下, 设置`$SPARK_HOME`环境变量
- 在`$SPARK_HOME\conf`目录下, 修改如下文件:
	- `spark-env.sh`,修改如下

	```
	export SPARK_DRIVER_MEMORY=512m
	export SPARK_EXECUTOR_MEMORY=256m	
	export SPARK_MASTER_IP=centOS1
	export SPARK_MASTER_PORT=7077
	export SPARK_WORKER_CORES=4
	export SPARK_WORDER_INSTANCES=1
	export SPARK_WORKER_MEMORY=1g
	```

	- `slaves`,修改

	```
	centOS2
	centOS3
	```

- 拷贝至另两个节点,并进行相同的配置
- 运行`$SPARK_HOME/sbin/start-all.sh`,启动

问题在于, 我在这几个节点中运行`pyspark` client并执行RDD操作, 没有任何问题. 但在其他client上运行,会报如下错误:
```java
WARN TaskSchedulerImpl: Initial job has not accepted any resources; check your cluster UI to ensure that workers are registered and have sufficient resources
```

原本认为是资源不足问题, 但无论怎么限制资源使用还是不行.在web-ui界面中也没看出有超出资源使用的问题. 且在部署spark的节点上运行client则没有任何问题. 因此不应该是资源不足的问题. 其他包括IP,域名, 主机名等配置问题都仔细看过, 但此问题依旧存在. 