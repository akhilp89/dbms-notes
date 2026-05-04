# MODULE 1 — Introduction to Database Management Systems
**Course:** Database Management Systems (CS2009) | **CO1**

---

## Table of Contents
1. [Basic Concepts and Definitions](#1-basic-concepts-and-definitions)
2. [Three-Schema Architecture & Data Independence](#2-three-schema-architecture--data-independence)
3. [Data Models](#3-data-models)
4. [Database Languages](#4-database-languages)
5. [Integrity, Database Users & DBA](#5-integrity-database-users--dba)
6. [Entity-Relationship (E-R) Model](#6-entity-relationship-er-model)
7. [Constraints & Keys](#7-constraints--keys)
8. [Extended E-R Model](#8-extended-er-model)
9. [Relational Model](#9-relational-model)
10. [Mapping E-R to Relational Schema](#10-mapping-er-to-relational-schema)
11. [System Structure of DBMS](#11-system-structure-of-dbms)
12. [Codd's 12 Rules](#12-codds-12-rules)
13. [Practice Questions & Solutions](#13-practice-questions--solutions)

---

## 1. Basic Concepts and Definitions

### What is Data?
**Data** is raw, unprocessed facts. Example: `"Raj"`, `21`, `"CSE"` are individual data items.

### What is Information?
**Information** is processed, meaningful data. Example: "Raj is a 21-year-old CSE student."

### What is a Database?
A **database** is an organized, structured collection of interrelated data that models some aspect of the real world.

> **Example:** A university database contains data about students, courses, faculty, and enrollments — all interrelated.

### What is a DBMS?
A **Database Management System (DBMS)** is software that enables users to define, create, maintain, and control access to a database.

**Examples of DBMS:** MySQL, PostgreSQL, Oracle, MongoDB, MS SQL Server.

### Disadvantages of Traditional File Systems
Before DBMS, data was stored in file systems. Problems included:

| Problem | Explanation |
|---|---|
| **Data Redundancy** | Same data stored in multiple files → wastage of storage |
| **Data Inconsistency** | Copies of data may differ → unreliable information |
| **Difficulty in Accessing Data** | Need to write a new program for every new query |
| **Data Isolation** | Data scattered in files with different formats |
| **Integrity Problems** | Enforcing constraints (e.g., age > 0) is hard |
| **Atomicity Problems** | Partial updates can leave data in inconsistent state |
| **Concurrent Access Anomalies** | Multiple users accessing same file simultaneously can corrupt data |
| **Security Problems** | Difficult to enforce fine-grained access control |

> **Example of Redundancy:** Student name and address stored in both the "Admissions" file and "Hostel" file. If address changes, both must be updated — failing to do so causes inconsistency.

---

## 2. Three-Schema Architecture & Data Independence

### Three-Schema Architecture (ANSI/SPARC)

The three-schema architecture separates the user view from the physical database, enabling independence between them.

```
+---------------------------+
|   External Level (Views)  |  ← What individual users see
+---------------------------+
         ↕  External/Conceptual Mapping
+---------------------------+
|   Conceptual Level        |  ← Logical structure of entire DB
+---------------------------+
         ↕  Conceptual/Internal Mapping
+---------------------------+
|   Internal Level          |  ← Physical storage of data
+---------------------------+
```

#### External Level (View Level)
- Describes how data appears to **individual users or user groups**
- Multiple external views can exist (e.g., student view vs. faculty view)
- Hides irrelevant data

#### Conceptual Level (Logical Level)
- Describes **what data** is stored and the **relationships** among data
- Hides physical storage details
- Designed by the DBA
- Example: defines tables like `Student(ID, Name, Age, Dept)`

#### Internal Level (Physical Level)
- Describes **how data is physically stored**
- Deals with storage allocation, indexing, data compression, encryption
- Closest to physical storage

### Data Independence

**Data independence** = ability to change the schema at one level without changing the schema at the next higher level.

#### Physical Data Independence
- Change internal schema (e.g., switch from sequential files to indexed files) **without** changing conceptual schema
- Most DBMS provide this

#### Logical Data Independence
- Change conceptual schema (e.g., add a new attribute to a table) **without** changing external schemas/application programs
- Harder to achieve; supported through views

> **Example:** Adding a `phone_number` column to the `Student` table (conceptual level change) should not break the existing student report application (external level).

---

## 3. Data Models

A **data model** is a collection of conceptual tools for describing data, relationships, semantics, and constraints.

### Types of Data Models

#### A. Conceptual / High-Level Data Models
- Close to how users perceive data
- **Entity-Relationship (E-R) Model** — most widely used
- Represent entities, attributes, and relationships

#### B. Representational / Implementation Data Models
- Hide physical storage details but can be implemented directly
- **Relational Model** — uses tables (relations)
- **Network Model** — uses graph structure (records and sets)
- **Hierarchical Model** — uses tree structure (parent-child)

#### C. Physical / Low-Level Data Models
- Describe **how** data is stored on disk
- Examples: unordered files, sequential files, hashed files, B+ trees

#### D. Object-Oriented Model
- Combines data and methods (object encapsulation)
- Supports inheritance and complex data types

### Summary Table

| Model | Structure | Example |
|---|---|---|
| E-R Model | Entities + Relationships | University DB design |
| Relational Model | Tables (Relations) | MySQL, PostgreSQL |
| Hierarchical Model | Tree | IBM IMS |
| Network Model | Graph | CODASYL systems |
| Object-Oriented | Objects + Methods | db4o |

---

## 4. Database Languages

### Data Definition Language (DDL)
Used to **define and modify** the database schema.

```sql
CREATE TABLE Student (
    ID      INT PRIMARY KEY,
    Name    VARCHAR(50) NOT NULL,
    Age     INT,
    Dept    VARCHAR(20)
);

ALTER TABLE Student ADD COLUMN Phone VARCHAR(15);

DROP TABLE Student;
```

The DDL compiler generates a set of tables stored in the **data dictionary**.

### Data Manipulation Language (DML)
Used to **retrieve, insert, update, and delete** data.

#### Procedural DML
- User specifies **what** data and **how** to get it
- Example: Relational Algebra

#### Non-Procedural DML (Declarative)
- User specifies **what** data, not how
- Example: SQL (SELECT), Relational Calculus

```sql
-- Retrieve all CSE students
SELECT Name, Age FROM Student WHERE Dept = 'CSE';

-- Insert a new student
INSERT INTO Student VALUES (101, 'Raj', 21, 'CSE');

-- Update a record
UPDATE Student SET Age = 22 WHERE ID = 101;

-- Delete a record
DELETE FROM Student WHERE ID = 101;
```

### Data Control Language (DCL)
Used to **control access** to data.

```sql
GRANT SELECT ON Student TO user1;
REVOKE SELECT ON Student FROM user1;
```

### Transaction Control Language (TCL)
Used to manage **transactions**.

```sql
COMMIT;    -- Save changes permanently
ROLLBACK;  -- Undo changes
SAVEPOINT sp1;  -- Create a rollback point
```

---

## 5. Integrity, Database Users & DBA

### Integrity Constraints
Rules that ensure data correctness and consistency.

| Constraint | Description | Example |
|---|---|---|
| Domain Constraint | Attribute values must be from a valid domain | Age must be integer > 0 |
| Key Constraint | Primary key must be unique and not null | Student ID is unique |
| Referential Integrity | Foreign key must reference existing primary key | Course enrollment must reference a valid student |
| Entity Integrity | No part of primary key can be null | Student.ID ≠ NULL |

### Types of Database Users

| User Type | Description | Example |
|---|---|---|
| **Naive Users** | Use pre-written application programs | Bank teller using banking software |
| **Application Programmers** | Write programs using DML | Developers writing Java + JDBC code |
| **Sophisticated Users** | Write queries directly using SQL | Data analysts |
| **Database Administrators (DBA)** | Manage the entire database system | IT department DBA |

### Role of DBA
- Define the schema and internal storage structure
- Grant access to users
- Monitor performance and tune queries
- Take backups and manage recovery
- Define integrity constraints

---

## 6. Entity-Relationship (E-R) Model

The **E-R model** is a high-level conceptual data model used to design databases visually.

### Basic Components

#### Entity
An **entity** is a real-world object or thing that is distinguishable from other objects.

> **Example:** `Student`, `Course`, `Professor`, `Department`

#### Attribute
A **property** or characteristic of an entity.

> **Example:** `Student` has attributes: `ID`, `Name`, `Age`, `Address`

#### Types of Attributes

| Type | Description | Example |
|---|---|---|
| **Simple** | Cannot be divided further | `Age`, `ID` |
| **Composite** | Can be divided into sub-parts | `Name` → `FirstName + LastName` |
| **Single-valued** | One value per entity | `Student ID` |
| **Multi-valued** | Multiple values per entity | `Phone_numbers` (shown with double ellipse) |
| **Derived** | Computed from other attributes | `Age` derived from `Date_of_Birth` |
| **Null** | No applicable value | `Apartment_number` for someone in a house |

#### Relationship
An **association** between two or more entities.

> **Example:** A `Student` **enrolls in** a `Course`. "Enrolls in" is the relationship.

### E-R Diagram Notation

```
[Entity]         — rectangle
(Attribute)      — ellipse
<Relationship>   — diamond
((Multi-valued)) — double ellipse
--derived--      — dashed ellipse
=====            — double rectangle (weak entity)
<<==>>=          — double diamond (identifying relationship)
```

### Example E-R Diagram

```
         +--------+             +-----------+
         | Student|---enrolls---| Course    |
         +--------+             +-----------+
              |                      |
         ID, Name, Age          CourseID, Title
```

### Participation Constraints (Cardinality Ratios)

#### One-to-One (1:1)
Each entity in A is associated with **at most one** entity in B, and vice versa.

> **Example:** Each employee **manages** at most one department; each department has at most one manager.

#### One-to-Many (1:N)
One entity in A is associated with **many** entities in B.

> **Example:** One professor **teaches** many courses; each course is taught by one professor.

#### Many-to-Many (M:N)
Entities in A can be associated with **many** entities in B, and vice versa.

> **Example:** A student **enrolls in** many courses; a course has many students.

### Participation Constraints

- **Total Participation (mandatory):** Every entity must participate in at least one relationship. Shown by **double line**.
- **Partial Participation (optional):** Some entities may not participate. Shown by **single line**.

> **Example:** Every loan **must** have a borrower (total participation of Loan in "borrower" relationship). A customer **may or may not** have a loan (partial participation of Customer).

---

## 7. Constraints & Keys

### Types of Keys

| Key Type | Description | Example |
|---|---|---|
| **Super Key** | Any set of attributes that uniquely identifies a tuple | `{ID}`, `{ID, Name}` |
| **Candidate Key** | Minimal super key (no redundant attributes) | `{ID}` |
| **Primary Key** | Chosen candidate key; cannot be NULL | `Student.ID` |
| **Alternate Key** | Candidate keys not chosen as primary key | `Student.Email` |
| **Foreign Key** | Attribute referencing primary key of another table | `Enrollment.StudentID` references `Student.ID` |
| **Composite Key** | Primary key made of multiple attributes | `{StudentID, CourseID}` in Enrollment |

> **Example:**
> - Student: `{ID}` is candidate key (and chosen as PK)
> - Student: `{Email}` is also a candidate key (alternate key)
> - `{ID, Name}` is a super key but **not** a candidate key (redundant)

### Weak Entity and Strong Entity

**Strong Entity:** Has its own primary key (can be identified independently).

**Weak Entity:** Cannot be uniquely identified by its own attributes alone; depends on a **strong entity** (owner entity).
- Has a **partial key** (discriminator) — shown with dashed underline
- Connected to owner via **identifying relationship** (double diamond)
- Shown with **double rectangle**

> **Example:** A `Loan_Payment` entity is weak — it needs the `Loan_ID` (from `Loan` entity) plus `Payment_Number` to be uniquely identified.

```
╔══════════════╗          ╔══════════╗
║ Loan_Payment ║══pays════║  Loan    ║
╚══════════════╝          ╚══════════╝
(Payment_Number, Amount)   (Loan_ID, Amount)
```

---

## 8. Extended E-R Model

### Generalization
- **Bottom-up** approach
- Multiple lower-level entities are generalized into a higher-level entity
- Common attributes are moved to the superclass

> **Example:** `Car` and `Truck` generalized into `Vehicle`

```
    Vehicle
   /       \
 Car       Truck
```

### Specialization
- **Top-down** approach
- A higher-level entity is specialized into lower-level entities based on distinguishing features

> **Example:** `Person` specialized into `Student` and `Employee`

```
        Person
       /      \
  Student    Employee
```

### Constraints on Specialization/Generalization

| Constraint | Description |
|---|---|
| **Disjoint (d)** | An entity can belong to **only one** subclass |
| **Overlapping (o)** | An entity can belong to **multiple** subclasses |
| **Total** | Every superclass entity **must** belong to a subclass |
| **Partial** | A superclass entity **may not** belong to any subclass |

> **Example:** A person can be both a `Student` and an `Employee` → **Overlapping**. A vehicle is either a `Car` or a `Truck`, not both → **Disjoint**.

### Aggregation
- Treats a **relationship as an entity**
- Used when a relationship itself needs to participate in another relationship

> **Example:** A `Project` is done by `Employee` in `Department`. The relationship "works on" (between Employee and Project) is itself monitored by a manager. We aggregate "works on" to create a higher-level entity.

```
[ Employee ]——< works_on >——[ Project ]
                   |
             < managed_by >
                   |
              [ Manager ]
```

---

## 9. Relational Model

### Basic Concepts

| Term | Meaning |
|---|---|
| **Relation** | A table with rows and columns |
| **Tuple** | A row in the table |
| **Attribute** | A column in the table |
| **Domain** | Set of valid values for an attribute |
| **Degree** | Number of attributes (columns) |
| **Cardinality** | Number of tuples (rows) |

> **Example Relation:**

| StudentID | Name | Age | Dept |
|---|---|---|---|
| 101 | Raj | 21 | CSE |
| 102 | Priya | 20 | ECE |
| 103 | Sam | 22 | CSE |

Degree = 4, Cardinality = 3

### Properties of a Relation
1. Each tuple is **unique** (no duplicate rows)
2. Attribute values are **atomic** (indivisible)
3. Attribute names are **distinct** within a relation
4. **Order of tuples** does not matter
5. **Order of attributes** does not matter
6. Each attribute has a **domain**; values must be from that domain

### Relational Integrity Constraints

- **Domain Constraint:** Each value must be from the attribute's domain
- **Key Constraint:** Primary key values must be unique and NOT NULL
- **Entity Integrity:** No primary key attribute can be NULL
- **Referential Integrity:** Foreign key values must match a primary key in the referenced table (or be NULL)

---

## 10. Mapping E-R to Relational Schema

### Rules for Mapping

#### Rule 1: Strong Entity → Relation
Create a table with all simple attributes. Choose primary key.

> **Example:**  
> `Student(ID, Name, Age, Dept)` → Table `Student` with PK = `ID`

#### Rule 2: Composite Attribute
Include only the simple component attributes (not the composite attribute itself).

> **Example:** If `Name` is composite (First, Last), create columns `First_Name`, `Last_Name`.

#### Rule 3: Multi-Valued Attribute → Separate Relation
Create a new table with the multi-valued attribute + PK of the original entity.

> **Example:** `Student_Phone(StudentID, Phone)` with PK = `(StudentID, Phone)`

#### Rule 4: Weak Entity → Relation
Create a table with all its attributes + primary key of the owner entity (as FK). PK = partial key + owner PK.

> **Example:** `Loan_Payment(Loan_ID, Payment_No, Amount)` with PK = `(Loan_ID, Payment_No)`

#### Rule 5: 1:1 Relationship
Include FK in either table (preferably the one with total participation).

> **Example:** `Department(Dept_ID, Name, ManagerID)` where `ManagerID` is FK referencing `Employee`.

#### Rule 6: 1:N Relationship
Include FK in the **"many" side** table.

> **Example:** `Course(CourseID, Title, ProfessorID)` — ProfessorID is FK referencing Professor.

#### Rule 7: M:N Relationship → New Relation
Create a new table with PKs of both entities as composite PK + any relationship attributes.

> **Example:** `Enrollment(StudentID, CourseID, Grade)` with PK = `(StudentID, CourseID)`

---

## 11. System Structure of DBMS

### Components of DBMS

```
+-------------------------------+
|       Application Programs    |
|       Query Interface (SQL)   |
+-------------------------------+
         ↓
+-------------------------------+
|        Query Processor        |
|   - DDL Interpreter           |
|   - DML Compiler              |
|   - Query Evaluation Engine   |
+-------------------------------+
         ↓
+-------------------------------+
|       Storage Manager         |
|   - Authorization Manager     |
|   - Transaction Manager       |
|   - File Manager              |
|   - Buffer Manager            |
+-------------------------------+
         ↓
+-------------------------------+
|       Physical Database       |
|   - Data Files                |
|   - Data Dictionary           |
|   - Indices                   |
+-------------------------------+
```

### Key Components Explained

**Query Processor:**
- **DDL Interpreter:** Interprets DDL instructions and records definitions in data dictionary
- **DML Compiler:** Translates DML queries into evaluation plan
- **Query Evaluation Engine:** Executes low-level instructions

**Storage Manager:**
- **Authorization/Integrity Manager:** Tests integrity constraints and user authorization
- **Transaction Manager:** Ensures DB remains consistent despite failures; handles concurrency
- **File Manager:** Manages allocation of disk space
- **Buffer Manager:** Manages data transfer between disk and main memory (crucial for performance)

**Data Dictionary (System Catalog):** Stores metadata — schema definitions, integrity constraints, access rights, etc.

---

## 12. Codd's 12 Rules

Dr. E.F. Codd defined 12 rules (actually 13: Rule 0 to Rule 12) to determine if a DBMS is truly relational.

| Rule | Name | Description |
|---|---|---|
| **Rule 0** | Foundation Rule | System must be relational, i.e., manage databases through relational capabilities |
| **Rule 1** | Information Rule | All info stored in tables (relations) |
| **Rule 2** | Guaranteed Access Rule | Every data item accessible via: table name + primary key + column name |
| **Rule 3** | Systematic Treatment of Null | NULL handled uniformly for unknown/missing/inapplicable data |
| **Rule 4** | Dynamic Online Catalog | DB description stored in catalog accessible via query language |
| **Rule 5** | Comprehensive Data Sublanguage | At least one language supporting DDL, DML, constraints, transactions |
| **Rule 6** | View Updating Rule | All theoretically updatable views must be updatable by system |
| **Rule 7** | High-level Insert, Update, Delete | Must support set-level operations, not just row-by-row |
| **Rule 8** | Physical Data Independence | Application programs unaffected by physical storage changes |
| **Rule 9** | Logical Data Independence | Application programs unaffected by logical schema changes |
| **Rule 10** | Integrity Independence | Integrity constraints must be stored in catalog, not in programs |
| **Rule 11** | Distribution Independence | Works same whether data is distributed or centralized |
| **Rule 12** | Non-Subversion Rule | If low-level access is supported, it cannot bypass integrity rules |

> **Note:** No commercial DBMS fully satisfies all 12 rules. MySQL, Oracle, PostgreSQL satisfy most of them.

---

## 13. Practice Questions & Solutions

### Short Answer Questions

**Q1. What is the difference between a database and a DBMS?**

**Answer:**  
A **database** is an organized collection of interrelated data representing some aspect of the real world (e.g., student records, bank accounts).  
A **DBMS** is the software system that manages the database — it provides mechanisms to create, retrieve, update, and delete data while ensuring data integrity, security, and concurrency.

> Analogy: Database = a library's book collection. DBMS = the library management software + librarian system.

---

**Q2. Explain the three-schema architecture with an example.**

**Answer:**  
Consider a university database:
- **Internal Level:** Data physically stored in B+ tree indexed files on disk
- **Conceptual Level:** Tables `Student(ID, Name, Dept)`, `Course(CID, Title, Credits)`, `Enrollment(SID, CID, Grade)` with their constraints
- **External Level:** 
  - Student view: sees only their own name, course, and grade
  - Admin view: sees all student records and department statistics
  - Faculty view: sees only their own courses and enrolled students

---

**Q3. Differentiate between physical and logical data independence.**

**Answer:**

| Aspect | Physical Data Independence | Logical Data Independence |
|---|---|---|
| **Definition** | Change in internal/physical schema does not affect conceptual schema | Change in conceptual schema does not affect external schemas |
| **Example** | Switching from hash files to B+ tree index | Adding a new attribute to a table |
| **Ease** | Easier to achieve | Harder to achieve |
| **Support** | Most DBMS provide this | Supported through views |

---

**Q4. Draw an E-R diagram for a Library Management System.**

**Answer:**

Entities and attributes:
- `Book(ISBN, Title, Year, Price)` — PK: ISBN
- `Author(AuthorID, Name, Country)` — PK: AuthorID  
- `Member(MemberID, Name, Phone, Address)` — PK: MemberID
- `Branch(BranchID, Location)` — PK: BranchID

Relationships:
- `Book` **written_by** `Author` (M:N) → `Book_Author(ISBN, AuthorID)`
- `Member` **borrows** `Book` (M:N) with attributes: `Borrow_Date, Return_Date` → `Borrow(MemberID, ISBN, Borrow_Date, Return_Date)`
- `Book` **stored_in** `Branch` (M:N with quantity) → `Inventory(ISBN, BranchID, Quantity)`

---

**Q5. Map the following E-R design to a relational schema:**

E-R: `Student (ID, Name)` — **enrolls** — `Course (CID, Title)` with attribute `Grade` on the relationship.

**Answer:**
- `Student(ID, Name)` — PK: ID
- `Course(CID, Title)` — PK: CID
- `Enrollment(StudentID, CourseID, Grade)` — PK: (StudentID, CourseID); FK: StudentID → Student.ID, CourseID → Course.CID

---

**Q6. What are the four properties of a transaction (ACID)? Give an example.**

*(Detailed in Module 4 — brief intro here)*

**Answer:**
- **Atomicity:** All operations of a transaction complete or none do
- **Consistency:** DB moves from one valid state to another
- **Isolation:** Concurrent transactions don't interfere
- **Durability:** Committed changes persist even after system failure

> Example: Bank transfer of ₹5000 from A to B: Debit A and Credit B must both happen or neither.

---

### Multiple Choice Questions

**Q1.** Which of the following is NOT a component of the three-schema architecture?
- a) External schema
- b) Conceptual schema  
- c) Physical schema
- d) Internal schema

**Answer: c) Physical schema** (The correct term is "Internal schema", not "Physical schema")

---

**Q2.** A weak entity set is one that:
- a) Has no attributes
- b) Has no primary key of its own
- c) Cannot participate in any relationship
- d) Has more than one candidate key

**Answer: b) Has no primary key of its own**

---

**Q3.** In a 1:N relationship between Department and Employee, the foreign key should be placed in:
- a) Department table
- b) Employee table
- c) A new separate table
- d) Both tables

**Answer: b) Employee table** (FK goes in the "many" side)

---

**Q4.** Codd's Rule 2 states:
- a) All data must be stored in tables
- b) Every data item must be accessible by table name + primary key + attribute name
- c) Nulls must be handled systematically
- d) The system must support at least one language

**Answer: b) Every data item must be accessible by table name + primary key + attribute name**

---

### Long Answer Questions

**Q1.** Explain the disadvantages of file-based systems and how DBMS overcomes each disadvantage.

*(Refer to Section 1 — expand each point with an example from banking or university context)*

**Q2.** Design an E-R diagram for a Hospital Management System. Identify entities, attributes, and relationships. Map it to a relational schema.

*(Practice: Entities: Patient, Doctor, Ward, Treatment, Medicine)*

**Q3.** Explain all types of attributes in the E-R model with examples and diagrams.

*(Refer to Section 6 — draw all 6 types)*

---

*End of Module 1 Notes*

> **Next Module:** Module 2 — Query Languages: Relational Algebra, Relational Calculus & Query Optimization
