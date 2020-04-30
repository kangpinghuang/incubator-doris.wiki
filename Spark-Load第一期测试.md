# 测试背景
代码初次合并提交pr前的测试，主要是对已开发的功能完成校验，主要包括以下功能点
* 支持上游数据源为单表hive表，导入单表的doris表
* 支持上游数据源为hdfs，导入多张doris的表
* 支持在Spark作业中进行分桶，排序与聚合
* 支持数据类型boolean/tinyint/short/int/bigint/largeint/double/float/decimal/date/datetime/hll/bitmap
* 支持聚合函数sum/max/min/bitmap_union/hll_union/replace/replace_if_not_null
* 支持的数据模型aggregate/duplicate/unique

本次测试暂不支持的功能点以及后续规划详见[Spark Load功能支持文档](https://github.com/kangpinghuang/incubator-doris/wiki/Spark-Load%E5%8A%9F%E8%83%BD%E6%94%AF%E6%8C%81%E6%96%87%E6%A1%A3)

# 基本流程
## 测试目标
主要验证本次开发的功能可用性
## FE用户接口（已测完）
1. etl cluster增删测试（不支持改）
2. job cancel测试
    * 提交一个load job，当处于pending阶段时cancel该任务，预期job处于cancelled状态
    * 提交一个load job，当处于etl阶段时cancel该任务，预期job处于cancel状态，且对应spark任务也处于cancelled的状态
    * 提交一个load job，当处于loading阶段时cancel该任务，预期job状态cancelled状态，且doris表没有新增数据
3. spark参数指定
    每次提交load job时，指定spark运行时参数（包括内存executor等），查看spark作业该参数是否生效
4. 场景支持测试，以下测试表结构可以比较简单，不需要覆盖全量的数据类型和聚合类型，只验证基本流程是否可以走通
    * 指定上游数据源为hive表但不指定全局字典字段
         * 预期数据可以导入成功，导入数据可查
    * 指定上游数据源为hive表且指定全局字典字段
        * 预期数据可以导入成功，导入数据可查
    * 指定上游数据源为hdfs文件但不指定全局字典字段
         * 预期数据可以导入成功，导入数据可查
    * 指定上游数据源为hdfs文件同时指定全局字典字段
         * 处理PENDING状态的时候报错，任务取消
5. 持久化测试
    * 分别在spark load job状态处于pending/loading/cancelled/finished状态下对fe进行多次重启，触发checkpoint
    * 预期重启之后任务状态正常，且可以继续正常执行
   

## Spark dpp测试

1. 数据类型与聚合类型测试

    1.1 上游数据源指定为hdfs
    * key列指定全量的数据类型，value列指定sum/max/min/replace/replace_if_not_null/hll
    * 提交load stmt，预期可以构建成功，且数据可查，sql结果正确

    1.2 上游数据源指定为hive表
    * key列指定全量的数据类型，value列指定sum/max/min/replace/replace_if_not_null/hll/bitmap
    * 提交load stmt，预期可以构建成功，且数据可查，sql结果与hive表结果一致

    1.3 null的支持
    * 包括从hdfs 和 hive表导入
    * key列指定全量的数据类型，value列指定sum/max/min/replace/replace_if_not_null/hll/bitmap
    * 提交load stmt，预期可以构建成功，且数据可查，sql结果正确

2. rollup与分区测试

    2.1 新建包含多个rollup的doris表，rollup的设计要覆盖以下几种case
    * 分层结构，每层若干个rollup，下一层可以由上一层计算出
    * 分层结构，且多分支，rollup的顶点可能有多个
    * 每个rollup都可以通过sql命中，从而方便数据的验证
    
    2.2 测试的数据类型和聚合类型全量
    
    2.3 测试的表需要包括分区表和非分区表
    
    2.4 预期产出，构建可以成功，doris各个rollup的查询结果和hive数据能够保持一致

3. 其他模型测试
   
    3.1 duplicate模型测试，schema需要包含全量的数据类型，执行导入操作。包含分区表和非分区表
    3.2 unique模型测试，schema列和value列都需要指定全量的数据类型，然后执行导入操作。包含分区表和非分区表

4. 数据源为hdfs时，导入多张doris表的测试
    * 新建多张doris表，schema任意
    * 在一次导入任务中，完成对于多张这样的表的导入

## 全局字典模块
1. 指定上游hive表名与字典列，提交load statement
    * 预期产出
        * 可以生成一张全局字典表
        * 可以生成一张hive中间表，该表的去重列类型为string，存储的值应该为编码后的int值

2. 指定mapside join字段，提交load statement
    * 预期产出
        * 对hive中间表进行编码时，使用map side join而不是shuffle join

3. 并行执行测试
    * 指定抽取去重字段阶段的并行度
        * 指定构建全局字典过程的并行度
        * 指定字典编码过程使用单条sql完成
    * 预期产出
        * 可以在spark作业中观察到，抽取去重值阶段多个spark sql同时运行
        * 构建全局字典过程，多个spark sql同时运行
        * 字典编码过程使用单个spark sql完成

# 全量流程测试
## 测试目标
验证新引入的功能是否能和已有功能一起正常工作
## 测试用例
1. 分区删除验证。在提交Spark作业之后，执行以下分区删除操作
    * 删除本次导入的部分分区，那么预期作业应该执行成功，未删除分区的数据可以正常导入
    * 删除本次导入的全量分区，那么预期作业可以自动cancel
    * 删除的分区不在本次导入的范围内，那么预期可以正确执行

2. rollup删除验证。在提交Spark作业之后，执行以下删除rollup的操作
    * 删除本次导入的部分rollup，那么预期作业可以执行成功，未删除的rollup可查可导入
    * 删除本地导入的表，那么预期spark作业可以自动cancel
3. 导入的过程中添加删除bitmap index
4. 正在进行schema change的表导入（目前部分支持）
5. 导入的时候副本均衡流程是否正常

# 异常流程
1. 字段存在空值时的测试
    * bitmap列输入存在空值的测试，预期可以构建成功，且查询结果和hive表一致。
    * replace_if_not_null列输入存在空值时进行测试，预期可以构建成功，预期可以查询成功。

2. Spark Load时FE主从切换，验证导入是否可以成功

3. Loading阶段停掉BE，验证Job是否可以正常结束（比如超时自动cancel，重启be导入成功）

4. Loading节点停掉broker，验证Job是否可以正常结束（比如超时自动cancel，重启broker导入成功）

# 性能测试
## 测试目标
主要和现有的导入流程做对比，预期目标为Spark load在大数据量（10G+）性能比现有的导入方式好

## 不包含全局字典的导入流程测试
1 上游数据源为hdfs时，导入单个doris表的性能验证

1.1 包含模型aggregate,unique,duplicate

1.2 数据规模，亿级别？

2 上游数据源为hdfs时，导入多个doris表的性能验证

## 包含全局字典的导入流程测试
全局字典的测试可以从现有线上的数据集直接寻找测试用例

1. 单去重列导入测试，单rollup测试
    * 单次导入数据去重基数分别在5kw，1亿，5亿，10亿
    * 观察各个步骤的导入耗时情况，观察各个步骤的资源使用情况
    * 观察bitmap UDAF的性能
    * 观察全局字典构建性能
2. 多去重列多rollup导入测试
    * 新建多个rollup，每个rollup都包含若干个bitmap列
    * 单次导入数据去重基数分别在5kw，1亿，5亿，10亿
    * 观察各个步骤的导入耗时情况，观察各个步骤的资源使用情况
    * 观察串行构建Rollup方式的性能

# 测试问题记录