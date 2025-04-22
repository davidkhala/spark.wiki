Welcome to the spark wiki!

Spark was Contributed to Apache in 2013
# 运行原理
>在单台计算机上运行Spark几乎在任何情况下都不是好主意
- 设计上与DuckDB完全相反
- 属于MPP, MapReduce
  - > Spark uses a "divide and conquer" approach
  - > 如果将工作分成很小的片段，在调度上花费的时间将超过在完成实际工作上花费的时间
  - 一个经验法则是每个CPU core 3~4个任务
- > 实在不擅长执行大型 dataset join
>Spark 本身不复制数据，而是由存储层负责处理

> Spark 并不适合充当运营系统的平台(operation data)

# Components
Apache Spark 提供了4个组件
- Spark Streaming
- Spark MLlib
- Spark GraphX
- Spark SQL
