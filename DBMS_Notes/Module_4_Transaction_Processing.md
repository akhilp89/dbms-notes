# 🔴 MODULE 4: Transaction Processing & Recovery

## 📝 1. Transaction Concepts

### 1.1 What is a Transaction?
A transaction is a single logical unit of work that accesses and possibly modifies the contents of a database. It consists of one or more SQL statements (e.g., `SELECT`, `UPDATE`, `INSERT`).

**Example:** Transferring $50 from Account A to Account B.
This involves:
1. `Read(A)`
2. `A = A - 50`
3. `Write(A)`
4. `Read(B)`
5. `B = B + 50`
6. `Write(B)`
If the system crashes after step 3, the $50 is lost! This is why transaction management is essential.

### 1.2 ACID Properties
To ensure data integrity, a transaction must adhere to the ACID properties:
*   **Atomicity ("All or Nothing")**: A transaction is an indivisible unit. Either all its operations are executed, or none are. (Managed by the **Recovery Management Component**).
*   **Consistency**: The execution of a transaction must leave the database in a consistent state. If the database was consistent before, it must be consistent after. For example, in the transfer above, the sum of `A + B` must remain exactly the same before and after the transaction. (Managed by the **Application Programmer / Integrity Constraints**).
*   **Isolation**: Even though multiple transactions may execute concurrently, the system guarantees that each transaction is unaware of other concurrent transactions. Intermediate states are hidden. (Managed by the **Concurrency Control Component**).
*   **Durability**: Once a transaction successfully commits, its changes are permanent and must survive any subsequent system or hardware failures. (Managed by the **Recovery Management Component**).

### 1.3 Transaction States
A transaction goes through several states during its lifetime:
1.  **Active**: The initial state. The transaction stays here while it is executing.
2.  **Partially Committed**: After the final statement has been executed, but before the changes are permanently recorded.
3.  **Failed**: When normal execution can no longer proceed (e.g., due to a software error, hardware crash, or a deadlock abort).
4.  **Aborted**: After the transaction has been rolled back and the database has been restored to its state prior to the start of the transaction.
5.  **Committed**: After successful completion and changes are made permanent.

---

## 📝 2. Serializability & Concurrency Control

### 2.1 Concurrent Execution Anomalies
When multiple transactions execute simultaneously, several problems can occur:
*   **Lost Update Problem**: Two transactions read the same data, modify it, and write it back. The first modification is overwritten and lost.
*   **Dirty Read Problem**: Transaction T1 modifies data, T2 reads the modified data, but T1 then aborts. T2 has read data that "never existed".
*   **Unrepeatable Read**: T1 reads a value, T2 modifies it, and T1 reads it again and gets a different value.
*   **Phantom Read**: T1 executes a query that returns a set of rows. T2 inserts/deletes rows that satisfy T1's query. T1 repeats the query and gets a different set of rows.

### 2.2 Schedules
A schedule is a sequence of instructions that specify the chronological order in which instructions of concurrent transactions are executed.
*   **Serial Schedule**: Transactions are executed one after the other, with no interleaving. This guarantees consistency but has poor performance.
*   **Concurrent Schedule**: Instructions of different transactions are interleaved.

### 2.3 Conflict Serializability
A schedule is conflict serializable if it can be transformed into a serial schedule by swapping non-conflicting instructions.
*   **Conflicting Instructions**: Two instructions conflict if they belong to *different* transactions, they access the *same* data item, and at least *one* of them is a `Write` operation.
    *   Read-Read: NO Conflict
    *   Read-Write: CONFLICT
    *   Write-Read: CONFLICT
    *   Write-Write: CONFLICT
*   **Testing for Conflict Serializability (Precedence Graph)**:
    1. Create a node for each transaction.
    2. Draw a directed edge from $T_i$ to $T_j$ if $T_j$ reads a value written by $T_i$ (W-R conflict), or if $T_j$ writes a value read by $T_i$ (R-W conflict), or if $T_j$ writes a value written by $T_i$ (W-W conflict), *and* the operation in $T_i$ occurred before $T_j$.
    3. **Rule**: If the graph contains a cycle, the schedule is NOT conflict serializable. If it has no cycles, it IS conflict serializable.

### 2.4 View Serializability
A weaker condition than conflict serializability. A schedule is view serializable if it is "view equivalent" to some serial schedule. View equivalence means:
1.  **Initial Read**: If $T_i$ reads the initial value of item A in S1, it must do the same in S2.
2.  **Updated Read**: If $T_i$ reads a value of A written by $T_j$ in S1, it must do the same in S2.
3.  **Final Write**: If $T_i$ performs the final write on item A in S1, it must perform the final write on A in S2.
*Every conflict serializable schedule is view serializable, but not vice-versa (e.g., Blind Writes).*

### 2.5 Recoverability of Schedules
*   **Recoverable Schedule**: If $T_j$ reads a value written by $T_i$, then $T_i$ must commit *before* $T_j$ commits. (Prevents dirty reads leading to unrecoverable states).
*   **Cascadeless Schedule**: If $T_j$ reads a value written by $T_i$, then $T_i$ must commit *before* $T_j$ reads the value. (Prevents cascading rollbacks where aborting one transaction forces many others to abort).

---

## 📝 3. Concurrency Control Protocols

### 3.1 Lock-Based Protocols
*   **Shared Lock (S)**: If a transaction has an S-lock on item Q, it can read Q but not write it.
*   **Exclusive Lock (X)**: If a transaction has an X-lock on item Q, it can both read and write Q.
*   *Lock Compatibility Matrix*:
    *   S and S = Compatible
    *   S and X = Not Compatible
    *   X and S = Not Compatible
    *   X and X = Not Compatible

### 3.2 Two-Phase Locking (2PL) Protocol
Ensures conflict serializability. A transaction must acquire and release locks in two phases:
1.  **Growing Phase**: A transaction may obtain locks but may not release any locks.
2.  **Shrinking Phase**: A transaction may release locks but may not obtain any new locks.
*   **Strict 2PL**: A transaction must hold all its **exclusive** locks until it commits or aborts. (Ensures cascadeless schedules).
*   **Rigorous 2PL**: A transaction must hold **all** locks (shared and exclusive) until it commits or aborts.
*   *Crucial Note*: 2PL guarantees serializability, but it does **not prevent deadlocks**.

### 3.3 Timestamp-Based Protocols
Each transaction $T_i$ is issued a timestamp $TS(T_i)$ when it enters the system. The protocol maintains two timestamp values for each data item Q:
*   $W\text{-timestamp}(Q)$: The largest timestamp of any transaction that executed `Write(Q)` successfully.
*   $R\text{-timestamp}(Q)$: The largest timestamp of any transaction that executed `Read(Q)` successfully.
*   **Read Algorithm**: If $T_i$ issues `Read(Q)`:
    *   If $TS(T_i) < W\text{-timestamp}(Q)$, then $T_i$ needs to read a value that was already overwritten. `Read` is rejected, $T_i$ is rolled back.
    *   If $TS(T_i) \geq W\text{-timestamp}(Q)$, `Read` is executed, and $R\text{-timestamp}(Q)$ is updated.
*   **Write Algorithm**: If $T_i$ issues `Write(Q)`:
    *   If $TS(T_i) < R\text{-timestamp}(Q)$ OR $TS(T_i) < W\text{-timestamp}(Q)$, `Write` is rejected, $T_i$ is rolled back.
    *   Otherwise, `Write` executes.
*   *(Thomas Write Rule: A modification that ignores the $TS(T_i) < W\text{-timestamp}(Q)$ check, treating it as an obsolete blind write).*

---

## 📝 4. Deadlock Handling

A **deadlock** occurs when two or more transactions are waiting for locks held by each other, forming a cycle of dependencies.

### 4.1 Deadlock Prevention
Ensures the system never enters a deadlock state. Often implemented using timestamps. Let $T_i$ be the transaction requesting a lock, and $T_j$ be the transaction holding the lock.
*   **Wait-Die (Non-preemptive)**: 
    *   If $T_i$ is older than $T_j$ ($TS(T_i) < TS(T_j)$), $T_i$ is allowed to **Wait**.
    *   If $T_i$ is younger than $T_j$, $T_i$ **Dies** (aborts and restarts with its *original* timestamp to avoid starvation).
*   **Wound-Wait (Preemptive)**: 
    *   If $T_i$ is older than $T_j$, $T_i$ **Wounds** $T_j$ ($T_j$ is forced to abort).
    *   If $T_i$ is younger than $T_j$, $T_i$ is allowed to **Wait**.

### 4.2 Deadlock Detection & Recovery
*   **Detection**: The system constructs a **Wait-for Graph**. Nodes are transactions. A directed edge from $T_i$ to $T_j$ exists if $T_i$ is waiting for a lock held by $T_j$. If there is a cycle, a deadlock exists.
*   **Recovery**: Select a **victim** (a transaction to roll back) to break the cycle. Victim selection criteria: transaction that has done the least work, holds the fewest locks, or is the youngest. We must also prevent **starvation** (the same transaction being chosen as a victim repeatedly).

---

## 📝 5. Database Recovery System

Recovery ensures Atomicity and Durability in the face of failures (Transaction failure, System crash, Disk failure).

### 5.1 Log-Based Recovery
The log is a sequence of records maintaining information about update activities on the database. It is kept on **stable storage**.
Log record format: `<Ti, X, V_old, V_new>` (Transaction $T_i$ updated item X from old value to new value). Also `<Ti start>`, `<Ti commit>`, `<Ti abort>`.

*   **Deferred Database Modification**:
    *   All modifications are written *only* to the log. The actual database is updated *only after* the transaction commits.
    *   If the system crashes before `<Ti commit>`, the transaction is ignored. (No UNDO required).
    *   If it crashes after `<Ti commit>`, the log is used to REDO the transaction.
*   **Immediate Database Modification**:
    *   The database is updated while the transaction is still active. However, the log record must be written to stable storage *before* the database item is updated (Write-Ahead Logging / WAL rule).
    *   If a crash occurs before `<Ti commit>`, the log is used to UNDO the transaction using `V_old`.
    *   If a crash occurs after `<Ti commit>`, the log is used to REDO the transaction using `V_new`.

### 5.2 Checkpoints
Reading the entire log from the beginning after a crash is extremely slow.
*   **Algorithm**: Periodically, the system performs a checkpoint:
    1. Output all log records currently residing in main memory onto stable storage.
    2. Output all modified buffer blocks to the disk.
    3. Write a log record `<checkpoint L>` onto stable storage, where L is the list of currently active transactions.
*   **Recovery using Checkpoint**: The system scans backwards in the log to find the most recent `<checkpoint L>` record. It only needs to REDO or UNDO transactions that were active at the time of the checkpoint or started after it.

### 5.3 Shadow Paging
An alternative to log-based recovery. 
*   Maintains two page tables: a **Current Page Table** and a **Shadow Page Table**.
*   During transaction execution, the shadow page table is never modified. All updates are made to new, free blocks on the disk, and the current page table points to them.
*   **Commit**: To commit, the system simply updates the pointer on the disk to make the current page table become the new shadow page table.
*   **Recovery**: If a crash occurs, the current page table is discarded, and the system reverts to using the shadow page table. Fast recovery, but causes data fragmentation on disk.

---

## ❓ Deep-Dive Exam Questions & Solutions

**Q1: Consider the schedule: $R_1(A), W_1(A), R_2(A), W_2(A), R_1(B), W_1(B), R_2(B), W_2(B)$. Is this schedule conflict serializable? Provide a proof using a precedence graph.**
**Solution**:
Let's analyze the conflicts:
1. $W_1(A)$ is followed by $R_2(A)$ -> Conflict on A. This means $T_1$ must execute before $T_2$ ($T_1 \rightarrow T_2$).
2. $W_1(A)$ is followed by $W_2(A)$ -> Conflict on A. This also means $T_1 \rightarrow T_2$.
3. $W_1(B)$ is followed by $R_2(B)$ -> Conflict on B. This means $T_1 \rightarrow T_2$.
4. $W_1(B)$ is followed by $W_2(B)$ -> Conflict on B. This means $T_1 \rightarrow T_2$.
The precedence graph has nodes $T_1$ and $T_2$, with a directed edge from $T_1$ to $T_2$. There is NO cycle.
*Conclusion*: Yes, the schedule is conflict serializable. It is equivalent to the serial schedule $T_1 \rightarrow T_2$.

**Q2: What is the "Dirty Read" problem? Explain with an example.**
**Solution**: A dirty read occurs when a transaction reads data that has been modified by another transaction that has not yet committed. If that other transaction later aborts, the first transaction has read data that technically never existed in the database's committed state.
*Example*: 
*   $T_1$ reads Account A (balance 100).
*   $T_1$ adds 50 and writes A (balance is now 150 in buffer).
*   $T_2$ reads Account A (reads the uncommitted 150).
*   $T_2$ uses 150 to calculate interest and commits.
*   $T_1$ encounters a division-by-zero error later in its code and ABORTS. The system rolls back A to 100.
*   Now, $T_2$ has committed an interest calculation based on a phantom value of 150. This is a severe inconsistency caused by a dirty read.

**Q3: Detail the difference between Strict 2PL and Rigorous 2PL.**
**Solution**: Both protocols guarantee conflict serializability by forcing transactions to acquire locks in a growing phase and release them in a shrinking phase.
*   **Strict 2PL**: Requires that all **Exclusive (X)** locks be held until the transaction commits or aborts. Shared (S) locks can be released earlier (during the shrinking phase). This ensures that no other transaction can read or write a value modified by an uncommitted transaction, guaranteeing cascadeless schedules.
*   **Rigorous 2PL**: Stricter still. Requires that **ALL locks (both S and X)** be held until the transaction commits or aborts. This is easier to implement because the shrinking phase simply becomes the commit/abort action itself, and transactions are serialized in the exact order they commit.

**Q4: How does the Write-Ahead Logging (WAL) protocol work in immediate database modification?**
**Solution**: In immediate modification, the database buffers on the disk can be overwritten before a transaction commits. If the system crashes, these uncommitted changes must be undone. The WAL protocol states two rules to make this safe:
1. Before a data block is written to disk, the corresponding log record `<Ti, X, V_old, V_new>` must be written to stable storage (the log disk). This ensures the `V_old` value is safely stored to allow for an UNDO if needed.
2. Before a transaction $T_i$ is considered committed, the `<Ti commit>` log record must be output to stable storage.

**Q5: A system uses the Wait-Die deadlock prevention scheme. Transaction T1 (Timestamp 10) holds a lock on item X. Transaction T2 (Timestamp 20) requests a lock on X. Transaction T3 (Timestamp 5) requests a lock on X. Describe what happens.**
**Solution**: 
Remember: Smaller timestamp = Older transaction.
*   $T_1$ is holding the lock.
*   $T_2$ (TS=20) requests the lock. $T_2$ is younger than $T_1$ (TS=10). In Wait-Die, if Younger requests from Older, Younger **Dies**. Therefore, $T_2$ is aborted and rolled back.
*   $T_3$ (TS=5) requests the lock. $T_3$ is older than $T_1$ (TS=10). In Wait-Die, if Older requests from Younger, Older **Waits**. Therefore, $T_3$ enters the wait queue for item X.
