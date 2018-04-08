# Future Plan

* adjust snapshot(or backup api), add backup to TableDB
* adapt to [dqlite](https://github.com/CanonicalLtd/dqlite)'s [sqlite](https://github.com/CanonicalLtd/sqlite)'s interface
* fully usable in *keepwork*
* [client RPC retry and failover](https://github.com/NPLPackages/TableDB/wiki/Network-OR-Communication/_edit#client-rpc-retry-and-failover)

* ~injectWALPage should work with ordinary sql. TEST **high pri**~
* ~Refact client, make it a separate File, facilitate the usage~
* ~Refact Rpc, make Each RPC more clear~
* ~see if we can utilize in-memory/temp database~, this is NO
* LMDB?, maybe not
* perhaps we could add *pipeline* to the tabledb interface, like [zookeeper](https://pdos.csail.mit.edu/6.824/papers/zookeeper-faq.txt)
  > Zookeeper "pipelines" the operations in the client API (create,
delete, exists, etc). What pipelining means here is that these
operations are executed asynchronously by clients. The client calls
create, delete, sends the operation to Zookeeper and then returns.
At some point later, Zookeeper invokes a callback on the client that
tells the client that the operation has been completed and what the
results are. This asynchronous interface allow a client to pipeline
many operations: after it issues the first, it can immediately issue a
second one, and so on. This allows the client to achieve high
throughput; it doesn't have to wait for each operation to complete
before starting a second one.

### Long term
* Multi-Raft Group. This will be more complex.