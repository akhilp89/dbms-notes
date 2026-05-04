# 🟣 MODULE 5: Storage Strategies, Distributed & NoSQL DBs

## 📝 1. Storage Architecture & File Organization

### 1.1 Storage Hierarchy
*   **Primary Storage**: Cache, Main Memory (RAM). Very fast, volatile (loses data on power loss), expensive, limited capacity.
*   **Secondary Storage**: Magnetic Disks, Solid State Drives (SSD). Slower than RAM, non-volatile (retains data), cheaper, large capacity. Online storage.
*   **Tertiary Storage**: Magnetic Tape, Optical Disks. Very slow, non-volatile, cheapest, massive capacity. Used for offline archival backups.

### 1.2 File Organization
A database is stored as a collection of files. Each file is a sequence of records. Each record is a sequence of fields.
*   **Heap File Organization**: Records are placed anywhere in the file where there is free space.
    *   *Pros*: Insertion is extremely fast ($O(1)$).
    *   *Cons*: Searching for a specific record requires a linear scan (very slow).
*   **Sequential File Organization**: Records are sorted based on the value of a "Search Key".
    *   *Pros*: Excellent for range queries (e.g., salary between 50K and 60K) and sequential processing.
    *   *Cons*: Insertions and deletions are expensive. To maintain sort order, records must be physically moved, or overflow blocks must be managed.
*   **Hashing File Organization**: A hash function is applied to the search key to compute the block address where the record should be stored.
    *   *Pros*: Extremely fast for exact-match queries ($O(1)$ on average).
    *   *Cons*: Terrible for range queries because the hash function scatters adjacent keys randomly across the disk.

## 📝 2. Indexing Techniques

Indexes are auxiliary data structures used to speed up the retrieval of records in response to specific search conditions. Without an index, the DBMS must do a full table scan.

### 2.1 Basic Concepts
*   **Search Key**: The attribute(s) used to look up records in a file.
*   **Index Entry**: Consists of a `<search-key value, pointer(s)>` pair.
*   **Dense Index**: An index entry appears for *every* search-key value in the file. Faster lookups, but uses more disk space.
*   **Sparse Index**: An index entry appears for only *some* search-key values. Requires the base file to be sequentially ordered. Uses less space, slightly slower.

### 2.2 Ordered Indices
*   **Primary Index**: The index whose search key specifies the sequential order of the file. (Also called clustering index if the file is sorted on this key but it's not the primary key). The base file must be sorted.
*   **Secondary Index**: An index whose search key specifies an order *different* from the sequential order of the file. Secondary indices MUST be dense.

### 2.3 B-Tree Index Files
A balanced search tree designed to work well on magnetic disks by minimizing disk I/O.
*   **Structure**: Every node contains up to $n$ pointers and $n-1$ search keys. Keys are sorted.
*   **Properties**: 
    *   It is perfectly balanced (all leaves are at the same depth).
    *   Nodes are kept between half-full and completely full.
*   **Difference from Binary Tree**: Nodes have high fan-out (e.g., 100 pointers per node), making the tree very shallow (typically height 3 or 4), meaning very few disk reads are needed to reach the bottom.
*   *Data pointers can be stored in internal nodes*.

### 2.4 B+ Tree Index Files
The most widely used index structure in modern relational databases.
*   **Structure**: Similar to B-Tree, but with a crucial difference: **All data pointers are stored ONLY at the leaf nodes**.
*   **Internal Nodes**: Contain only search keys and tree pointers (acting solely as a routing map). Because they lack data pointers, they can hold more keys, making the tree even shallower than a B-Tree.
*   **Leaf Nodes**: Contain the actual data pointers. Crucially, the leaf nodes are **linked together sequentially via pointers** (like a linked list).
*   *Advantage*: This linked-list structure at the leaf level makes **range queries** and **sequential scans** incredibly fast.

### 2.5 Hashing
*   **Static Hashing**: The number of buckets (blocks) is fixed. Can lead to bucket overflow as data grows, requiring overflow chaining.
*   **Dynamic Hashing (Extendible Hashing)**: The number of buckets grows and shrinks dynamically as the database changes, avoiding severe performance degradation. Uses a directory of pointers that doubles in size when a bucket splits.

## 📝 3. Distributed Databases

A distributed database system consists of loosely coupled sites that share no physical components.

### 3.1 Architectures
*   **Homogeneous**: All sites use the identical DBMS software, are aware of each other, and agree to cooperate in processing user requests.
*   **Heterogeneous**: Sites may run different DBMS products, with different underlying data models. Requires complex gateways to translate queries.

### 3.2 Data Storage in Distributed Systems
*   **Data Replication**: The system maintains multiple copies of data, stored in different sites.
    *   *Pros*: High availability (if one site fails, data is still accessible), faster local reads.
    *   *Cons*: Increased overhead on updates (must update all copies to maintain consistency).
*   **Data Fragmentation**: The system partitions the relation into several fragments and stores each at a different site.
    *   **Horizontal Fragmentation**: Splits the table by rows. (e.g., Site A stores employees in NY, Site B stores employees in LA). Reconstructed using UNION.
    *   **Vertical Fragmentation**: Splits the table by columns. (e.g., Site A stores Employee Salary info, Site B stores Employee Health info). Reconstructed using Natural JOIN. *Rule*: The primary key must be included in every fragment.

### 3.3 Data Transparency
The user should be shielded from the physical details of the distribution.
*   **Fragmentation Transparency**: User doesn't know the data is fragmented.
*   **Replication Transparency**: User doesn't know there are multiple copies.
*   **Location Transparency**: User doesn't need to know the physical location of the data to query it.

## 📝 4. Introduction to NoSQL

"Not Only SQL" databases emerged to handle the massive scale, diverse data types, and high-velocity requirements of modern web applications that traditional Relational DBMSs struggled with.

### 4.1 CAP Theorem
States that it is impossible for a distributed data store to simultaneously provide more than two out of the following three guarantees:
1.  **Consistency**: Every read receives the most recent write or an error.
2.  **Availability**: Every request receives a non-error response, without the guarantee that it contains the most recent write.
3.  **Partition Tolerance**: The system continues to operate despite an arbitrary number of messages being dropped/delayed by the network between nodes.
*Relational DBs usually prioritize CA. NoSQL DBs often prioritize AP or CP, accepting "Eventual Consistency".*

### 4.2 Types of NoSQL Databases
1.  **Key-Value Stores**: The simplest form. Data is stored as an associative array of key-value pairs. Very fast. (e.g., Redis, Amazon DynamoDB).
2.  **Document Stores**: Data is stored in flexible, JSON-like documents. Schema-less. Great for semi-structured data. (e.g., MongoDB, CouchDB).
3.  **Column-Family Stores**: Data is stored in columns rather than rows. Optimized for fast retrieval of columns of data, often used in data warehousing and sparse datasets. (e.g., Apache Cassandra, HBase).
4.  **Graph Databases**: Data is represented as nodes (entities) and edges (relationships). Optimized for querying highly interconnected data like social networks. (e.g., Neo4j).

---

## ❓ Deep-Dive Exam Questions & Solutions

**Q1: Explain the primary difference between a B-Tree and a B+ Tree. Why is B+ Tree preferred in DBMS?**
**Solution**: 
In a **B-Tree**, search keys and data pointers (or the data records themselves) can be stored in internal, non-leaf nodes.
In a **B+ Tree**, data pointers are stored *exclusively* in the leaf nodes. The internal nodes only contain search keys to guide the search. Furthermore, the leaf nodes in a B+ Tree are linked together sequentially.
*Why preferred?* 
1. The B+ tree's internal nodes have no data pointers, so they can pack far more search keys. This increases the "fan-out" and decreases the height of the tree, resulting in fewer disk I/O operations to reach a leaf.
2. The linked leaves make range queries (e.g., `Salary BETWEEN 50000 AND 80000`) extremely efficient, as the system just finds the first value and then traverses the linked list, rather than traversing up and down the tree as in a B-Tree.

**Q2: A database table has 10 million rows. You frequently execute the query: `SELECT * FROM Employees WHERE Department = 'Sales'`. Explain how a Secondary Index on 'Department' speeds this up.**
**Solution**: Without an index, the DBMS must perform a full table scan—reading all 10 million rows from the disk to check the Department field. This is enormously slow. 
By creating a Secondary Index on 'Department', the DBMS creates a separate data structure (like a B+ tree) that is sorted by Department. The query evaluation engine searches this index for 'Sales'. It quickly finds the entry, which contains a list of pointers to the exact disk blocks containing the 'Sales' employee records. It then fetches only those specific blocks, drastically reducing disk I/O.

**Q3: Discuss the concept of Eventual Consistency in the context of NoSQL databases.**
**Solution**: In distributed NoSQL systems designed for high availability and partition tolerance (AP in the CAP theorem), synchronous replication to all nodes before committing a write is too slow and fragile. Instead, they use asynchronous replication. 
When a user updates a record, the update is accepted by one node and a success response is returned immediately. The update is then propagated to other replica nodes in the background. If a read occurs at a replica node *before* the update arrives, the user will see stale data. However, the system guarantees that if no new updates are made, eventually all accesses will return the last updated value. This is "Eventual Consistency".
