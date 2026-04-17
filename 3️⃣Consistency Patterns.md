
## 🔥 What is Consistency?  
  
Consistency = what the user sees after a read  
  
👉 "Do I see the latest data or not?"  
  
---  
  
# ⚔️ Types of Consistency  

## 🔹 1. Strong Consistency  

  ### Definition:  
- Read always returns latest write  
- Can be achieved in master-slave when both read and writes happen from master.
- Can also be achieved in masterless / leaderless arch using quorum by  W + R > N
### Example:  
- Write → x = 10  
- Read → always 10  
### Where:  
- Leader-based (read from leader)  
- Quorum (R + W > N)  
### Tradeoff:  
- Slower  
- Less available  
  
---  
## 🔹 2. Eventual Consistency  
### Definition:  
- Data becomes consistent over time  

  ### Example:  
- Write → x = 10  
- Read → may return old value initially  
- Eventually → all nodes return 10  
### Where:  
- Leaderless systems  (W + R <= N)
- Distributed caches  
### Tradeoff:  
- Fast  
- Highly available  
- Temporary inconsistency  
  
---  
  
# ⚡ Session-Level Consistency (IMPORTANT)  
  
## 🔹 3. Read-After-Write (RYW)  

### Definition:  
- After writing, user always sees their own update    
### Example:  
- You update profile  
- You refresh → see updated data  

---
  
## 🔹 4. Monotonic Reads  

### Definition:  
- Once you see a value, you won’t see older value later  
### Example:  
- Seen x = 10  
- Next read → won't show x = 5  
  
---  
  
## 🔹 5. Monotonic Writes  
### Definition:  
- Writes from same user are applied in order    
### Example:  
- x = 5 → x = 10  
- Won’t become x = 5 again  
  
---  
  
## 🔹 6. Write-Follows-Read  
  
  ### Definition:  
- Writes are based on latest read  
### Example:  
- Read x = 10  
- Update → x = 15 (not based on stale value)  
  
---  
  
# 🔥 Strong vs Eventual (Core Difference)  
  
| Feature | Strong | Eventual |  
|--------|-------|---------|  
| Latest data | Always | Eventually |  
| Speed | Slower | Faster |  
| Availability | Lower | Higher |  
| Complexity | Lower | Higher |  
  
---  
  
# ⚔️ Where each is used  
  
## Strong Consistency:  
- Banking  
- Payments  
- Critical systems  
  
## Eventual Consistency:  
- Social media  
- Feeds  
- Caches  
- Analytics  

---
# 🎯 Interview Lines  

## What is consistency?  
"Consistency defines whether a read returns the latest write."  
  
## Strong vs Eventual?  
"Strong guarantees latest data, while eventual allows temporary inconsistency for better availability."  
  
## What is read-after-write?  
"Guarantees that a user sees their own writes immediately."  

###  “What consistency guarantees improve user experience?”
> “Read-after-write and monotonic reads ensure users don’t see stale or inconsistent data in their own session.”
  
---  
  
# 🧠 Final Mental Model  
  
- Strong → "always correct"  
- Eventual → "correct after some time"  
  
👉 System chooses based on tradeoffs  
  
---