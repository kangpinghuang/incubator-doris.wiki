## 已经完成
* 支持上游数据源为hive表/hdfs csv文件的数据导入
* 支持Spark外部资源配置
* 支持全局字典的构建
* 支持分桶，排序，预聚合
* 支持的数据模型，aggregate/unique/duplicate
* 支持的类型，除largeint

## 后续计划
### 性能测试
* bitmap hll类型性能测试及优化，bitmap_union聚合函数优化（wangbo,kangping）
* 与kylin spark、原有的hadoop方式导入比较（wangbo，kangping）
* loading阶段慢，parquet读性能测试（wyb）

### 调度
* Loadstmt中支持hive表多表导入（wyb)
* 支持临时分区导入（wyb)
* standalone cluster模式的spark job（wyb)
* 生产过程中的hive中间表清理（wyb)
* 支持job的resume（wyb)

### 全局字典
* 天粒度的全局字典支持（wangbo)
* fe提交全局字典加锁（wangbo）

### dpp
* 错误数据示例在hdfs上生成一个错误数据的文件，可以供用户下载和查看（kangping）
* 支持schema change，涉及修改列类型（kangping）
* 支持bitmap_hash函数（wangbo）
* 支持largeint（kangping）
* 支持原来的hadoop udf（kangping）
* 支持hdfs其他格式文件导入（kangping）
* 输入数据0行时的支持（wangbo）

// 后面这三个根据性能测试情况看吧
* 多Rollup并行（kangping，wangbo）
* 单tablet过大时，拆分子桶并行落盘（kangping，wangbo）
* 使用Rdd计算代替基于spark sql的dataframe计算（spark sql如果有性能问题的话）(kangping，wangbo)

### wangbo Todo List
1 导入性能优化 [0518~0529]
   * 对比Kylin
   * 优化bitmap/hll

2 fe提交全局字典加锁[2 week]，前置依赖->调度框架稳定

3 天粒度的全局字典支持 [2 week]

### wyb Todo List
1. loading阶段慢，parquet读性能测试 [1-2天]

2. Loadstmt中支持hive表多表导入 [1-2天]

3. FE调度部分提pr [1-2天]

4. BE push部分提pr [1天]

### xuyang Todo List
1. 对比spark导入和hadoop导入的性能 [1-2天]

    使用ssb测试数据集，sf设定为1， 10， 100等不同粒度进行导入对比

    使用厂内环境与相同的资源，对比导入数据的正确性、耗时

2. 排查并修复验证spark导入过程中发现的异常[1 week]

    使用partition key时出现的空指针错误 [完成]

    有bigint类型且导入值较大时报错 [不支持largeint]

    导入表为单分区表时报错Field "XX" does not exist [等待replace类型合入]

    表设置多副本导入时发现副本不一致 [完成]

3. Dpp功能验证[2 week]
   
    验证spark分桶结果与doris分桶结果的一致性，以及数据是否被正确分配至桶

    验证spark构建rollup tree的结果正确性

    验证统计错误行、过滤行的counter是否能返回fe并展现给用户