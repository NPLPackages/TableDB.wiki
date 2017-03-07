# TableDB

## Roadmap

参考了rqlite及actordb的设计实现，对TableDB添加raft模式的replication机制，打算从最基础的做起（也是项目的根本需求）。
之后可以再考虑有无必要借鉴actordb的架构，在此之上加功能。

最基础的其实也是rqlite主要实现的功能，区别是rqlite是针对整个sqlite数据库的复制，tabledb是针对单个表。

以下是较粗的开发流程：

- 参照raft论文及etcd/raft实现（GO），用NPL实现raft算法
- 参照rqlite实现，将TableDB现有读写接口进行抽象，以适应raft算法
