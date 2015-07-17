###schema design
* 考虑点
  * 确定优先级
    * 高一致性？
    * 高性能读？
    * 高性能写？
  * 数据是如何被使用的
    * 读写比率
    * 查询和更新的类型
    * 数据生命周期和增长
    * 数据分析
* 读数据的各种方法
  * 灵活的schema
  * 可嵌入的数据结构
  * Secondary Indexes
  * Multi-Key indexes
* 原子性的更新操作
  * $inc, $set, $unset
  * $push, $pop, $pull, $pushAll, $pullAll, $addToSet
* document
  * 最大文档大小是16mb
  * 原子性只能在操作当个文档时才能保证
  * mongod每60s同步磁盘一次，在设计时考虑这点
* 常见模式
  * 包含关系
    * 能用包含来描述的使用嵌入文档方式
  * 一对多关系
    * 如果这个“对”经常跟“一”一起出现，那么用嵌入的方式会使读更加高效
    * 如果需要更高的灵活性，则最好引用的方式
  * 多对多关系
    * 
* 查询和索引

###query design

###从RDBMS迁移到mongodb
* https://s3.amazonaws.com/info-mongodb-com/RDBMStoMongoDBMigration.pdf

###部署最佳实践
* 默认开启journaling, 这样能从崩溃中恢复，提高节点的持久性
* 内存应该要能装下所有在线数据
* 优先考虑加内存，然后才是分片(sharding)

###高可用性和持久性
* 使用replication


###相关文档
* https://www.mongodb.com/blog/post/operations-best-practices-part-1-laying-groundwork-mongodb-high-performance
