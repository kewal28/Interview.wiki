## Redis
* It uses single cores.
* In Redis, the maximum key length is 2GB.
* It uses list, string, hashes, sorted sets and bitmaps as data structure.
* Its reading and writing speed is slower than Memcached.
* It supports Master-Slave Replication and Multi-Master Replication methods.
* It supports Sharding.

## Memcached
* It uses multiple cores.
* In Memcached, the maximum key length is 250 bytes.
* It uses only string and integers as data structures.
* Its reading and writing speed is higher than Redis.
* It does not support any partitioning method.
