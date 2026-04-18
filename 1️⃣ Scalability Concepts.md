[reference](https://algomaster.io/learn/system-design/scalability)
### What is Scalability?
**Scalability** is the ability of a system to handle increased load by adding resources. The key word here is "ability", a scalable system can grow to meet demand without requiring a complete architectural overhaul.

Scalability is typically evaluated along these dimensions:

### Load Metrics

|Metric|Description|Example|
|---|---|---|
|**Requests per second (RPS)**|Number of API calls the system handles|10,000 RPS|
|**Concurrent users**|Users active at the same time|50,000 concurrent|
|**Data volume**|Amount of data stored or processed|10 TB storage|
|**Throughput**|Data transferred per unit time|1 GB/s|
|**Query rate**|Database queries per second|50,000 QPS|
|**Message rate**|Messages processed through queues|100,000 msg/s|

### Vertical Scaling (Scale up)
- Vertical scaling means adding more power to your existing machines. Instead of adding more servers, you upgrade to bigger ones.
- adding add more cpu cores, increase ram etc.
Pros - low latency, easier, no distribution complexity.
Cons - has limitations, SPOF, Costly servers, downtime.

### Horizontal Scaling (Scale out)
- Horizontal scaling means adding more machines rather than upgrading existing ones. Instead of one powerful server, you distribute the load across many commodity servers (via load balancer).
Pros - no limit, no SPOF, cost effective, geo distribution(low latency)
Cons - Distribution complexity, Data inconsistency / sync issues, latency, requires stateless services.

### Stateless vs Stateful Services

Stateless - Here Users session data is stored in blob(s3)/shared cache/ some shared storage so that any server can take any users request. Essential for horizontal scaling. To make services stateless - 
   - shared cache(redis/mem)
   - Use jwt not server side sessions.
   
Stateful - Here Users data is locally stored in a server, thus leading to sticky session. Only that server can handle that user's request.

🟡 Some other Strategies for Scaling the System : 
	1. Use Cache to Scale Db's
	2. Using message Queues

---

# Scaling Different Components

A typical system is not a monolith and has many components(app servers, db servers, cache etc), and each component needs to be scaled differently : 

1. **Application Tier** : If we make servers stateless, we can easily scale / auto servers based on request count/cpu/mem consumption.

2. **Database Tier** : Hardest to scale becuase of data consistency, durability and transaction isolation.
   The approach depends on your workload pattern:
![[Pasted image 20260418210519.png]]
 Note - 
 - Common sharding strategies - hash based, range based(a-e, f-g), Directory based(look up table of keys -> shard).
 - NoSql dbs like  Cassandra, MongoDB, and DynamoDB have built in sharding, but eventual consistency, better write operations.

3. **Caching tier** :
  - A well-designed cache can handle 100x the throughput of a database, Redis, for example, can handle 100,000+ operations per second on a single node.
  - Cache Scalling Strategies :  
      1. Redis cluster
      2. Consistent Hashing
      3. Cache aside pattern - first look for data in cache then in db

2. **Message Queues : 
   - Message queues are essential for scaling asynchronous workloads. They decouple producers from consumers, allowing each to scale independently.
   - ##### **How queues help scalability:**
	- **Decouple producers and consumers:** Scale each independently
	- **Buffer traffic spikes:** Queue absorbs bursts, consumers process at their own pace
	- **Partition topics:** Kafka partitions allow parallel consumption


---


## 💡Steps in scaling

1. App + Db in a single server (1 k users) . Bottleneck - Db
2. Db gets an independent server (10 - 100k users) . Bottleneck - Db reads.
3. Add Cache (100 - 500k users) . Bottleneck - App server
4. Multiple App servers (500k - 2M users). Bottleneck - more read, more load.
5. Read replicas (2 - 10M users) . Bottleneck - Writes/sec
6. Sharding (10M+ users)

### 📌 System Scaling Flow 

| Step | Stage | What Changes | Scale | Bottleneck | Key Idea |
|------|------|-------------|-------|-----------|----------|
| 1 | Single Server | App + DB together | ~1K users | DB | Everything on one machine |
| 2 | Separate DB | DB moved to its own server | 10K–100K | DB reads | Split responsibilities |
| 3 | Add Cache | Introduce Redis | 100K–500K | App CPU | Reduce DB load |
| 4 | Multiple App Servers | Add load balancer + more app servers | 500K–2M | DB again | Horizontal scaling |
| 5 | Read Replicas | Add DB replicas for reads | 2M–10M | Writes (leader) | Scale reads |
| 6 | Sharding | Split DB across nodes | 10M+ | Complexity | Scale writes + data |
| 7 | Multi Data Centers | Deploy system in multiple regions | Global scale | Sync + routing | Geo scaling |

---

### 🌍 Data Center Models

| Model | Description | Example | Pros | Cons |
|------|------------|--------|------|------|
| Replicated DCs | Full data in each DC | India + US both have all data | Low latency, high availability | Sync complexity |
| Geo-Sharding | Each DC handles subset of data | India → Indian users, US → US users | Better locality, scalable | Complex queries, routing |

Scaling Layers:
1. Vertical → Single server  
2. Horizontal → Cache, replicas, sharding  
3. Geo → Multiple data centers  
  
##### 🔹 What is a Data Center (DC)?  
A full deployment of your system in a region:  
Example:  
- App servers  
- Cache  
- DB (shards + replicas)  
##### 🔹 Why use multiple DCs?  
- Reduce latency (users connect to nearest region)  
- High availability (region failure safe)  
- Disaster recovery  
  
--- 
