
## 🔥 What is Replication?  
  
Replication = storing the same data on multiple nodes  
  
👉 Goals:  
- Fault tolerance  
- High availability  
- Better read scalability  
  
---  
  
# ⚔️ Types of Replication  
  
## 🔹 1. Leader-Based (Primary / Master-Slave)  
  
### How it works:  
- Writes → leader only  
- Leader → replicates to followers  
- Reads → leader OR replicas  
- Quorum is not used for writing writes to read replicas/slaves. In some systems like mongoDb, the master might wait for 1 or more or majority of read replicas to confirm a write, but its not always and its not the same as Quorum.
  
### Consistency:  
- Strong → if reading from leader  
- Weak → if reading from replicas (lag possible)  

### Pros:  
- Simple  
- Easy to reason about  
- Widely used  

### Cons:  
- Leader bottleneck  
- Replica lag → stale reads  
- Failover needed if leader dies  
  
### Use when:  
- Strong consistency matters  
- Simplicity is important  
  
---  
  
## 🔹 2. Multi-Leader (Multi-Master)  
  
### How it works:  
- Multiple nodes accept writes  
- Leaders sync with each other  

### Problem:  
- Conflicts (same data updated differently)  

### Pros:  
- Better availability  
- Works across regions  
### Cons:  
- Conflict resolution needed  
- Harder to manage    
### Use when:  
- Geo-distributed systems  
- Need writes in multiple regions  
  
---  
  
## 🔹 3. Leaderless (Dynamo-style)  
  
### How it works:  
- Writes → multiple nodes  
- Reads → multiple nodes  
### Key idea:  
- No single leader  
- System decides using multiple responses  
### Consistency:  
- Tunable (can be strong or eventual)  
### Pros:  
- High availability  
- No single point of failure  
### Cons:  
- Complex  
- Conflict handling required  
### Use when:  
- High availability > strict consistency  
- Large-scale distributed systems  
  
---  
  
# 🔥 Key Differences  
  
## Leader-Based:  
- One node controls writes  
- Simpler  
- Can be strongly consistent  
  
## Leaderless:  
- No central control  
- Uses multiple nodes per operation  
- More flexible but complex  
  
---  
  
# 🎯 Interview Lines  
  
## What is replication?  
"Replication is storing copies of data across multiple nodes for availability and fault tolerance."  
  
---  
  
## Leader vs Leaderless?  
"Leader-based uses a single node for writes, while leaderless distributes reads and writes across nodes."  
  
---  
  
## When to use leader-based?  
"When strong consistency and simplicity are required."  
  
---  
  
## When to use leaderless?  
"When high availability and fault tolerance are more important."  
  
---  
  
# 🧠 Final Mental Model  
  
- Leader-based → "one boss"  
- Multi-leader → "multiple bosses"  
- Leaderless → "no boss, group decision"  
  
---

# ⚡ Summary Table (Fast Revision)

| Feature      | Leader-Based      | Multi-Leader      | Leaderless          |
| ------------ | ----------------- | ----------------- | ------------------- |
| Writes       | One node          | Multiple leaders  | Multiple nodes      |
| Reads        | Leader / replicas | Any leader        | Multiple nodes      |
| Consistency  | Strong / Weak     | Conflict-prone    | Tunable             |
| Availability | Medium            | High              | Very high           |
| Complexity   | Low               | Medium            | High                |
| Use case     | Most apps         | Multi-region apps | Large-scale systems |