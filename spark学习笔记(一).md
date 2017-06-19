## 介绍

spark是一个快速和广泛的集群计算平台

### 整体介绍
![spark-stack](attachment/img/1/spark-stack.png)

- spark core: spark的基本功能组成, 包括任务调度, 内存管理, 异常恢复,与存储系统交互等等. 也是RDD(Resilient Distributed Datasets)API提供者. RDD是可跨越多个计算节点进行并行计算的item集合
- spark sql: 用sql语句查询结构化数据. 数据源可以是Hive tables,Parquet,JSON等等. 其用于取代shark项目
- spark stream: 用于数据流处理
- MLlib: 机器学习库. MLlib提供了很多机器学习算法,包括分类,回归,簇集,过滤,模型评估和数据导入等. 也包含一些低阶的机器学习原语, 比如梯度下降优化算法等等
- graphx: 图库. 用于图形的并行计算.

### 为什么使用spark
spark可被用于量大分类: 数据科学(data science)和数据应用(data application)

## 安装
spark standalone安装非常简单. 
- 从官网下载某个版本的安装包(这里我使用的是spark-1.2.0-bin-hadoop2.4.tgz)
- 解压并设置环境变量`SPARK_HOME`
- spark支持多种语言的client. 比如如果要使用pyspark,则需要安装python2.7的版本

```python
lines = sc.textFile("README.md")
lines.count()
lines.first()
```