# 已经完成
* 支持上游数据源为hive表/HDFS文件的Spark Load数据导入
* 支持Spark Cluster参数（增删改）
* 支持全局字典的构建
* 支持分桶，排序，预聚合
* 支持Fe提交Spark Load任务
* bitmap_dict和to_bitmap函数支持（wyb）
* 支持的数据模型,aggregate/unique/duplicate

# 未完成
## 合入前需完成
* mapping columns
* hadoop udf
* date/datetime/decimal/largeint
* SparkDpp写hdfs幂等操作

## 后续计划
### 调度
* 生产过程中的中间表和etl生成的parquet文件清理（wangbo、wyb）
* spark standalone cluster模式的job提交有问题（wyb）
* 支持临时分区导入（wyb）
* 支持job的resume

### 全局字典
* 天粒度的全局字典支持(wangbo)
* fe提交全局字典加锁(wangbo)

### dpp
* 错误数据示例（打在err log或者使用LoadErrorHub）
   (chenmingyu):LoadErrorHub 功能使用起来比较繁琐，这里建议能否直接在hdfs上生成一个错误数据的文件，可以供用户下载和查看？
* 支持schema change（修改列类型）
* SparkDpp支持max_filter_ratio
* 支持bitmap_hash(wangbo)
* bitmap_union聚合函数的优化
* 支持负导入
* 输入数据0行时的支持(wangbo)
* 使用Rdd计算代替基于spark sql的dataframe计算(wangbo)
* 多Rollup并行（wangbo）
* 单tablet过大时，拆分子桶并行落盘
* largeint的支持