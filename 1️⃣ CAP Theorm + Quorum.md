  
## 🔥 CAP Theorem  
  
### Definition:  
A distributed system can guarantee only **2 out of 3**:  
- **C (Consistency)** → all nodes see same data  
- **A (Availability)** → every request gets a response  
- **P (Partition Tolerance)** → system works despite network failures  
  
---  
  
## ⚠️ Reality:  
- **Partition (P) is NOT optional**  
- So real tradeoff is:  
→ **Consistency vs Availability**  
  
---  
  
## 🧩 System Types  
  
### CP System (Consistency + Partition)  
- Sacrifices availability during partition  
- Only majority side accepts writes  
- Minority nodes reject requests  
  
👉 Example:  
- MongoDB (strict mode)  
- HBase  
  
---  
  
### AP System (Availability + Partition)  
- Keeps accepting requests everywhere  
- May return stale/inconsistent data  
- Resolves conflicts later  
  
👉 Example:  
- Cassandra  
- DynamoDB (eventual consistency)  
  
---  
  
## 🧠 Key Insight:  
> During partition → system must choose between consistency and availability  
  
---  
  
# ⚔️ Quorum  
  
## 🔥 Definition:  
Quorum = **minimum number of nodes required to perform an operation**  
  
---  
  
## 📊 Variables:  
- **N** = total nodes  
- **W** = write quorum  
- **R** = read quorum  
  
---  
  
## ⚡ Write Operation:  
- Data is written to **W nodes**  
- Write succeeds after W confirmations  
  
---  
  
## ⚡ Read Operation:  
- Data is read from **R nodes**  
- System may compare responses to get latest value  (chooses the latest data out of r nodes)
  
---  
  
## 💡 Golden Rule:  
  
R + W > N  
  
👉 Ensures **strong consistency**  
  
---  
  
## 🧠 Why this works:  
- Guarantees **overlap** between read & write nodes  
- At least **one node has latest data**  
  
---  
  
## 🧩 Example:  
  
N = 3, W = 2, R = 2  
  
Write → A, B  
Read → B, C  
  
👉 Overlap = B → has latest data ✅  
  
---  
  
## ❗ Important Clarification:  
  
Quorum DOES NOT mean:  
❌ all nodes have same data  
  
Quorum means:  
✅ we consult enough nodes to get correct data  
  
---  
  
## ⚠️ When things break:  
  
If:  
R + W ≤ N  
  
👉 Possible:  
- Write → A, B  
- Read → C, D  
  
👉 No overlap → stale data ❌  
  
---  
  
## 🧠 Majority Quorum  
  
Formula:  
⌊N/2⌋ + 1  
  
👉 Just one type of quorum (not mandatory)  
  
---  
  
## ⚡ Tunable Consistency  
  
We can adjust R and W:  
  
- High W → safer writes, slower  
- High R → safer reads, slower  
- Low values → faster but weaker consistency  
  
---  
  
# 🎯 Interview Ready Lines  
  
---  
  
## What is CAP?  
"A distributed system can only guarantee two of consistency, availability, and partition tolerance."  
  
---  
  
## What is quorum?  
"Quorum is the minimum number of nodes required for read/write operations."  
  
---  
  
## How is consistency ensured?  
"By choosing R and W such that R + W > N, ensuring overlap between read and write nodes."  
  
---  
  
## Do all nodes need to be updated?  
"No, only W nodes are required. Quorum ensures correctness despite partial updates."  
  
---  
  
# 🚫 What NOT to overlearn (for SDE1/2)  
  
- Paxos / Raft internals  
- Vector clocks  
- Gossip protocols  
- Anti-entropy repair  
  
---  
  
# 🧠 Final Mental Model  
  
- Writes → go to W nodes  
- Reads → come from R nodes  
- Overlap → guarantees correctness  
  
👉 Quorum = **safe sampling, not full synchronization**

---

### How is the system still cp and not ac after quorum if it takes reads/writes?

- Quorum does not allow all requests, it only does when w / r can be met(these many nodes are connected)

👉 **Quorum = gatekeeper**

- If enough nodes → allow
- If not → block

That “block” = loss of availability

# 🎯 Interview-ready answer

> “In quorum-based systems, nodes that don’t meet quorum reject requests during partition. Since not all requests are served, availability is sacrificed, making it a CP system.”