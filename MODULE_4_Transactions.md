# MODULE 4 — Transaction Processing, Concurrency Control & Recovery
**Course:** Database Management Systems (CS2009) | **CO4**

---

## Table of Contents
1. [Basic Concepts of Transactions](#1-basic-concepts-of-transactions)
2. [ACID Properties](#2-acid-properties)
3. [Transaction State Diagram](#3-transaction-state-diagram)
4. [Serializability](#4-serializability)
5. [Recoverability](#5-recoverability)
6. [Concurrency Control — Overview](#6-concurrency-control--overview)
7. [Lock-Based Protocols](#7-lock-based-protocols)
8. [Deadlock Handling](#8-deadlock-handling)
9. [Timestamp-Based Protocol](#9-timestamp-based-protocol)
10. [Database Recovery](#10-database-recovery)
11. [Practice Questions & Solutions](#11-practice-questions--solutions)

---

## 1. Basic Concepts of Transactions

### What is a Transaction?
A **transaction** is a logical unit of work — a sequence of operations (reads and writes) that must be executed as a whole.

> **Example:** Transfer ₹5000 from Account A to Account B:
> 1. Read(A)
> 2. A := A − 5000
> 3. Write(A)
> 4. Read(B)
> 5. B := B + 5000
> 6. Write(B)

Either ALL 6 operations complete successfully, or NONE of them should take effect.

### Transaction Operations
- **read(X):** Read value of data item X from disk into memory
- **write(X):** Write value of data item X from memory to disk
- **commit:** Transaction completed successfully; changes are permanent
- **abort/rollback:** Transaction failed; all changes must be undone

### Why Transactions?
Without transaction management, two problems arise:
1. **Failures** (power cut, crash) can leave data in an inconsistent state
2. **Concurrent access** by multiple users can interfere and corrupt data

---

## 2. ACID Properties

Every transaction must satisfy the **ACID** properties to ensure database reliability.

### A — Atomicity
**"All or nothing"** — Either ALL operations of the transaction execute, or NONE do.

> **Example:** In the bank transfer, if the system crashes after deducting from A but before adding to B, the transaction must be rolled back so A gets its money back.

**Ensured by:** Transaction manager (undo log on failure)

### C — Consistency
A transaction takes the database from one **consistent state** to another consistent state.

Consistency of the DB must be maintained before and after the transaction.

> **Example:** The total money in the banking system (A + B) must be the same before and after the transfer. The transaction maintains this invariant.

**Ensured by:** Application programmer (write correct transactions) + DBMS integrity checks

### I — Isolation
Concurrent transactions must not interfere with each other. Each transaction appears to execute as if it is the **only transaction** running.

> **Example:** If two people simultaneously transfer money from the same account, isolation ensures they don't see each other's intermediate states.

**Ensured by:** Concurrency control module (locks, timestamps)

### D — Durability
Once a transaction has **committed**, its changes must persist even in the event of system failures (crashes, power loss).

> **Example:** After confirming a bank transfer, the change must survive a system crash.

**Ensured by:** Recovery module (write-ahead logging, checkpoints)

### ACID Summary

| Property | Problem Solved | Guaranteed By |
|---|---|---|
| Atomicity | Partial execution | Undo logs (rollback) |
| Consistency | Integrity violations | Application + DBMS rules |
| Isolation | Concurrent interference | Concurrency control |
| Durability | Data loss after commit | Write-ahead logging |

---

## 3. Transaction State Diagram

A transaction can be in one of five states:

```
                  [Active]
                     |
                     | (all ops done)
                     ↓
               [Partially Committed]
                  /          \
          (commit)           (failure detected)
             ↓                     ↓
         [Committed]           [Failed]
                                   |
                               (rollback)
                                   ↓
                              [Aborted]
```

And there is also:
- **Active → Failed:** if an error occurs during execution
- **Aborted → Restart:** transaction can be restarted (if failure was not due to internal error)
- **Aborted → Kill:** if it's a permanent failure (bad input, user cancel)

### States Explained

| State | Description |
|---|---|
| **Active** | Transaction is executing (reads, writes ongoing) |
| **Partially Committed** | Final operation has executed; waiting to flush to disk |
| **Committed** | Transaction completed successfully; changes are permanent |
| **Failed** | Normal execution can no longer proceed (error detected) |
| **Aborted** | Transaction rolled back; database restored to state before transaction |

---

## 4. Serializability

### Why Serializability?
Multiple transactions execute **concurrently** (interleaved). A **schedule** is the order of operations from concurrent transactions.

We want concurrent execution to produce the same result as some **serial** (one-at-a-time) execution.

**Serial Schedule:** Transactions execute one after another (no interleaving). Always consistent, but slow.

**Concurrent Schedule:** Transactions interleave their operations. Faster, but may cause anomalies.

**Serializable Schedule:** A concurrent schedule that is equivalent to some serial schedule. This is what we aim for.

### Problems in Concurrent Execution

#### 1. Lost Update (Write-Write Conflict)
Two transactions read and write the same item; one update is lost.

| T1 | T2 |
|---|---|
| Read(X) = 100 | |
| | Read(X) = 100 |
| X := X + 50; Write(X) = 150 | |
| | X := X − 30; Write(X) = 70 |

T1's update is lost! X should be 120 (100 + 50 − 30), but it's 70.

#### 2. Dirty Read (Read Uncommitted Data)
T2 reads data written by T1 before T1 commits; if T1 aborts, T2 has wrong data.

| T1 | T2 |
|---|---|
| Write(X) = 200 | |
| | Read(X) = 200 ← Dirty read! |
| ABORT (X goes back to 100) | |
| | Uses X = 200 (wrong!) | 

#### 3. Unrepeatable Read
T1 reads X, T2 modifies X, T1 reads X again — gets different value.

#### 4. Phantom Read
T1 reads a set of rows; T2 inserts a new row matching T1's query; T1 re-reads and sees the new row.

---

### 4.1 Conflict Serializability

Two operations **conflict** if:
- They belong to **different transactions**
- They access the **same data item**
- At least **one is a write**

**Conflicting pairs:**
- Read-Write (RW conflict)
- Write-Read (WR conflict)
- Write-Write (WW conflict)

A schedule S is **conflict serializable** if it can be converted to a serial schedule by swapping **non-conflicting** operations.

### Precedence Graph (Conflict Serialization Test)

**Algorithm:**
1. For each transaction Ti, create a node
2. For each conflict (Ti's op before Tj's op on same item), draw edge Ti → Tj
3. If the precedence graph has **no cycle** → schedule is conflict serializable

> **Example:**
> Schedule S:
> | T1 | T2 |
> |---|---|
> | Read(A) | |
> | | Read(A) |
> | Write(A) | |
> | | Write(A) |
> | Read(B) | |
> | | Write(B) |

**Conflicts:**
- T1 Read(A) and T2 Write(A): T1 → T2
- T2 Read(A) and T1 Write(A): T2 → T1

Precedence graph: T1 → T2 AND T2 → T1 → **Cycle exists!** → **NOT conflict serializable**

---

### 4.2 View Serializability

**View Equivalence:** Two schedules S1 and S2 are view equivalent if:
1. **Initial Read:** If Ti reads initial value of Q in S1, Ti also reads initial value of Q in S2
2. **Updated Read:** If Ti reads value of Q written by Tj in S1, same in S2
3. **Final Write:** If Ti performs the final write of Q in S1, Ti also performs the final write of Q in S2

A schedule is **view serializable** if it is view equivalent to some serial schedule.

> **Relationship:** Every conflict serializable schedule is view serializable, but NOT vice versa.

---

## 5. Recoverability

### Recoverable Schedule
A schedule is **recoverable** if whenever Ti reads a data item written by Tj, Ti commits **after** Tj commits.

> **Violation Example (Non-Recoverable):**
> | T1 | T2 |
> |---|---|
> | Write(A) | |
> | | Read(A) ← reads T1's write |
> | | Commit |
> | Abort | ← T1 aborted after T2 committed!
>
> T2 committed based on dirty data — cannot be undone. Non-recoverable!

### Cascadeless Schedule
A schedule where transactions only read committed data (avoids cascading rollbacks).

If T1 aborts and T2 read T1's dirty data, T2 must also abort — cascading rollback.
**Cascadeless:** No transaction reads uncommitted data.

### Strict Schedule
No transaction reads or writes a data item X until the last transaction that wrote X has committed or aborted.
- Easier to recover from failures
- Strictest level

**Hierarchy:** Strict ⊂ Cascadeless ⊂ Recoverable

---

## 6. Concurrency Control — Overview

### Why Concurrency Control?
To ensure **isolation** and **serializability** while allowing concurrent execution for performance.

### Approaches
1. **Lock-based:** Acquire locks before accessing data
2. **Timestamp-based:** Assign timestamps to transactions; resolve conflicts using timestamps
3. **Validation-based (Optimistic):** Execute freely, validate before commit

---

## 7. Lock-Based Protocols

### Types of Locks

| Lock | Symbol | Description |
|---|---|---|
| **Shared (Read) Lock** | S or lock-S(Q) | Multiple transactions can hold simultaneously; only for reading |
| **Exclusive (Write) Lock** | X or lock-X(Q) | Only one transaction at a time; for reading and writing |

**Lock Compatibility Matrix:**

| | S | X |
|---|---|---|
| **S** | ✓ Compatible | ✗ Incompatible |
| **X** | ✗ Incompatible | ✗ Incompatible |

### Two-Phase Locking (2PL)

**The most widely used concurrency control protocol.**

**Rule:** A transaction has two phases:
1. **Growing Phase:** Locks are acquired; no lock is released
2. **Shrinking Phase:** Locks are released; no new lock is acquired

```
 Locks
   |      /\  Growing phase: acquire locks
   |     /  \
   |    /    \ ← Lock point (max locks held)
   |   /      \______ Shrinking phase: release locks
   |  /
   +-----------------------------------> Time
```

**The "lock point"** is when the transaction holds the maximum number of locks.

> **Why 2PL ensures serializability:** The lock point ordering of transactions gives the equivalent serial order.

### Variants of 2PL

#### Basic 2PL
Locks released any time in shrinking phase.

#### Strict 2PL
All **exclusive (write)** locks held until the transaction **commits or aborts**.
- Prevents dirty reads
- Most widely used in practice

#### Rigorous 2PL
All locks (both S and X) held until commit/abort.
- Transactions can be serialized in commit order

#### Conservative (Static) 2PL
All locks acquired **before the transaction begins**.
- Prevents deadlocks
- Often impractical (hard to know all data items in advance)

### Lock Manager

The **lock manager** maintains a **lock table** (hash table indexed by data item) showing which transactions hold or are waiting for locks.

---

## 8. Deadlock Handling

### What is Deadlock?
A **deadlock** is a situation where two or more transactions are **waiting for each other** to release locks — creating a circular wait.

> **Example:**
> - T1 holds lock on A, waiting for lock on B
> - T2 holds lock on B, waiting for lock on A
>
> ```
>   T1 ——wants——> B ——held by——> T2
>   T2 ——wants——> A ——held by——> T1
> ```
>
> Neither can proceed — deadlock!

### Deadlock Prevention

**Approach:** Prevent deadlocks from occurring by restricting how locks are acquired.

#### Wait-Die Scheme (Non-Preemptive)
- If Ti (older) wants a lock held by Tj (younger): Ti **waits**
- If Ti (younger) wants a lock held by Tj (older): Ti **dies** (aborted and restarted)

> "Old waits for young; young dies if competing with old"

#### Wound-Wait Scheme (Preemptive)
- If Ti (older) wants a lock held by Tj (younger): Ti **wounds** Tj (Tj is aborted)
- If Ti (younger) wants a lock held by Tj (older): Ti **waits**

> "Old wounds young; young waits for old"

| Scheme | Older requests lock held by Younger | Younger requests lock held by Older |
|---|---|---|
| **Wait-Die** | Wait | Die (abort) |
| **Wound-Wait** | Wound (preempt younger) | Wait |

**Both schemes avoid starvation** because a restarted transaction retains its original timestamp (still "older" next time).

#### No Wait / Timeout
If a lock can't be obtained immediately, the transaction is aborted. Simple but may cause unnecessary aborts.

### Deadlock Detection

Allow deadlocks to occur, but **detect and recover** from them.

#### Wait-For Graph
- Nodes: active transactions
- Edge Ti → Tj: Ti is waiting for Tj to release a lock
- **Deadlock ↔ Cycle in wait-for graph**

```
Wait-For Graph with Deadlock:
T1 → T2 → T3 → T1 (cycle → deadlock!)
```

**Detection Algorithm:** Periodically run cycle-detection on the wait-for graph.

#### Deadlock Recovery
Once a deadlock is detected, one transaction (the **victim**) is chosen to be aborted.

**Victim Selection Criteria:**
- Choose transaction that has done the least work (minimize rollback cost)
- Choose the youngest transaction (fewest resources used)
- Avoid **starvation** — don't always pick the same transaction as victim

**Recovery Options:**
- **Total rollback:** Abort the victim completely and restart it
- **Partial rollback:** Roll back only to the point needed to break the deadlock

---

## 9. Timestamp-Based Protocol

### What is a Timestamp?
Each transaction Ti is assigned a unique **timestamp TS(Ti)** when it starts (usually the system clock or a counter).

**Older transaction → smaller timestamp.**

### Timestamp Ordering Protocol

For each data item Q, maintain:
- **W-timestamp(Q):** Timestamp of the last transaction that **successfully wrote** Q
- **R-timestamp(Q):** Timestamp of the last transaction that **successfully read** Q

**Rules:**

**For read(Q) by Ti:**
- If TS(Ti) < W-timestamp(Q): Ti tries to read a value already overwritten by a newer transaction → **Ti is too late → Abort & Restart Ti**
- Else: Allow read; update R-timestamp(Q) = max(R-timestamp(Q), TS(Ti))

**For write(Q) by Ti:**
- If TS(Ti) < R-timestamp(Q): Ti tries to write a value that a newer transaction already read → **Abort & Restart Ti**
- If TS(Ti) < W-timestamp(Q): Ti tries to write a value that a newer transaction already wrote → **Abort & Restart Ti** (Thomas Write Rule: can skip this write instead)
- Else: Allow write; W-timestamp(Q) = TS(Ti)

### Thomas Write Rule (Optimization)
If TS(Ti) < W-timestamp(Q) for a write: Instead of aborting Ti, simply **skip the write** (the write is obsolete since a newer transaction already wrote Q).

This relaxes timestamp ordering and allows more schedules (view serializable but not conflict serializable).

### Timestamp vs 2PL Comparison

| Feature | Timestamp Protocol | 2PL |
|---|---|---|
| **Deadlock** | Deadlock-free (transactions abort instead) | Can have deadlocks |
| **Starvation** | Possible (same transaction keeps aborting) | Possible |
| **Schedule Type** | Conflict serializable | Conflict serializable |
| **Implementation** | No waiting; abort if conflict | Waiting with locks |

---

## 10. Database Recovery

### Types of Database Failures

| Failure Type | Description | Example |
|---|---|---|
| **Transaction Failure** | Error in transaction logic or user abort | Division by zero, user cancels |
| **System Failure (Soft Crash)** | System crash; main memory lost but disk intact | Power failure, OS crash |
| **Disk Failure (Hard Crash)** | Disk head crash; secondary storage lost | Disk failure |
| **Communication Failure** | Network failure in distributed systems | Network partition |

### Recovery Concepts

**Volatile Storage:** Main memory (RAM) — lost on crash.  
**Non-Volatile Storage:** Disk — survives system crashes but not disk failure.  
**Stable Storage:** Hypothetical storage that never fails — approximated with RAID + backups.

---

### 10.1 Log-Based Recovery

The most widely used recovery technique.

**Write-Ahead Log (WAL) Principle:**
1. A log record must be written to **stable storage** before the corresponding data is written to disk.
2. All log records for a transaction must be written before the transaction commits.

### Log Records

Each operation writes a log record:
- **Start:** `<Ti start>`
- **Write:** `<Ti, X, V_old, V_new>` (transaction, item, old value, new value)
- **Commit:** `<Ti commit>`
- **Abort:** `<Ti abort>`

> **Example — Bank Transfer Log:**
> ```
> <T1 start>
> <T1, A, 1000, 950>   ← A changed from 1000 to 950
> <T1, B, 500, 550>    ← B changed from 500 to 550
> <T1 commit>
> ```

### Recovery Operations

**UNDO(Ti):** Restore all data items written by Ti to their **old values** (using V_old from log).
- Used when Ti has NOT committed (abort or crash before commit)

**REDO(Ti):** Set all data items written by Ti to their **new values** (using V_new from log).
- Used when Ti has committed (crash after commit, changes may not be on disk)

### Recovery Algorithm (After Crash)

1. Scan the log backward:
   - Transactions with `<Ti commit>` → add to **Redo set**
   - Transactions with `<Ti start>` but no commit → add to **Undo set**

2. **Redo** all transactions in Redo set (replay forward)
3. **Undo** all transactions in Undo set (roll back using old values)

> **Example:**
> Log at crash:
> ```
> <T1 start>
> <T1, A, 1000, 950>
> <T2 start>
> <T2, B, 200, 300>
> <T1 commit>
> ↑ CRASH HERE (T2 not committed)
> ```
>
> - T1 → Redo set (committed)
> - T2 → Undo set (no commit)
>
> **Recovery:**
> - Redo T1: A = 950
> - Undo T2: B = 200

---

### 10.2 Checkpoints

**Problem with logging:** On recovery, we might need to scan the entire log (could be huge).

**Solution:** Periodically write a **checkpoint** to the log.

**Checkpoint Process:**
1. Write all log records in main memory buffer to stable storage
2. Write all modified buffer blocks to disk
3. Write a `<checkpoint>` record to the log

**Recovery with Checkpoints:**
- Only scan log from the most recent checkpoint (don't go further back)
- Transactions committed before the last checkpoint are already on disk (no need to redo them)

> **Example:**
> ```
> ... <checkpoint> ...
> <T1 start> <T1, A, 100, 200> <T1 commit>
> <T2 start> <T2, B, 300, 400>
> ↑ CRASH
> ```
> Only look from the checkpoint:
> - T1 committed → Redo
> - T2 not committed → Undo

---

### 10.3 Shadow Paging

An alternative to log-based recovery (used in some early systems and SQLite).

**Concept:**
- Maintain two page tables: **current page table** and **shadow page table**
- Shadow page table is never modified during a transaction
- All updates go to new pages (current table points to new pages)
- On commit: make current table the new shadow table (atomic pointer swap)
- On abort: discard current table, restore shadow table

```
Before transaction:
Shadow Page Table:  Page1 → Disk Block A
                    Page2 → Disk Block B

During transaction (T1 modifies Page1):
Current Page Table: Page1 → Disk Block A' (new block)
                    Page2 → Disk Block B

On Commit:
Shadow = Current (atomic)

On Abort:
Discard Current Page Table; shadow unchanged
```

**Pros:** Simple recovery (no undo/redo), no undo logs  
**Cons:** Fragmentation of disk, garbage collection needed, poor concurrency

---

## 11. Practice Questions & Solutions

### Short Answer Questions

**Q1. What are the four ACID properties? Why is each important?**

**Answer:**
- **Atomicity:** Ensures no partial execution. Without it, a crash mid-transaction leaves DB in inconsistent state.
- **Consistency:** Ensures DB moves from valid state to valid state. Without it, integrity constraints can be violated.
- **Isolation:** Ensures concurrent transactions don't interfere. Without it, lost updates and dirty reads occur.
- **Durability:** Ensures committed data persists after failure. Without it, committed transactions could be lost in a crash.

---

**Q2. Distinguish between Conflict Serializability and View Serializability.**

**Answer:**

| Aspect | Conflict Serializable | View Serializable |
|---|---|---|
| **Definition** | Reducible to serial schedule by swapping non-conflicting ops | View-equivalent to some serial schedule |
| **Test** | Precedence graph: no cycle | More complex (NP-hard in general) |
| **Subset** | Is a subset of view serializable | More general |
| **Blind writes** | Not allowed | Allowed (can have blind writes) |

Every conflict serializable schedule is view serializable, but not vice versa.

---

**Q3. What is a deadlock? Explain the Wait-Die scheme.**

**Answer:**
Deadlock: Two or more transactions wait in a circular chain for locks held by each other.

**Wait-Die:** Uses timestamps. When Ti requests a lock held by Tj:
- If Ti is older (smaller timestamp): Ti **waits**
- If Ti is younger (larger timestamp): Ti **dies** (aborts and restarts with same timestamp)

This is non-preemptive. Older transactions are given priority and never die.

---

**Q4. Explain the Write-Ahead Logging principle.**

**Answer:**
WAL states that log records describing a change to data must be written to stable storage **before** the actual data modification is written to disk.

This ensures that on recovery, we can always:
- **Undo** uncommitted changes (log has old values)
- **Redo** committed changes (log has new values)

Without WAL, if a crash occurs after writing data but before writing the log, we have no record of what changed and cannot recover.

---

### Schedule Analysis Questions

**Q5.** Given the following schedule, draw the precedence graph and determine if it is conflict serializable.

```
T1: R(A), W(A), R(B)
T2: R(A), W(B), W(A)

Schedule S: R1(A), R2(A), W1(A), W2(B), R1(B), W2(A)
```

**Conflicts:**
1. R1(A) and W2(A): T1 before T2 on A → T1 → T2
2. R2(A) and W1(A): T2 before T1 on A → T2 → T1

**Precedence graph:** T1 → T2 AND T2 → T1 → **Cycle! Not conflict serializable.**

---

**Q6.** Determine which transactions should be redone and undone given this log (crash occurs at point marked):

```
<T1 start>
<T1, A, 50, 100>
<T2 start>
<T2, B, 200, 150>
<T1 commit>
<T3 start>
<T3, C, 300, 400>
<checkpoint>
<T2 commit>
<T4 start>
<T4, D, 10, 20>
↑ CRASH
```

**Answer:**
From checkpoint onward:
- T2: committed after checkpoint → **REDO**
- T3: started before checkpoint but no commit found → **UNDO**
- T4: started after checkpoint, no commit → **UNDO**
- T1: committed before checkpoint → already on disk, nothing to do

**REDO:** T2 (B = 150)  
**UNDO:** T3 (C = 300), T4 (D = 10)

---

### MCQs

**Q1.** Which ACID property ensures that effects of a committed transaction survive system failures?
- a) Atomicity  b) Consistency  c) Isolation  d) Durability

**Answer: d) Durability**

---

**Q2.** In the Wait-Die deadlock prevention scheme, if a younger transaction requests a lock held by an older transaction:
- a) The younger transaction waits  
- b) The younger transaction is aborted  
- c) The older transaction is aborted  
- d) Both transactions are aborted  

**Answer: b) The younger transaction is aborted**

---

**Q3.** A schedule is recoverable if:
- a) No transaction reads dirty data  
- b) Ti commits before Tj, whenever Tj reads data written by Ti  
- c) Transactions execute serially  
- d) There are no write-write conflicts  

**Answer: b) Ti commits before Tj, whenever Tj reads data written by Ti**

---

**Q4.** The Thomas Write Rule is an optimization for:
- a) 2PL protocol  
- b) Timestamp-based protocol  
- c) Shadow paging  
- d) Log-based recovery  

**Answer: b) Timestamp-based protocol**

---

**Q5.** In strict 2PL:
- a) All locks are released at the end of the growing phase  
- b) Exclusive locks are held until the transaction commits or aborts  
- c) Transactions can request any lock at any time  
- d) All locks including shared locks are held until commit  

**Answer: b) Exclusive locks are held until the transaction commits or aborts**

---

*End of Module 4 Notes*

> **Next Module:** Module 5 — Storage, Indexing, Distributed Databases & NoSQL
