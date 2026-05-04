# MODULE 5 — Storage Strategies, Distributed Databases & NoSQL
**Course:** Database Management Systems (CS2009) | **CO5**

---

## Table of Contents
1. [Storage Architecture](#1-storage-architecture)
2. [File and Record Organization](#2-file-and-record-organization)
3. [Types of Indexes](#3-types-of-indexes)
4. [B-Tree and B+ Tree](#4-b-tree-and-b-tree)
5. [Hashing](#5-hashing)
6. [Data Dictionary](#6-data-dictionary)
7. [Distributed Databases](#7-distributed-databases)
8. [Introduction to NoSQL](#8-introduction-to-nosql)
9. [Practice Questions & Solutions](#9-practice-questions--solutions)

---

## 1. Storage Architecture

### Storage Hierarchy

Data in DBMS is stored across different types of storage, organized in a hierarchy by speed and cost:

```
                 CPU Registers
                 ↑ (fastest, most expensive, smallest)
                 Cache (L1, L2, L3)
                 Main Memory (RAM) — Volatile
                 Flash/SSD — Non-volatile
                 Magnetic Disk (HDD) — Non-volatile
                 Optical Disk (CD/DVD) — Non-volatile
                 Magnetic Tape — Non-volatile
                 ↓ (slowest, cheapest, largest)
```

### Key Storage Types

| Storage | Speed | Capacity | Volatile? | Use |
|---|---|---|---|---|
| **Main Memory (RAM)** | ns | GB | Yes | Buffer pool, active data |
| **SSD** | μs | TB | No | Hot data, indexes |
| **HDD** | ms | TB | No | Main database files |
| **Tape** | seconds | PB | No | Backup, archiving |

### Disk Organization

A magnetic disk consists of:
- **Platters:** Multiple circular plates coated with magnetic material
- **Tracks:** Concentric circles on each platter
- **Sectors:** Divisions of a track (smallest readable unit = typically 512 bytes)
- **Blocks/Pages:** Group of sectors = unit of data transfer between disk and memory (4KB–64KB)
- **Cylinder:** Set of tracks at the same position on all platters

**Access Time = Seek Time + Rotational Latency + Transfer Time**
- **Seek time:** Time to move disk arm to correct track (~5–15ms)
- **Rotational latency:** Time for disk to rotate to correct sector (~3–6ms)
- **Transfer time:** Time to read/write the data block (~0.1ms/block)

**Key insight:** Minimizing disk I/O is the primary goal of DBMS storage management.

### Buffer Manager

The **buffer pool** is a portion of main memory managed by the DBMS for caching disk blocks.

**Buffer Replacement Policies:**
- **LRU (Least Recently Used):** Replace the block that was least recently accessed
- **MRU (Most Recently Used):** Replace the block most recently used (useful for sequential scans)
- **Clock (Approximation of LRU):** Reference bit; sweep clock hand

**Pinned Blocks:** Blocks currently being used cannot be evicted from buffer.

---

## 2. File and Record Organization

### How Records are Stored

A **file** on disk is divided into **fixed-size disk blocks** (pages). Records in a file can be organized in several ways.

### Types of Record Organization

#### Fixed-Length Records
All records have the same size. Simple to implement.
- Easy to access record i: starts at offset `i × record_size`
- Deleted records handled by marking or by moving last record to fill gap

> **Example:** Each Student record = 100 bytes. Record 3 is at offset 300 bytes from start of file.

#### Variable-Length Records
Records have different sizes (due to variable-length fields like VARCHAR, or null values).

Organized with:
- **Fixed part:** Fixed-length attributes + offsets to variable-length fields
- **Variable part:** Actual variable-length data

**Slotted Page Structure:**
- Header: number of records, free space pointer, array of (offset, size) for each record
- Records stored from end of page backward
- Allows records to be moved within page without affecting external pointers

### File Organization Methods

#### 1. Heap File (Unordered)
Records inserted in any order; new records added to end.
- **Insert:** O(1) — just append
- **Search:** O(n) — linear scan (slow for large files)
- **Delete:** Mark as deleted or compact

> **Best for:** Bulk loading, write-heavy workloads.

#### 2. Sequential (Sorted) File
Records sorted by a **search key** (ordering key).
- **Search:** O(log n) — binary search
- **Insert:** O(n) — need to maintain order (may use overflow chains)
- **Delete:** Logical deletion + periodic reorganization

> **Best for:** Range queries on the sort key.

#### 3. Hash File
Records placed in **buckets** determined by a hash function on the search key.
- **Search:** O(1) average — compute hash, go to bucket
- **Insert:** O(1) average
- **Range queries:** Poor (hash doesn't preserve order)

#### 4. Clustered File
Related records from different relations stored together in the same block.

> **Example:** Store each `Department` record with all its `Employee` records in the same block.
> Useful for queries that frequently join departments and employees.

---

## 3. Types of Indexes

An **index** is a data structure that speeds up retrieval of records based on specific attributes.

**Index key:** Attribute(s) used to look up records.  
**Search key** (in index context): Attribute(s) on which the index is built.

### 3.1 Dense vs. Sparse Index

**Dense Index:** One index entry for **every record** in the file.
- Faster lookup but more storage space

**Sparse Index:** Index entries only for **some records** (e.g., only for each block's first record).
- Less storage, but may need to scan within the block after finding approximate location
- Only works on **sorted** files

```
Dense Index:                Sparse Index:
[10 → Block 1]              [10 → Block 1]   ← first record of block
[20 → Block 1]              [40 → Block 2]   ← first record of block
[30 → Block 1]              [70 → Block 3]
[40 → Block 2]
[50 → Block 2]
```

### 3.2 Primary Index (Clustering Index)

- Built on the **ordering key** of the file (the attribute by which the file is sorted)
- One index entry per block (sparse) — points to first record of each block
- Records are **physically ordered** by the index key
- **Only ONE primary index** per file (file has one physical order)

> **Example:** Students file sorted by StudentID. Primary index on StudentID.
> - Index entry for each disk block → fewer index entries → fits in memory

### 3.3 Secondary Index (Non-Clustering Index)

- Built on a **non-ordering field**
- Must be **dense** (can't be sparse since file is not sorted by this key)
- Multiple secondary indexes can exist
- Points to records via **buckets** (bucket pointers for duplicate key values)

> **Example:** Students file sorted by StudentID, but we need fast lookup by Name.
> - Secondary index on Name → maps each name to the block(s) containing that student

**Disadvantage:** Does not speed up sequential access; each index entry may point to a different block → many random disk reads.

### 3.4 Multilevel Index

When the primary index itself is too large to fit in memory, build an index **on the index** — creating a multi-level index.

```
Level 3 (Master Index) ← fits in memory
     ↓
Level 2 (Secondary Index on disk)
     ↓
Level 1 (Primary Index on disk)
     ↓
Data File
```

This is the conceptual basis for B+ trees.

### 3.5 Clustered vs. Non-Clustered Index

| Feature | Clustered Index | Non-Clustered Index |
|---|---|---|
| **Physical order** | Data file sorted by index key | Data file NOT sorted by index key |
| **Count** | One per table | Multiple per table |
| **Range queries** | Efficient | Inefficient (scattered reads) |
| **Insert/Delete** | Expensive (maintain order) | Cheaper |

---

## 4. B-Tree and B+ Tree

### 4.1 B-Tree (Balanced Tree)

A B-Tree of order m (or degree t) has these properties:
- Every node has at most **m children**
- Every non-leaf node (except root) has at least **⌈m/2⌉** children
- The root has at least 2 children (if not a leaf)
- All leaves are at the same level (perfectly balanced)
- A node with k children contains k−1 search key values

**Structure of B-Tree Node (order m):**

```
| P1 | K1 | P2 | K2 | P3 | K3 | P4 |
 ptr  key  ptr  key  ptr  key  ptr
```

Each Ki is a search key; Pi are pointers to children.

**In B-Tree:** Each node can store **data records** directly (not just keys) → search can stop at any level.

> **Example:** B-Tree of order 3:
> ```
>            [30]
>           /     \
>      [10, 20]   [40, 50]
> ```

**Disadvantage of B-Tree:** Data records at non-leaf nodes make it complex; sequential access requires traversal.

---

### 4.2 B+ Tree

The **B+ Tree** is the most widely used index structure in DBMS (used in MySQL InnoDB, PostgreSQL, Oracle).

**Differences from B-Tree:**
- **All data records** are stored only at **leaf nodes** (internal nodes store only keys for routing)
- **Leaf nodes** are linked together in a **linked list** → supports efficient sequential/range scans
- Internal nodes have more keys (no data pointers) → tree is shorter (fewer levels)

**Structure:**

```
Internal Node: | P1 | K1 | P2 | K2 | P3 |
                ptr  key  ptr  key  ptr

Leaf Node:     | K1 | Ptr1 | K2 | Ptr2 | K3 | Ptr3 | Next→
                key   data   key   data   key   data   next leaf
```

**Properties of B+ Tree of order n:**
- Internal node: at most n−1 keys, n pointers (to children)
- Internal node: at least ⌈n/2⌉ − 1 keys (except root)
- Leaf node: at most n−1 key-pointer pairs + 1 pointer to next leaf
- Leaf node: at least ⌈(n−1)/2⌉ key-pointer pairs

### B+ Tree Height
For n keys and order m:
- **Height ≈ ⌈log_⌈m/2⌉(n)⌉**
- Very low height → at most 3–4 disk reads for ANY search

> **Example:** B+ tree of order 4, with 1 million records:
> Height ≈ log_2(1,000,000) ≈ 20 levels? No!
> With order 4: log_2(1M) ≈ 20, but internal nodes store 3 keys each → height ≈ 5–7 levels.
> In practice, with order 100+, height is 3–4.

### B+ Tree Operations

#### Search
1. Start at root
2. At each internal node: find the right child pointer (binary search on keys)
3. Reach leaf: search for the key in the leaf
4. Cost: O(log_n(N)) disk reads

#### Insertion
1. Search for correct leaf
2. If leaf has space: insert key there
3. If leaf is full: **split** the leaf into two, push up the middle key to parent
4. If parent is full: split again, propagate up
5. If root splits: new root is created, height increases by 1

> **Example:** Insert 35 into B+ tree of order 4:
> Root: [10, 20, 30]
> Leaf for 35: [30, ...]
> If leaf is full (has 3 keys already): split → two leaves, push up 35 to parent.

#### Deletion
1. Search for the key in the leaf
2. Delete from leaf
3. If leaf is now underflowing (< ⌈(n-1)/2⌉ entries):
   - Try to **borrow** from sibling
   - If not possible: **merge** with sibling, remove separator from parent
4. Propagate merges upward if needed

### B+ Tree vs B-Tree

| Feature | B-Tree | B+ Tree |
|---|---|---|
| **Data storage** | All nodes | Leaf nodes only |
| **Sequential scan** | Slower (traverse tree) | Fast (linked leaves) |
| **Internal node capacity** | Fewer keys (stores data too) | More keys (routing only) |
| **Search** | May stop at any level | Always reaches leaf |
| **Usage** | Less common | Standard in DBMS |

---

## 5. Hashing

### Static Hashing

A **hash function h** maps a search key K to a **bucket** number (0 to B−1).

```
h(K) = K mod B  (simple hash function)
```

Each bucket contains one or more disk blocks.

> **Example:** Hash on StudentID with 5 buckets (B = 5):
> - h(101) = 101 mod 5 = 1 → Bucket 1
> - h(102) = 102 mod 5 = 2 → Bucket 2
> - h(105) = 105 mod 5 = 0 → Bucket 0

**Collision:** Two keys hash to the same bucket.  
**Overflow:** Bucket is full; use **overflow chains** (linked list of overflow buckets).

**Ideal hash function:** Uniform distribution across all buckets.

**Problem with Static Hashing:** 
- Fixed number of buckets → too many → wasted space, too few → many overflow chains
- Solution: **Dynamic Hashing**

### Dynamic Hashing

#### Extendible Hashing
- Use the first **d bits** of the hash value (global depth d)
- **Directory:** Array of 2^d pointers to buckets (stored in main memory)
- When a bucket overflows: split the bucket, double directory if needed

> **Example (d=2):**
> Directory: [00 → B0, 01 → B1, 10 → B2, 11 → B3]
> If B1 overflows: split into B1 and B1', update directory

**Advantage:** Only overflowing bucket is split; directory doubles only when needed.

#### Linear Hashing
- Buckets split **in a fixed linear order**, regardless of which bucket overflows
- No directory — uses two hash functions alternately

### Comparison: Hash vs B+ Tree Index

| Feature | Hash Index | B+ Tree Index |
|---|---|---|
| **Equality search** | O(1) — excellent | O(log n) — good |
| **Range search** | O(n) — poor | O(log n + k) — excellent |
| **Insertion** | O(1) average | O(log n) |
| **Deletion** | O(1) average | O(log n) |
| **Ordered scan** | Not supported | Supported |
| **Best use case** | Point queries (=) | Range queries, sorted access |

---

## 6. Data Dictionary

The **data dictionary** (system catalog) is a special database maintained by the DBMS that stores **metadata** about the database itself.

### Information Stored

| Category | Examples |
|---|---|
| **Schema Information** | Table names, column names, data types, constraints |
| **Index Information** | Which indexes exist, which columns indexed, type of index |
| **Statistical Information** | Number of tuples per table, distribution of values (for query optimization) |
| **User Information** | User accounts, privileges, roles |
| **View Definitions** | SQL text of views |
| **Integrity Constraints** | Primary keys, foreign keys, check constraints |

### Role in Query Processing
The query optimizer consults the data dictionary to:
- Determine which indexes are available
- Estimate cardinality of relations (for cost estimation)
- Check user authorization
- Verify integrity constraints

---

## 7. Distributed Databases

### What is a Distributed Database?

A **distributed database** is a collection of data that is stored across multiple computers (nodes) connected by a network, but appears as a single database to users.

> **Example:** A bank with branches in Mumbai, Delhi, and Bangalore. Each city's data is stored locally, but customers can access accounts from any branch.

### Homogeneous vs. Heterogeneous

| Type | Description | Example |
|---|---|---|
| **Homogeneous** | All nodes run the **same DBMS** software and schema | All nodes: PostgreSQL |
| **Heterogeneous** | Nodes run **different DBMS** software or have different schemas | Node 1: Oracle, Node 2: MySQL |

**Heterogeneous systems** require middleware (mediators) to translate queries between systems.

### Data Fragmentation

**Fragmentation** = partitioning data across multiple sites.

#### Horizontal Fragmentation (Sharding)
Different **rows** of a table stored at different sites.

> **Example:** Student table fragmented by department:
> - Site 1 (Odisha): students where Dept = 'CSE' or Dept = 'ECE'
> - Site 2 (Delhi): students where Dept = 'MECH' or Dept = 'CIVIL'

```sql
-- Fragment 1 (Site 1):
σ_Dept='CSE'(Student) ∪ σ_Dept='ECE'(Student)

-- Fragment 2 (Site 2):
σ_Dept='MECH'(Student) ∪ σ_Dept='CIVIL'(Student)
```

#### Vertical Fragmentation
Different **columns** of a table stored at different sites.

> **Example:** Employee table:
> - Site 1: EmpID, Name, DeptID (frequently accessed)
> - Site 2: EmpID, Salary, BankAccount (sensitive financial data)

```
Employee = Site1_Fragment ⋈ Site2_Fragment (join on EmpID)
```

#### Mixed Fragmentation
Combination of horizontal and vertical.

### Data Replication

**Replication** = storing copies of data at multiple sites.

| Type | Description | Trade-off |
|---|---|---|
| **Full Replication** | Entire database at every site | Highest read availability, expensive updates |
| **No Replication** | Each fragment stored at exactly one site | Faster updates, lower availability |
| **Partial Replication** | Some fragments replicated, some not | Balance between above |

**Benefits of Replication:**
- **Availability:** If one site fails, data still accessible from replicas
- **Performance:** Local reads, no network overhead

**Drawbacks:**
- **Update propagation:** All replicas must be updated (consistency challenge)
- **Storage cost**

### Data Transparency

**Transparency** = users don't need to know where data is stored or how it's fragmented.

| Level | Description |
|---|---|
| **Fragmentation Transparency** | Users unaware that data is fragmented |
| **Replication Transparency** | Users unaware that multiple copies exist |
| **Location Transparency** | Users don't need to specify where data is |
| **Local Mapping Transparency** | Users use same query language regardless of site's DBMS |

---

## 8. Introduction to NoSQL

### Why NoSQL?

Relational databases (RDBMS) are great for structured data, but struggle with:
- Massive **scale** (billions of records, petabytes of data)
- **Unstructured/semi-structured** data (JSON, XML, images)
- **High availability** requirements (always-on systems)
- **Rapid schema evolution** (startup agility)
- **Distributed** storage across commodity servers

> **Examples:** Facebook stores 100+ billion photos; Google processes exabytes of data daily — these don't fit neatly into relational tables.

### NoSQL Properties (BASE)

NoSQL systems trade ACID for **BASE**:

| Property | Description |
|---|---|
| **Basically Available** | System guarantees availability (may return stale data) |
| **Soft state** | State of system may change over time (eventual consistency) |
| **Eventually Consistent** | System will become consistent over time (not immediately) |

### CAP Theorem

For any distributed data store, you can guarantee at most **2 of 3**:
- **C**onsistency: All nodes see the same data at the same time
- **A**vailability: Every request gets a response (may not be latest data)
- **P**artition Tolerance: System continues despite network partitions

NoSQL systems typically choose **AP** (Available + Partition Tolerant) or **CP** (Consistent + Partition Tolerant).

### Types of NoSQL Databases

#### 1. Key-Value Stores

**Simplest model:** Data stored as key-value pairs (like a giant hash table).

- **Schema:** None (value can be anything — string, JSON, binary)
- **Operations:** get(key), put(key, value), delete(key)
- **Use case:** Caching, session management, shopping carts

> **Examples:** Redis, DynamoDB, Riak, Memcached

> **Example:**
> ```
> Key: "user:101"
> Value: {"name": "Raj", "age": 21, "dept": "CSE"}
>
> get("user:101") → returns the JSON above
> ```

#### 2. Document Stores

**Data model:** Semi-structured documents (usually JSON or BSON).

- **Schema:** Flexible (each document can have different fields)
- **Operations:** CRUD on documents; can query inside document fields
- **Use case:** Content management systems, catalogs, user profiles

> **Examples:** MongoDB, CouchDB, Firestore

> **Example:**
> ```json
> {
>   "_id": "101",
>   "name": "Raj",
>   "age": 21,
>   "dept": "CSE",
>   "courses": ["DBMS", "OS", "CN"],
>   "address": {
>     "city": "Bhubaneswar",
>     "state": "Odisha"
>   }
> }
> ```
> Note: `courses` is an array (not allowed in 1NF!), `address` is a nested object.

#### 3. Column-Family Stores (Wide-Column Stores)

**Data model:** Rows with dynamic columns organized into **column families**.

- Each row can have **different columns** (sparse representation)
- Designed for **very wide tables** (millions of columns per row)
- Data stored column-by-column on disk (efficient for analytics)

> **Examples:** Apache Cassandra, HBase, Google Bigtable

> **Example (HBase-like):**
> ```
> Row Key: "student:101"
>   Column Family "info":
>     name → "Raj"
>     age  → "21"
>   Column Family "courses":
>     CS101 → "A"
>     CS102 → "B"
> ```

**vs. Relational:** In relational, all rows must have same columns (NULL for missing). In column families, each row only stores its own columns.

#### 4. Graph Databases

**Data model:** Nodes (vertices) and Edges (relationships).

- **Use case:** Social networks, recommendation engines, fraud detection, knowledge graphs
- **Queries:** Find shortest path, find all friends-of-friends, detect communities

> **Examples:** Neo4j, Amazon Neptune, ArangoDB

> **Example:**
> ```
> (Raj) --[FRIENDS_WITH]--> (Priya)
> (Raj) --[ENROLLED_IN]--> (DBMS Course)
> (DBMS Course) --[TAUGHT_BY]--> (Dr. Sharma)
> ```
> Query: "Find all students taught by Dr. Sharma" → traverse graph from Dr. Sharma.

### Comparison Summary

| Type | Examples | Use Case | Query |
|---|---|---|---|
| **Key-Value** | Redis, DynamoDB | Caching, sessions | By key only |
| **Document** | MongoDB, CouchDB | CMS, catalogs | By any field |
| **Column-Family** | Cassandra, HBase | Analytics, IoT | By row key + column |
| **Graph** | Neo4j, Neptune | Social, fraud, knowledge | Graph traversal |

### SQL vs NoSQL

| Feature | SQL (Relational) | NoSQL |
|---|---|---|
| **Schema** | Fixed | Flexible |
| **Scalability** | Vertical (scale up) | Horizontal (scale out) |
| **ACID** | Full ACID | BASE (eventual consistency) |
| **Relationships** | Joins | Embedded/denormalized |
| **Query Language** | SQL | DB-specific API/query language |
| **Maturity** | Decades of use | Newer, evolving |
| **Best for** | Complex queries, transactions | Scale, flexibility, speed |

---

## 9. Practice Questions & Solutions

### Short Answer Questions

**Q1. What is the difference between a primary index and a secondary index?**

**Answer:**

| Aspect | Primary Index | Secondary Index |
|---|---|---|
| **Built on** | Ordering key of sorted file | Non-ordering attribute |
| **Density** | Sparse (one entry per block) | Dense (one entry per record) |
| **Count** | One per file | Multiple allowed |
| **Range queries** | Very efficient | Less efficient (scattered) |
| **Physical order** | File IS sorted by this key | File NOT sorted by this key |

---

**Q2. Why is B+ tree preferred over B-tree for database indexes?**

**Answer:**
1. **Sequential access:** B+ tree leaves form a linked list → range queries and ordered scans are very efficient (just traverse leaf chain). B-tree requires tree traversal.
2. **More keys per internal node:** Since internal nodes don't store data pointers, they hold more keys → fewer tree levels → fewer disk reads.
3. **Predictable search:** Every search reaches the leaf → consistent O(log n) performance. B-tree may terminate at any level.
4. **All records in one level:** Much better for full table scans and range queries.

---

**Q3. Explain the three types of data fragmentation with examples.**

**Answer:**
- **Horizontal (Sharding):** Different rows at different sites. Example: Customer records for North India at Site-Delhi, South India at Site-Bangalore. Useful when users access data local to their region.

- **Vertical:** Different columns at different sites. Example: Employee personal info at HR site, salary info at Finance site. Useful for security (sensitive columns isolated) and performance (frequently accessed columns together).

- **Mixed:** Combination. First apply horizontal fragmentation, then vertical (or vice versa). Example: North India employee personal info at one site, North India employee salary at another site.

---

**Q4. What is the CAP theorem? How does it relate to NoSQL systems?**

**Answer:**
The CAP theorem (Brewer's theorem) states that a distributed system can provide at most 2 of:
- **Consistency (C):** All nodes see the same data simultaneously
- **Availability (A):** Every request receives a response
- **Partition Tolerance (P):** System operates despite network partitions

Since network partitions are unavoidable in real distributed systems, the practical choice is between CA, CP, and AP:
- **CP systems** (e.g., HBase, Zookeeper): Consistent + Partition tolerant; may reject requests during partition to maintain consistency
- **AP systems** (e.g., Cassandra, DynamoDB): Available + Partition tolerant; may return stale data during partition
- **CA systems:** Only possible if there are no network partitions (not realistic for distributed systems)

NoSQL systems choose AP for high availability and scale (e.g., social media "likes" don't need perfect consistency).

---

**Q5. Compare static and dynamic hashing.**

**Answer:**

| Feature | Static Hashing | Dynamic Hashing |
|---|---|---|
| **Buckets** | Fixed number | Grows/shrinks dynamically |
| **Hash function** | Fixed | Changes as buckets change |
| **Overflow** | Overflow chains (performance degrades) | Bucket splitting (no long chains) |
| **Space** | Wasted if under-full; overflow if over-full | Better space utilization |
| **Implementation** | Simple | More complex |
| **Examples** | Simple hash files | Extendible hashing, Linear hashing |

---

### Indexing Exercises

**Q6.** A B+ tree of order 5 stores 1000 records. What is the maximum number of levels?

**Answer:**
Minimum keys per internal node = ⌈5/2⌉ − 1 = 2
Minimum keys per leaf = ⌈(5−1)/2⌉ = 2

At each level, minimum fan-out = ⌈5/2⌉ = 3
Height h satisfies: 3^h ≥ 1000
h ≥ log_3(1000) = 6.29
**Maximum height ≈ 7 levels** (including leaf level)

---

**Q7.** Given hash function h(K) = K mod 5, place the following keys into buckets:
Keys: 25, 12, 38, 7, 20, 41, 15

**Answer:**
- h(25) = 0 → Bucket 0
- h(12) = 2 → Bucket 2
- h(38) = 3 → Bucket 3
- h(7) = 2 → Bucket 2
- h(20) = 0 → Bucket 0
- h(41) = 1 → Bucket 1
- h(15) = 0 → Bucket 0

| Bucket | Keys |
|---|---|
| 0 | 25, 20, 15 |
| 1 | 41 |
| 2 | 12, 7 |
| 3 | 38 |
| 4 | (empty) |

---

### MCQs

**Q1.** Which index is built on a non-ordering attribute of a file?
- a) Primary index  
- b) Clustering index  
- c) Secondary index  
- d) Dense index

**Answer: c) Secondary index**

---

**Q2.** In a B+ tree, data records are stored in:
- a) Root node only  
- b) All nodes  
- c) Leaf nodes only  
- d) Internal nodes only

**Answer: c) Leaf nodes only**

---

**Q3.** Which NoSQL database type is best suited for social network data?
- a) Key-Value store  
- b) Document store  
- c) Graph database  
- d) Column-family store

**Answer: c) Graph database**

---

**Q4.** The CAP theorem states that a distributed system can satisfy at most:
- a) 1 of 3 properties  
- b) 2 of 3 properties  
- c) All 3 properties  
- d) None of the properties

**Answer: b) 2 of 3 properties**

---

**Q5.** Which hashing technique grows the directory by doubling when a bucket splits and the local depth equals the global depth?
- a) Static hashing  
- b) Linear hashing  
- c) Extendible hashing  
- d) Consistent hashing

**Answer: c) Extendible hashing**

---

**Q6.** Vertical fragmentation of a distributed database is performed by:
- a) Distributing rows across sites  
- b) Distributing columns across sites  
- c) Replicating all data at all sites  
- d) Distributing both rows and columns

**Answer: b) Distributing columns across sites**

---

### Long Answer Practice

**Q1.** Draw a B+ tree of order 4 by inserting the following keys in sequence:
10, 20, 30, 40, 50, 15, 25

*(Exercise: Start with an empty tree; insert each key, splitting when a node becomes full — order 4 means max 3 keys per node)*

**Q2.** Design a MongoDB document schema for a university database with Students, Courses, and Enrollments. Compare it with an equivalent relational schema and discuss trade-offs.

**Q3.** Compare RDBMS and NoSQL using the example of designing a database for a large-scale e-commerce platform (like Amazon or Flipkart). Which would you choose for product catalog, user sessions, order processing, and product recommendations? Justify each choice.

---

*End of Module 5 Notes*

---

## Complete Course Summary

| Module | Topics | Key Concepts |
|---|---|---|
| **M1** | Introduction | E-R model, Schemas, Relational model, Codd's rules |
| **M2** | Query Languages | Relational Algebra, SQL, Query Optimization |
| **M3** | Database Design | FDs, Armstrong's axioms, 1NF–5NF normalization |
| **M4** | Transactions | ACID, Serializability, Locking, Recovery |
| **M5** | Storage & Advanced | B+ trees, Hashing, Distributed DB, NoSQL |

**Recommended Study Order:** M1 → M2 → M3 → M4 → M5

**Primary Textbook:** Silberschatz, Korth & Sudarshan, *Database System Concepts*, 6th Ed.

---

*End of DBMS Course Notes (CS2009)*
