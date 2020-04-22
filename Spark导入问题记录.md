# 已经完成

# 未完成
合入前需完成：
* mapping columns和几个hadoop udf
* date/datetime/decimal/largeint
* bitmap_union聚合函数的优化
* bitmap_dict和to_bitmap支持（wyb）
* SparkDpp写hdfs幂等操作

后续计划：
* 生产过程中的中间表和etl生成的parquet文件清理（wangbo、wyb）
* fe提交全局字典加锁(wangbo)
* Spark Load导入支持schema change
* spark standalone cluster模式的job提交有问题（wyb）
* 天粒度的全局字典支持(wangbo)