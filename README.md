# Cassandra DB
 
## Dependency
 
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-cassandra</artifactId>
</dependency>
```
 
## Overview
 
Cassandra is used to maintain billions of records.
 
It won't add the data directly into the disk first. The write flow is:
 
1. Commit Log (on disk, for durability) + Memtable (in RAM), written together
      |
      v
2. When the memtable is full, it is flushed to disk as an SSTable
 
It basically stores the data in nodes. It creates multiple nodes and stores the data in a distributed way using a hashing method. **This is called PARTITION.**
 
A group of nodes is handled by a **cluster**.
 
## Commands to Run
 
1. Start the container:
```bash
docker start cassandra-db
```
2. Check running containers:
```bash
docker ps
```
3. Open the CQL shell:
```bash
docker exec -it cassandra-db cqlsh
```
4. List keyspaces:
```
cqlsh> desc keyspaces
```
 
