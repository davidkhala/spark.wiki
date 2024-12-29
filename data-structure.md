# Resilient distributed dataset (RDD)
> Apache Spark 中的核心数据结构是**弹性分布式数据集**。它是Spark在幕后所使用的数据结构

> 在RDD中, data is schemaless。如果要处理schema data，应使用DataFrame和Dataset

- Immutable
RDD 操作分为 Transformation 和 action
- Lazy evaluation: Transformation 执行时，不会麻烦执行器去执行操作，因此与表数据量无关，
  - 只是创建了一个DAG，并优化执行顺序。DAG是Databricks的execution plan
  - 仅当对新的Dataframe执行Action时（比如`display(df)`, `df.count()`, `df.write...`），才会触发执行器


# Spark Dataframe
> 同Pandas或R中的Dataframe虽然类似，但不是一回事
- The only **Recommended** data format
- provided as part of the Spark SQL library


API docs
- [for python](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/dataframe.html)

# Dataset (API)
强类型的Spark Dataframe
- 用于Scala和Java
  - Python和R不支持强类型
- provided as part of the Spark SQL library