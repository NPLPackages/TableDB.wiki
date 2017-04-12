# TableDB

## Roadmap

After a short research on the design and implementation of [rqlite](https://github.com/rqlite/rqlite)
 and [actordb](http://www.actordb.com), TableDB with Raft replication will be started with the NPL Raft implemetation, which is (probably) the fundamental of this project. If we have finish this, we could consider to add more functional features like actordb.

TableDB with Raft implemetation will be much like rqlite, the only difference is TableDB's replication is on the table(collection) level, while rqlite is on the whole sqlite datebase(which may have multiple tables) level.


A much coarse roadmap：

- ~~Implement Raft consensus with NPL, according to the [Raft paper](https://raft.github.io/raft.pdf) and [jraft](https://github.com/datatechnology/jraft)~~
  * [x] Leader election
  * [x] Log replication
  * [x] Cluster membership changes
  * [x] Log compaction
  * [x] Client interaction
- Add more abstract interface to TableDB to adapt to the Raft consensus, with reference to [rqlite](https://github.com/rqlite/rqlite)
- Test. Test correctness and performance of the implementation, and fix.

## NPL Raft

In order to get a quick(in one month), full feature and correct NPL Raft implementation, it will be helpful to refer to an existing (full feature and correct) implementation. After several days' digging into NPL and various [Raft implementations](https://raft.github.io/#implementations) on the raft consensus website, I choose [jraft](https://github.com/datatechnology/jraft), a Java implemetation. There are several reasons for this:
 * NPL is recommended to an [OO style coding](https://github.com/LiXizhi/NPLRuntime/wiki/ObjectOriented)
 * jraft is full feature, correct and still under maintenance 
 * jraft is straight forward, and have a good understandability, much thanks to the good Java OO style


## TableDB Raft

On the basis of NPL Raft implementation, TableDB Raft implementation will be much easier. But the implementation can differ much, with the compare between actordb and rqlite.

* rqlite is easy, it simply use SQL statement as Raft Log Entry. 
* actordb goes more complicate:
  > Actors are replicated using the Raft distributed consensus protocol. Raft requires a write log to operate. Because our two engines are connected through the SQLite WAL module, Raft replication is a natural fit. Every write to the database is an append to WAL. For every append we send that data to the entire cluster to be replicated. Pages are simply inserted to WAL on all nodes. This means the leader executes the SQL, but the followers just append to WAL. 

becaue we don't have sqlite wal hook in the NPLRuntime and we also want to keep the features in TableDB, actordb and  rqlite 's implementation will not be feasible. But we can borrow the consistency levels from rqlite.

But it still not hard.

### Log Entry
utilize the msg in `IORequest:Send`, the log entry looks like below:
```lua
function RaftLogEntryValue:new(query_type, collection, query) 
    local o = {
      query_type = query_type, 
      collection = collection:ToData(),
      query = query, 
    };
    setmetatable(o, self);
    return o;
end
```


### State Machine
and commint in state machine looks like below:
```lua
--[[
 * Commit the log data at the {@code logIndex}
 * @param logIndex the log index in the logStore
 * @param data 
 ]]--
function RaftTableDB:commit(logIndex, data)
    -- data is logEntry.value
    local raftLogEntryValue = RaftLogEntryValue:fromBytes(data);
    NPL.load("(gl)script/ide/System/Database/IOThread.lua");
    local IOThread = commonlib.gettable("System.Database.IOThread");
    local collection = IOThread:GetSingleton():GetServerCollection(raftLogEntryValue.collection)
    NPL.load("(gl)script/ide/System/Database/IORequest.lua");
    local IORequest = commonlib.gettable("System.Database.IORequest");
    -- a dedicated IOThread
    IORequest:Send(raftLogEntryValue.query_type, collection, raftLogEntryValue.query);

    self.commitIndex = logIndex;
end
```



### Interface
the client interface keeps unchanged, but need a little hack at `script/TableDB/Collection.lua`. And could use as below
```lua
NPL.load("(gl)script/ide/System/Database/TableDatabase.lua");
local TableDatabase = commonlib.gettable("System.Database.TableDatabase");
NPL.load("(gl)script/TableDB/Collection.lua");
local Collection = commonlib.gettable("TableDB.Collection");
-- where the hack happens
TableDatabase.Collection = Collection

local db = TableDatabase:new();

-- clear all data
local err, data = db.User:makeEmpty({});

-- add record
local user = db.User:new({name="LXZ", password="123"});
local err, data = user:save();   
echo(data);

local User = db.User; 
local user = User:findOne({name="LXZ"});
User:updateOne({name="LXZ"}, {password="312"}, function(err) end);
```

`script/TableDB/Collection.lua` will send the Log Entry above to the raft cluster in each interface and could consider consistency levels.

The above strategy will need least code.



