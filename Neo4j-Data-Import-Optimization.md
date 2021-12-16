Potential Neo4j server config changes:

dbms.memory.heap.initial_size and dbms.memory.heap.max_size
Used for storing instantiated java objects. These two values should be set to the same value to avoid full garbage collection pauses. 

dbms.memory.pagecache.size
