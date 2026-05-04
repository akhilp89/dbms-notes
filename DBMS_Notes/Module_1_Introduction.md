# 🟢 MODULE 1: Introduction & Data Models

## 📝 1. Introduction to Database Systems

### 1.1 What is a DBMS?
A Database Management System (DBMS) is a collection of interrelated data and a set of programs to access those data. The primary goal of a DBMS is to provide a way to store and retrieve database information that is both **convenient** and **efficient**.

### 1.2 Drawbacks of Traditional File-Processing Systems
Before DBMS, data was stored in OS files. This led to severe issues:
*   **Data Redundancy & Inconsistency**: The same information might be duplicated in several files (e.g., student address in both Library and Accounts files). If updated in one but not the other, data becomes inconsistent.
*   **Difficulty in Accessing Data**: To generate a new report, a programmer had to write a brand new application program. There was no ad-hoc querying.
*   **Data Isolation**: Because data is scattered in various files, and files may be in different formats, writing new application programs to retrieve the appropriate data is difficult.
*   **Integrity Problems**: Data values must satisfy certain consistency constraints (e.g., account balance > 0). It's hard to enforce these across multiple disjoint files.
*   **Atomicity Problems**: If a system crashes during a fund transfer, the system might deduct money from A but fail to add it to B. File systems cannot easily revert partial updates.
*   **Concurrent Access Anomalies**: Multiple users reading/writing simultaneously to the same file can corrupt data.
*   **Security Problems**: Enforcing user-specific access control is extremely hard at the file level.

## 📝 2. Database System Architecture

### 2.1 The Three-Schema Architecture (ANSI-SPARC Architecture)
The major objective of the three-schema architecture is to separate the user applications from the physical database.
1.  **Internal Level (Physical Level)**: The lowest level of abstraction. It describes *how* the data is actually stored on the storage media (disk blocks, B-trees, hashing algorithms). It defines physical data structures and access paths.
2.  **Conceptual Level (Logical Level)**: The next higher level. It describes *what* data is stored in the entire database and the relationships among the data. It hides the physical storage details and focuses on describing entities, data types, relationships, user operations, and constraints. Database administrators usually work at this level.
3.  **External Level (View Level)**: The highest level. It describes only the part of the database that a particular user group is interested in and hides the rest of the database from that user group. For example, a payroll clerk sees salaries but not medical records.

### 2.2 Data Independence
The capacity to change the schema at one level of a database system without having to change the schema at the next higher level.
*   **Logical Data Independence**: The capacity to change the Conceptual schema without having to change external schemas or application programs. (e.g., Adding a new column to a table shouldn't break existing programs that don't use that column). Harder to achieve because applications depend heavily on the logical structure.
*   **Physical Data Independence**: The capacity to change the Internal schema without having to change the conceptual schema. (e.g., Changing a file organization from sequential to hashing to improve performance). Easier to achieve because the logical structure remains identical.

## 📝 3. Data Models

A data model is a collection of conceptual tools for describing data, data relationships, data semantics, and consistency constraints.
*   **Relational Model**: Uses a collection of tables to represent both data and the relationships among those data. (Most widely used).
*   **Entity-Relationship (E-R) Model**: Uses a collection of basic objects, called entities, and relationships among these objects. Widely used for database design.
*   **Object-Based Data Model**: Extends the E-R model with notions of encapsulation, methods, and object identity.
*   **Semi-structured Data Model**: Permits the specification of data where individual data items of the same type may have different sets of attributes (e.g., XML, JSON).

## 📝 4. Entity-Relationship (E-R) Model

The E-R model perceives the real world as consisting of basic objects, called entities, and relationships among these objects.

### 4.1 Basic Concepts
*   **Entity**: A "thing" or "object" in the real world that is distinguishable from all other objects (e.g., Student John, Course CS2009).
*   **Entity Set**: A set of entities of the same type that share the same properties (e.g., the set of all Students).
*   **Attributes**: Descriptive properties possessed by each member of an entity set.
    *   *Simple*: Indivisible (e.g., SSN).
    *   *Composite*: Can be divided into subparts (e.g., Name = First + Middle + Last).
    *   *Single-valued*: Holds a single value (e.g., Age).
    *   *Multi-valued*: Can hold multiple values (e.g., Phone_Numbers). Denoted by a double ellipse.
    *   *Derived*: The value can be derived from other attributes (e.g., Age derived from Date_of_Birth). Denoted by a dashed ellipse.
*   **Relationship**: An association among several entities (e.g., Student John *enrolls in* Course CS2009).
*   **Relationship Set**: A mathematical relation among $n \geq 2$ entities.
*   **Degree of a Relationship**: Number of participating entity sets. Degree 2 is *Binary* (most common), Degree 3 is *Ternary*.

### 4.2 Mapping Cardinalities
Express the number of entities to which another entity can be associated via a relationship set.
*   **One-to-One (1:1)**: An entity in A is associated with at most one entity in B, and vice versa. (e.g., Dean manages College).
*   **One-to-Many (1:N)**: An entity in A can be associated with any number of entities in B. An entity in B is associated with at most one entity in A. (e.g., Department has many Professors).
*   **Many-to-Many (M:N)**: An entity in A can be associated with any number of entities in B, and vice versa. (e.g., Student enrolls in many Courses).

### 4.3 Weak Entity Sets
An entity set that does not have sufficient attributes to form a primary key is a weak entity set. It must be associated with an identifying entity set (a strong entity set) via an identifying relationship.
*   *Notation*: Weak entity set is drawn as a double rectangle. Identifying relationship is drawn as a double diamond. The discriminator (partial key) of a weak entity is underlined with a dashed line.

### 4.4 Extended E-R Features
*   **Specialization**: The process of designating subgroupings within an entity set. It is a top-down design process. (e.g., Employee -> Secretary, Engineer, Technician).
*   **Generalization**: The reverse of specialization. A bottom-up design process where multiple entity sets are synthesized into a higher-level entity set based on common features.
*   **Aggregation**: An abstraction through which relationships are treated as higher-level entities. (e.g., Treating the relationship "Employee works on Project" as an entity so that "Manager" can manage that specific relationship).

## 📝 5. Relational Model & Codd's Rules

### 5.1 Basic Structure
*   **Relation**: A mathematical term for a table.
*   **Tuple**: A mathematical term for a row in a table.
*   **Attribute**: A column header.
*   **Domain**: For each attribute, there is a set of permitted values called the domain of that attribute. Domains must be *atomic* (indivisible).

### 5.2 Database Keys
*   **Super Key**: A set of one or more attributes that, taken collectively, allow us to identify uniquely a tuple in the relation.
*   **Candidate Key**: A super key for which no proper subset is a super key (it is "minimal").
*   **Primary Key**: A candidate key chosen by the database designer as the principal means of identifying tuples within a relation.
*   **Foreign Key**: An attribute in a relation $r_1$ that corresponds to the primary key of another relation $r_2$. It creates a relationship between the two tables.

### 5.3 Integrity Constraints
*   **Domain Constraint**: Every value in a column must be from the defined domain of that attribute.
*   **Key Constraint**: No two tuples can have the same value for key attributes.
*   **Entity Integrity**: The Primary Key cannot contain NULL values.
*   **Referential Integrity**: If a foreign key exists in a relation, either the foreign key value must match a candidate key value of some tuple in its home relation, or the foreign key value must be wholly null.

### 5.4 Codd's 12 Rules (Summary)
Edgar F. Codd formulated 12 rules to define what is required for a DBMS to be considered relational:
1.  **Information Rule**: All data is represented as tables.
2.  **Guaranteed Access Rule**: Every datum is accessible via Table Name + Primary Key + Column Name.
3.  **Systematic Treatment of Null Values**: NULLs are distinct from zero or empty strings and are supported.
4.  **Dynamic Online Catalog**: The database schema is stored in the database itself and can be queried.
5.  **Comprehensive Data Sublanguage Rule**: Must support at least one language with linear syntax that supports DDL, DML, and Transaction Management (e.g., SQL).
6.  **View Updating Rule**: All views that are theoretically updatable must be updatable by the system.
7.  **High-level Insert, Update, and Delete**: Support for set-level insertion, updating, and deletion.
8.  **Physical Data Independence**: Application programs remain logically unimpaired when physical storage changes.
9.  **Logical Data Independence**: Application programs remain logically unimpaired when information-preserving changes are made to base tables.
10. **Integrity Independence**: Integrity constraints must be stored in the database catalog, not in application code.
11. **Distribution Independence**: The application program shouldn't care whether data is distributed across multiple networks.
12. **Nonsubversion Rule**: If a low-level record-at-a-time language is supported, it cannot be used to bypass integrity constraints.

---

## ❓ Deep-Dive Exam Questions & Solutions

**Q1: Explain the concept of Physical and Logical Data Independence. Which is harder to achieve and why?**
**Solution**:
*   *Physical Data Independence* allows changes to the physical storage devices or file organizations (e.g., adding an index, changing a hashing algorithm) without affecting the conceptual schema or application programs.
*   *Logical Data Independence* allows changes to the conceptual schema (e.g., adding a new attribute or splitting a table) without affecting existing external views or application programs.
*   *Which is harder?* Logical data independence is significantly harder to achieve because application programs are heavily dependent on the logical structure of the data they access. If you drop a column that an application relies on, the application will break. Physical changes are mostly hidden by the DBMS itself.

**Q2: Draw an E-R diagram for a hospital management system. Identify strong and weak entities.**
**Solution Approach**: 
1.  *Entities*: `Doctor`, `Patient`, `Ward`, `Dependent` (of Doctor).
2.  *Strong Entities*: `Doctor` (PK: DocID), `Patient` (PK: PatID), `Ward` (PK: WardNum).
3.  *Weak Entity*: `Dependent` (Partial Key: Name). It depends on `Doctor`. The identifying relationship is `Has_Dependent`.
4.  *Relationships*: `Doctor` *Treats* `Patient` (M:N). `Patient` *Admitted_to* `Ward` (N:1).
*(In an exam, you would draw this using rectangles, diamonds, and double-rectangles for the weak entity).*

**Q3: Given the relations: Employee(EmpID, Name, DeptID) and Department(DeptID, DeptName). Explain Referential Integrity using these relations.**
**Solution**: Referential integrity ensures that relationships between tables remain consistent. In this case, `DeptID` in the `Employee` table is a Foreign Key referencing the Primary Key `DeptID` in the `Department` table. The referential integrity constraint states that for every `Employee` tuple, the value of its `DeptID` must either:
1. Exactly match a `DeptID` that currently exists in the `Department` table, OR
2. Be NULL (meaning the employee is not currently assigned to any department).
The DBMS will reject any `INSERT` or `UPDATE` on `Employee` that violates this, and any `DELETE` on `Department` that would leave "orphaned" employees.
