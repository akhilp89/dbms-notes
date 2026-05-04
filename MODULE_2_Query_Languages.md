# MODULE 2 — Query Languages & Query Processing
**Course:** Database Management Systems (CS2009) | **CO2**

---

## Table of Contents
1. [Types of Query Languages](#1-types-of-query-languages)
2. [Relational Algebra — Basic Operations](#2-relational-algebra--basic-operations)
3. [Join Operations](#3-join-operations)
4. [Additional Operations](#4-additional-operations)
5. [Relational Calculus](#5-relational-calculus)
6. [Query Processing & Optimization](#6-query-processing--optimization)
7. [Heuristic-Based Query Optimization](#7-heuristic-based-query-optimization)
8. [Practice Questions & Solutions](#8-practice-questions--solutions)

---

## 1. Types of Query Languages

A **query language** allows users to retrieve and manipulate data.

| Type | Description | Examples |
|---|---|---|
| **Procedural** | Specify *what* data AND *how* to get it | Relational Algebra |
| **Non-Procedural (Declarative)** | Specify *what* data only; system decides how | SQL, Relational Calculus |
| **Fourth Generation (4GL)** | Very high-level, form-based tools | MS Access query designer |

---

## 2. Relational Algebra — Basic Operations

Relational Algebra is a **procedural query language** that operates on relations (tables) and produces a new relation as output. It forms the theoretical foundation of SQL.

We will use the following sample relations for all examples:

**Student (S)**
| SID | SName | Age | Dept |
|---|---|---|---|
| 101 | Raj | 21 | CSE |
| 102 | Priya | 20 | ECE |
| 103 | Sam | 22 | CSE |
| 104 | Anita | 21 | MECH |

**Course (C)**
| CID | CName | Credits | DeptName |
|---|---|---|---|
| CS101 | DBMS | 4 | CSE |
| CS102 | OS | 3 | CSE |
| EC101 | Signals | 3 | ECE |

**Enrollment (E)**
| SID | CID | Grade |
|---|---|---|
| 101 | CS101 | A |
| 101 | CS102 | B |
| 102 | EC101 | A |
| 103 | CS101 | C |

---

### 2.1 Selection (σ)

**Purpose:** Select **rows** (tuples) that satisfy a given condition.

**Notation:** σ_condition(Relation)

> **Example 1:** Get all CSE students.
> ```
> σ_Dept='CSE'(Student)
> ```
> **Result:**
> | SID | SName | Age | Dept |
> |---|---|---|---|
> | 101 | Raj | 21 | CSE |
> | 103 | Sam | 22 | CSE |

> **Example 2:** Get all students aged more than 20 from CSE.
> ```
> σ_(Age > 20 AND Dept='CSE')(Student)
> ```
> **Result:**
> | SID | SName | Age | Dept |
> |---|---|---|---|
> | 101 | Raj | 21 | CSE |
> | 103 | Sam | 22 | CSE |

**Properties:**
- σ is **unary** (operates on one relation)
- Condition can use: `=`, `≠`, `<`, `>`, `≤`, `≥`, `AND`, `OR`, `NOT`
- σ_(c1)(σ_(c2)(R)) = σ_(c1 AND c2)(R) ← Cascade

---

### 2.2 Projection (π)

**Purpose:** Select **columns** (attributes) from a relation.

**Notation:** π_attribute_list(Relation)

> **Example 1:** Get only names and departments of students.
> ```
> π_SName, Dept(Student)
> ```
> **Result:**
> | SName | Dept |
> |---|---|
> | Raj | CSE |
> | Priya | ECE |
> | Sam | CSE |
> | Anita | MECH |

**Note:** Projection **removes duplicates** in the result (set semantics).

> **Example 2:** Get distinct departments.
> ```
> π_Dept(Student)
> ```
> **Result:** CSE, ECE, MECH (duplicates removed)

**Combining Selection and Projection:**

> **Example:** Get names of CSE students.
> ```
> π_SName(σ_Dept='CSE'(Student))
> ```
> **Result:** Raj, Sam

---

### 2.3 Union (∪)

**Purpose:** Combine tuples from two **compatible** relations (returns all tuples from both, no duplicates).

**Compatibility Requirements:** Same number of attributes + compatible domains.

**Notation:** R ∪ S

> **Example:** Get SIDs of students enrolled in CS101 OR CS102.
> ```
> π_SID(σ_CID='CS101'(Enrollment)) ∪ π_SID(σ_CID='CS102'(Enrollment))
> ```
> **Result:** {101, 103} ∪ {101} = {101, 103}

---

### 2.4 Set Difference (−)

**Purpose:** Get tuples in R but NOT in S.

**Notation:** R − S

> **Example:** Get SIDs of students enrolled in CS101 but NOT in CS102.
> ```
> π_SID(σ_CID='CS101'(Enrollment)) − π_SID(σ_CID='CS102'(Enrollment))
> ```
> **Result:** {101, 103} − {101} = {103}

---

### 2.5 Cartesian Product (×)

**Purpose:** Combine every tuple of R with every tuple of S (like a cross join).

**Notation:** R × S

If R has m tuples and S has n tuples → R × S has **m × n** tuples.

> **Example:** Student × Enrollment
> - 4 students × 4 enrollment rows = **16 tuples**
> - This includes meaningless combinations (Raj with Priya's enrollment)
> - Usually followed by a selection to filter relevant combinations

> **Meaningful use:** Get names of students and their enrolled course IDs:
> ```
> π_SName, CID(σ_S.SID=E.SID(Student × Enrollment))
> ```
> This is essentially a **join**.

---

### 2.6 Rename (ρ)

**Purpose:** Rename a relation and/or its attributes.

**Notation:** ρ_NewName(attributes)(Relation)

> **Example:** Rename Student to S with attribute SID renamed to ID:
> ```
> ρ_S(ID, SName, Age, Dept)(Student)
> ```

**Why needed?**
- Self-joins require renaming to distinguish the two copies
- When result of an expression needs a name

> **Example (Self-Join):** Find pairs of students from the same department.
> ```
> ρ_S1(Student) ⋈_{S1.Dept = S2.Dept AND S1.SID < S2.SID} ρ_S2(Student)
> ```

---

## 3. Join Operations

### 3.1 Natural Join (⋈)

**Purpose:** Combine tuples that match on **all common attributes**. Removes duplicate columns.

**Notation:** R ⋈ S

> **Example:** Student ⋈ Enrollment (common attribute: SID)
> ```
> Student ⋈ Enrollment
> ```
> **Result:**
> | SID | SName | Age | Dept | CID | Grade |
> |---|---|---|---|---|---|
> | 101 | Raj | 21 | CSE | CS101 | A |
> | 101 | Raj | 21 | CSE | CS102 | B |
> | 102 | Priya | 20 | ECE | EC101 | A |
> | 103 | Sam | 22 | CSE | CS101 | C |

Note: Anita (SID 104) is excluded (no enrollment record → natural join removes non-matching tuples).

---

### 3.2 Theta Join (⋈_θ)

**Purpose:** Join on any condition (not just equality).

**Notation:** R ⋈_condition S

> **Example:** Get student-course pairs where the student's department is CSE and course has 4 credits.
> ```
> Student ⋈_(Student.Dept = Course.DeptName AND Course.Credits = 4) Course
> ```

---

### 3.3 Equi-Join

A theta join where the condition uses only **equality** (=). Common attributes appear twice in the result.

> **Example:** Student ⋈_(S.SID = E.SID) Enrollment → Both S.SID and E.SID appear in result.

---

### 3.4 Outer Joins

Outer joins **preserve** tuples that have no match in the other relation (filled with NULLs).

#### Left Outer Join (⟕)
Keeps all tuples from the **left** relation; unmatched right tuples become NULL.

> **Example:** Student ⟕ Enrollment
> | SID | SName | Dept | CID | Grade |
> |---|---|---|---|---|
> | 101 | Raj | CSE | CS101 | A |
> | 101 | Raj | CSE | CS102 | B |
> | 102 | Priya | ECE | EC101 | A |
> | 103 | Sam | CSE | CS101 | C |
> | **104** | **Anita** | **MECH** | **NULL** | **NULL** |

Anita is preserved even though she has no enrollment.

#### Right Outer Join (⟖)
Keeps all tuples from the **right** relation; unmatched left tuples become NULL.

#### Full Outer Join (⟗)
Keeps all tuples from **both** relations; unmatched tuples filled with NULL on missing side.

---

### 3.5 Division (÷)

**Purpose:** Find tuples in R that are related to **ALL** tuples in S.

**Notation:** R ÷ S

**Use case:** "Find students who have enrolled in **all** courses."

> **Example:**
> R = Enrollment projected on (SID, CID) = {(101,CS101), (101,CS102), (102,EC101), (103,CS101)}
> S = π_CID(Course) = {CS101, CS102, EC101}
> 
> R ÷ S = SIDs where the student appears with ALL CIDs in S.
> - SID 101: has CS101, CS102 — missing EC101 → **No**
> - SID 102: has only EC101 → **No**
> 
> Result: **∅** (no student is enrolled in all 3 courses)

> **Another example (subset):** Find students enrolled in BOTH CS101 and CS102:
> S = {CS101, CS102}
> R ÷ S = SID 101 only.

---

## 4. Additional Operations

### 4.1 Intersection (∩)

Get tuples in **both** R and S (R must be compatible with S).

**R ∩ S = R − (R − S)**

> **Example:** Find SIDs enrolled in both CS101 and CS102.
> ```
> π_SID(σ_CID='CS101'(E)) ∩ π_SID(σ_CID='CS102'(E)) = {101}
> ```

### 4.2 Grouping and Aggregation (𝒢)

**Notation:** _grouping_attrs 𝒢 _agg_function(attr) (R)

**Aggregation functions:** COUNT, SUM, AVG, MAX, MIN

> **Example 1:** Count students per department.
> ```
> Dept 𝒢 COUNT(SID)(Student)
> ```
> | Dept | COUNT |
> |---|---|
> | CSE | 2 |
> | ECE | 1 |
> | MECH | 1 |

> **Example 2:** Find average age of students per department.
> ```
> Dept 𝒢 AVG(Age)(Student)
> ```
> | Dept | AVG_Age |
> |---|---|
> | CSE | 21.5 |
> | ECE | 20 |
> | MECH | 21 |

---

## 5. Relational Calculus

Relational Calculus is **non-procedural** — you specify WHAT to retrieve, not HOW.

### 5.1 Tuple Relational Calculus (TRC)

**Notation:** `{t | condition(t)}`

Where `t` is a tuple variable.

> **Example 1:** Find all CSE students.
> ```
> {t | Student(t) AND t.Dept = 'CSE'}
> ```
> Translation: "Give me all tuples t from Student where Dept is CSE"

> **Example 2:** Find names of students enrolled in CS101.
> ```
> {t.SName | Student(t) AND ∃e(Enrollment(e) AND e.SID = t.SID AND e.CID = 'CS101')}
> ```
> Translation: "Give me the SName of student t, where there EXISTS an enrollment record e with the same SID and CID = CS101"

**Quantifiers:**
- **∃ (Existential):** There exists at least one
- **∀ (Universal):** For all / every

> **Example 3 (Universal):** Find students enrolled in ALL courses.
> ```
> {t.SName | Student(t) AND ∀c(Course(c) → ∃e(Enrollment(e) AND e.SID = t.SID AND e.CID = c.CID))}
> ```

### 5.2 Domain Relational Calculus (DRC)

Uses **domain variables** instead of tuple variables. Each variable represents values from an attribute's domain.

**Notation:** `{<x1, x2, ...> | condition}`

> **Example:** Find names of CSE students.
> ```
> {<n> | ∃s, a(<s, n, a, 'CSE'> ∈ Student)}
> ```
> Translation: "Give me names n, where there exists s (SID), a (Age) such that (s, n, a, 'CSE') is a Student tuple."

> **Example 2:** Find SNames of students who got grade A.
> ```
> {<n> | ∃s, a, d, c, g(<s, n, a, d> ∈ Student AND <s, c, g> ∈ Enrollment AND g = 'A')}
> ```

### Expressive Power
**Relational Algebra ≡ Safe Relational Calculus** (they express the same set of queries).

---

## 6. Query Processing & Optimization

### 6.1 What is Query Processing?

The steps involved in transforming a high-level query (SQL) into an efficient execution plan.

```
SQL Query
    ↓
  Parsing & Translation (→ Relational Algebra Expression)
    ↓
  Optimization (→ Efficient Evaluation Plan)
    ↓
  Evaluation
    ↓
  Result
```

### 6.2 Steps of Query Processing

#### Step 1: Parsing and Translation
- SQL query is parsed and checked for syntax errors
- Converted into an internal representation: **query tree** or relational algebra expression

> **Example SQL:**
> ```sql
> SELECT SName FROM Student WHERE Dept = 'CSE';
> ```
> **Relational Algebra:** `π_SName(σ_Dept='CSE'(Student))`

#### Step 2: Query Tree
A **query tree** (also called **operator tree**) is a tree where:
- Leaf nodes = base relations (tables)
- Internal nodes = relational algebra operations
- Root = final result

> **Example Query Tree for:** "Find names of students enrolled in CS101 with grade A"
> ```sql
> SELECT s.SName 
> FROM Student s, Enrollment e 
> WHERE s.SID = e.SID AND e.CID = 'CS101' AND e.Grade = 'A';
> ```
>
> ```
>              π_SName
>                 |
>          σ_Grade='A'
>                 |
>          σ_CID='CS101'
>                 |
>        σ_S.SID=E.SID
>                 |
>            Student × Enrollment
>           /                    \
>       Student              Enrollment
> ```

#### Step 3: Query Optimization
The optimizer selects the most efficient evaluation plan by:
- Choosing the order of operations
- Selecting which algorithm to use for each operation (e.g., nested loop join vs. hash join)
- Estimating costs

#### Step 4: Query Evaluation
Execute the chosen plan and return results.

### 6.3 Cost of Query Evaluation

Cost factors:
- **Number of disk I/O operations** (dominant factor)
- CPU time
- Communication cost (in distributed systems)

**Cost of selection:**
- Linear scan: O(n) — check every tuple
- Index-based: O(log n) — use B+ tree index

**Cost of join:**
- Nested loop join: O(n × m) where n, m = sizes of relations
- Sort-merge join: O(n log n + m log m)
- Hash join: O(n + m) — most efficient

---

## 7. Heuristic-Based Query Optimization

**Heuristics** are rule-of-thumb transformations that typically improve query performance.

### Equivalence Rules (Algebraic Transformation)

These rules allow us to transform one relational algebra expression into an equivalent one:

| Rule | Description |
|---|---|
| **1. Cascade of σ** | σ_(c1 AND c2)(R) ≡ σ_c1(σ_c2(R)) |
| **2. Commutativity of σ** | σ_c1(σ_c2(R)) ≡ σ_c2(σ_c1(R)) |
| **3. Cascade of π** | π_L1(π_L2(R)) ≡ π_L1(R) if L1 ⊆ L2 |
| **4. Commutativity of σ and π** | π_L(σ_c(R)) ≡ σ_c(π_L(R)) if c uses only attrs in L |
| **5. Commutativity of ×** | R × S ≡ S × R |
| **6. Commutativity of ⋈** | R ⋈ S ≡ S ⋈ R |
| **7. Associativity of ⋈** | (R ⋈ S) ⋈ T ≡ R ⋈ (S ⋈ T) |
| **8. Distributing σ over ⋈** | σ_c(R ⋈ S) ≡ σ_c(R) ⋈ S if c involves only R attrs |
| **9. Distributing π over ⋈** | π_L(R ⋈ S) ≡ π_L1(R) ⋈ π_L2(S) |

### Key Heuristic Rules

#### Rule 1: Perform Selections Early (Push Down Selections)
Reduce the size of intermediate relations as soon as possible.

> **Unoptimized:**
> ```
> σ_Dept='CSE'(Student ⋈ Enrollment)
> ```
>
> **Optimized (selection pushed down):**
> ```
> σ_Dept='CSE'(Student) ⋈ Enrollment
> ```
>
> **Why?** If Student has 1 million tuples and only 10,000 are CSE, the join now works on 10,000 tuples instead of 1 million.

#### Rule 2: Perform Projections Early (Push Down Projections)
Remove unnecessary attributes early to reduce tuple size.

> **Unoptimized:**
> ```
> π_SName, CID(Student ⋈ Enrollment)
> ```
>
> **Optimized:**
> ```
> π_SName, CID(π_SID, SName(Student) ⋈ π_SID, CID(Enrollment))
> ```

#### Rule 3: Avoid Cartesian Products
Replace Cartesian products followed by a selection with a join.

> σ_(S.SID=E.SID)(Student × Enrollment)  →  Student ⋈ Enrollment

#### Rule 4: Combine Cascaded Selections
Combine multiple selections into one to reduce passes over data.

> σ_c1(σ_c2(R)) → σ_(c1 AND c2)(R)

#### Rule 5: Choose Optimal Join Order
Join smallest relations first.

> **(A ⋈ B) ⋈ C** vs **A ⋈ (B ⋈ C)** — choose whichever produces smallest intermediate result.

### Optimized Query Tree Example

**Query:** "Find names of CSE students who got grade A in course CS101"

```sql
SELECT s.SName
FROM Student s JOIN Enrollment e ON s.SID = e.SID
WHERE s.Dept = 'CSE' AND e.CID = 'CS101' AND e.Grade = 'A';
```

**Initial (naive) Query Tree:**
```
              π_SName
                 |
       σ_Dept='CSE' AND CID='CS101' AND Grade='A'
                 |
             Student ⋈ Enrollment
```

**Optimized Query Tree (apply heuristics):**
```
              π_SName
                 |
                 ⋈ (on SID)
               /              \
    σ_Dept='CSE'            σ_CID='CS101' AND Grade='A'
          |                         |
       Student                  Enrollment
```

**Why better?**
- Selections reduce both relations before joining
- Only relevant tuples participate in the join
- Less I/O, less memory, faster execution

### Selectivity and Cost Estimates

**Selectivity** of a condition = fraction of tuples satisfying the condition.

- `σ_Dept='CSE'(Student)` → selectivity = 2/4 = 0.5 (2 out of 4 tuples)
- `σ_Grade='A'(Enrollment)` → selectivity = 2/4 = 0.5

**Using selectivity for cost estimation:**
- Expected output size = input size × selectivity
- Choose the operation with **lowest cost** (smallest output)
- Apply **most selective** conditions first

---

## 8. Practice Questions & Solutions

### Short Answer Questions

**Q1. What is the difference between selection and projection?**

**Answer:**
- **Selection (σ):** Filters **rows** (tuples) based on a condition. Output has same columns but fewer rows.
- **Projection (π):** Filters **columns** (attributes). Output has all rows but fewer columns (with duplicates removed).

> Example:
> - `σ_Dept='CSE'(Student)` → all CSE student rows, all 4 columns
> - `π_SName, Dept(Student)` → all 4 rows, only 2 columns

---

**Q2. What is the difference between Natural Join and Cartesian Product?**

**Answer:**
- **Cartesian Product (×):** Combines EVERY tuple of R with EVERY tuple of S → m×n tuples, many meaningless
- **Natural Join (⋈):** Combines tuples that MATCH on common attributes → only meaningful tuples, common columns appear once

> R × S (4×4 = 16 tuples) vs R ⋈ S (only matching tuples, far fewer)

---

**Q3. Write relational algebra for the following SQL:**
```sql
SELECT SName FROM Student 
WHERE Dept = 'CSE' AND Age > 20;
```

**Answer:**
```
π_SName(σ_Dept='CSE' AND Age>20(Student))
```

---

**Q4. Explain three heuristic rules used in query optimization.**

**Answer:**
1. **Push down selections:** Apply selection as early as possible to reduce relation sizes before joins
2. **Push down projections:** Remove unnecessary attributes early to reduce tuple sizes
3. **Avoid Cartesian products:** Always replace σ(R × S) with appropriate join R ⋈ S

---

### Relational Algebra Exercises

Using the same Student, Course, Enrollment tables:

**Q1.** Find names of students who got grade 'A' in any course.
```
π_SName(Student ⋈ σ_Grade='A'(Enrollment))
```
**Result:** Raj, Priya

---

**Q2.** Find course names taken by student 'Raj'.
```
π_CName(Course ⋈ (σ_SName='Raj'(Student) ⋈ Enrollment))
```
**Result:** DBMS, OS

---

**Q3.** Find names of students NOT enrolled in any course.
```
π_SName(Student) − π_SName(Student ⋈ Enrollment)
```
**Result:** Anita

---

**Q4.** Find names of students enrolled in all CSE courses.
```
Let R = π_SID, CID(Enrollment)
Let S = π_CID(σ_DeptName='CSE'(Course))
Result_SIDs = R ÷ S
π_SName(Result_SIDs ⋈ Student)
```

---

### TRC Questions

**Q1.** Write TRC for: Find SNames of students older than 21.
```
{t.SName | Student(t) AND t.Age > 21}
```

**Q2.** Write TRC for: Find names of students enrolled in CS101.
```
{t.SName | Student(t) AND ∃e(Enrollment(e) AND e.SID = t.SID AND e.CID = 'CS101')}
```

---

### MCQs

**Q1.** Which operation returns all tuples from R that are NOT in S?
- a) R ∪ S  b) R ∩ S  c) R − S  d) R × S

**Answer: c) R − S**

---

**Q2.** The result of π_A(R) where R has 100 tuples may have at most:
- a) 100 tuples  b) More than 100 tuples  c) Exactly 100 tuples  d) 1 tuple

**Answer: a) At most 100 tuples** (projection removes duplicates, so could be less)

---

**Q3.** Which relational calculus uses tuple variables?
- a) DRC  b) TRC  c) Both  d) Neither

**Answer: b) TRC**

---

**Q4.** In query optimization, "pushing down selections" means:
- a) Applying selections after all joins  
- b) Applying selections as early as possible  
- c) Removing all selections from the query  
- d) Combining all selections into one  

**Answer: b) Applying selections as early as possible**

---

*End of Module 2 Notes*

> **Next Module:** Module 3 — Database Design: Functional Dependencies & Normalization
