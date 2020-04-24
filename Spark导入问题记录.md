# 已经完成
* 支持上游数据源为hive表/HDFS文件的Spark Load数据导入
* 支持Spark Cluster参数（增删改）
* 支持全局字典的构建
* 支持分桶，排序，预聚合
* 支持Fe提交Spark Load任务
* bitmap_dict和to_bitmap函数支持（wyb）

# 未完成
合入前需完成：
* mapping columns
* hadoop udf
* date/datetime/decimal/largeint
* SparkDpp写hdfs幂等操作

后续计划：
* 生产过程中的中间表和etl生成的parquet文件清理（wangbo、wyb）
* fe提交全局字典加锁(wangbo)
* Spark Load导入支持schema change
* spark standalone cluster模式的job提交有问题（wyb）
* 天粒度的全局字典支持(wangbo)
* SparkDpp支持max_filter_ratio
* 支持bitmap_hash(wangbo)
* 支持临时分区导入（wyb）
* bitmap_union聚合函数的优化
* 支持负导入