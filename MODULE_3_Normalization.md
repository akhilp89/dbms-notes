# MODULE 3 — Database Design: Functional Dependencies & Normalization
**Course:** Database Management Systems (CS2009) | **CO3**

---

## Table of Contents
1. [Informal Design Guidelines](#1-informal-design-guidelines)
2. [Functional Dependencies (FD)](#2-functional-dependencies-fd)
3. [Armstrong's Axioms (Inference Rules)](#3-armstrongs-axioms-inference-rules)
4. [Attribute Closure](#4-attribute-closure)
5. [Equivalence of Sets of FDs](#5-equivalence-of-sets-of-fds)
6. [Minimal Cover (Canonical Cover)](#6-minimal-cover-canonical-cover)
7. [Normalization](#7-normalization)
8. [Normal Forms](#8-normal-forms)
9. [Lossless Join & Dependency Preservation](#9-lossless-join--dependency-preservation)
10. [Multi-Valued Dependencies & 4NF](#10-multi-valued-dependencies--4nf)
11. [Join Dependencies & 5NF](#11-join-dependencies--5nf)
12. [Practice Questions & Solutions](#12-practice-questions--solutions)

---

## 1. Informal Design Guidelines

Before formal normalization, here are **four informal guidelines** for a good relational design:

### Guideline 1: Design relations with clear semantics
Each relation should represent **one entity or one relationship** — not a mix.

> **Bad design:** `EmpDept(EmpID, EmpName, DeptID, DeptName, DeptLocation)`  
> **Problem:** This mixes employee info with department info.
>
> **Good design:**  
> `Employee(EmpID, EmpName, DeptID)`  
> `Department(DeptID, DeptName, DeptLocation)`

### Guideline 2: Avoid redundancy and update anomalies
Storing the same information in multiple tuples leads to **update, insertion, and deletion anomalies**.

> **Example — Bad schema:** `StudentCourse(SID, SName, Dept, CID, Grade)`

| SID | SName | Dept | CID | Grade |
|---|---|---|---|---|
| 101 | Raj | CSE | CS101 | A |
| 101 | Raj | CSE | CS102 | B |  ← Raj's name and dept repeated!
| 102 | Priya | ECE | EC101 | A |

**Update Anomaly:** If Raj changes department, we must update multiple rows.  
**Insertion Anomaly:** Can't insert a student with no courses yet (CID would be null).  
**Deletion Anomaly:** Deleting Priya's only enrollment also deletes Priya's existence in the DB.

### Guideline 3: Avoid NULL values
Relations should be designed so that NULLs are rare. Attributes that are often null should be in separate relations.

### Guideline 4: Avoid spurious tuples
Joining relations should always produce the original data — no extra (spurious) tuples.

---

## 2. Functional Dependencies (FD)

### Definition
A **functional dependency** X → Y (read: X determines Y, or Y is functionally dependent on X) holds on relation R if:  
For any two tuples t1 and t2 in R, if **t1[X] = t2[X]**, then **t1[Y] = t2[Y]**.

In simpler terms: knowing the value of X is enough to determine the value of Y.

> **Example:**
> In `Student(SID, SName, Dept, DeptHead)`:
> - `SID → SName` ✓ (each SID has one name)
> - `SID → Dept` ✓ (each student belongs to one department)
> - `Dept → DeptHead` ✓ (each department has one head)
> - `SName → SID` ✗ (two students could have same name)

### Types of Functional Dependencies

#### Trivial FD
X → Y is **trivial** if Y ⊆ X (Y is a subset of X).

> Example: `{SID, SName} → SID` is trivial.

#### Non-Trivial FD
X → Y is **non-trivial** if Y ⊄ X.

> Example: `SID → SName` is non-trivial.

#### Partial Dependency
Y is **partially dependent** on X if X is a composite key and Y depends on a **proper subset** of X.

> Example: Key = `{SID, CID}`, and `SName → SID` → SName is partially dependent on the key.

#### Transitive Dependency
X → Z is **transitive** if X → Y and Y → Z (and Y does not determine X).

> Example: `SID → Dept` and `Dept → DeptHead`, so `SID → DeptHead` is transitive.

### Why FDs Matter
FDs are used to:
- Identify keys (if X → all other attributes, X is a superkey)
- Detect redundancy
- Guide normalization

---

## 3. Armstrong's Axioms (Inference Rules)

Armstrong's axioms are a complete and sound set of rules for deriving all FDs that logically follow from a given set F.

### Primary (Sound & Complete) Rules

#### Rule 1: Reflexivity
If Y ⊆ X, then X → Y.

> Example: `{SID, SName} → SID` (trivial FD)

#### Rule 2: Augmentation
If X → Y, then XZ → YZ (add same attributes to both sides).

> Example: If `SID → SName`, then `{SID, CID} → {SName, CID}`

#### Rule 3: Transitivity
If X → Y and Y → Z, then X → Z.

> Example: `SID → Dept` and `Dept → DeptHead` → `SID → DeptHead`

### Derived Rules (from Armstrong's axioms)

#### Rule 4: Union
If X → Y and X → Z, then X → YZ.

> Example: `SID → SName` and `SID → Dept` → `SID → {SName, Dept}`

#### Rule 5: Decomposition
If X → YZ, then X → Y and X → Z.

> Example: `SID → {SName, Dept}` → `SID → SName` and `SID → Dept`

#### Rule 6: Pseudotransitivity
If X → Y and WY → Z, then WX → Z.

> Example: `SID → Dept` and `{Dept, CID} → Room` → `{SID, CID} → Room`

---

## 4. Attribute Closure

The **attribute closure** of a set of attributes X with respect to a set of FDs F, denoted **X⁺**, is the set of all attributes that can be determined from X using F.

### Algorithm to Compute X⁺

```
X⁺ := X
Repeat:
    For each FD (A → B) in F:
        If A ⊆ X⁺ then X⁺ := X⁺ ∪ B
Until no change occurs
```

### Example

**Given:** R(A, B, C, D, E), F = {A → B, B → C, C → D, A → E}

**Find:** A⁺

```
Start: A⁺ = {A}
A → B: A ⊆ {A} → A⁺ = {A, B}
B → C: B ⊆ {A, B} → A⁺ = {A, B, C}
C → D: C ⊆ {A, B, C} → A⁺ = {A, B, C, D}
A → E: A ⊆ {A, B, C, D} → A⁺ = {A, B, C, D, E}
```

**A⁺ = {A, B, C, D, E}** — A is a **superkey** (determines all attributes)!

### Uses of Attribute Closure

1. **Finding keys:** If X⁺ = all attributes → X is a superkey
2. **Testing FD:** X → Y holds iff Y ⊆ X⁺
3. **Checking membership in F⁺**

---

## 5. Equivalence of Sets of FDs

Two sets of FDs **F** and **G** are **equivalent** (F ≡ G) if:
- Every FD in F can be derived from G (F ⊆ G⁺)
- Every FD in G can be derived from F (G ⊆ F⁺)

### Testing Equivalence
F ≡ G iff F covers G AND G covers F.

**F covers G:** Every FD in G can be derived from F.
- For each X → Y in G: check if Y ⊆ X⁺_F (attribute closure using F)

---

## 6. Minimal Cover (Canonical Cover)

A **minimal cover** (canonical cover) Fc of F is a set of FDs equivalent to F that is:
1. **Right-hand side is a single attribute** (all FDs of form X → A)
2. **No redundant FD** (removing any FD makes it non-equivalent)
3. **No redundant attribute on LHS** (no extraneous attribute in any FD's LHS)

### Algorithm to Find Minimal Cover

**Step 1:** Decompose all FDs so each has a single attribute on the right (use decomposition rule).

**Step 2:** Remove extraneous (redundant) attributes from LHS.
- For each FD XA → B: Check if A is extraneous by testing if B ∈ (X)⁺ with that FD replaced by X → B.

**Step 3:** Remove redundant FDs.
- For each FD X → A: Remove it from F. Check if A ∈ X⁺ using remaining FDs. If yes, FD is redundant.

### Example

**Given:** F = {A → BC, B → C, A → B, AB → C}

**Step 1:** Decompose RHS:
F = {A → B, A → C, B → C, A → B, AB → C}
Removing duplicate: F = {A → B, A → C, B → C, AB → C}

**Step 2:** Remove extraneous LHS attributes:
For `AB → C`: Is A extraneous? Check if C ∈ B⁺.
B⁺ = {B, C} (using B → C) → C ∈ B⁺ → YES, A is extraneous!
Replace AB → C with B → C (already exists).

F = {A → B, A → C, B → C}

**Step 3:** Remove redundant FDs:
- Remove `A → C`: Is C ∈ A⁺ without this FD?
  A⁺ = A → B → C (using A → B and B → C) → C ∈ A⁺ → YES, A → C is redundant!

**Minimal Cover:** Fc = {A → B, B → C}

---

## 7. Normalization

**Normalization** is the process of decomposing a relation into smaller, well-structured relations to eliminate redundancy and avoid anomalies.

**Goal:** Design a "good" relational schema by ensuring each relation is in a desired normal form.

### General Process
1. Identify FDs in the relation
2. Identify the primary key
3. Check for partial dependencies → eliminate → 2NF
4. Check for transitive dependencies → eliminate → 3NF
5. Check for overlapping candidate keys → eliminate → BCNF
6. Check for multi-valued dependencies → eliminate → 4NF
7. Check for join dependencies → eliminate → 5NF

---

## 8. Normal Forms

### 8.1 First Normal Form (1NF)

**Condition:** All attributes must have **atomic (indivisible) values**. No repeating groups or multi-valued attributes.

> **Violation Example:**
> | SID | SName | Courses |
> |---|---|---|
> | 101 | Raj | DBMS, OS |  ← Multi-valued attribute!

> **1NF Fix:**
> | SID | SName | Course |
> |---|---|---|
> | 101 | Raj | DBMS |
> | 101 | Raj | OS |

---

### 8.2 Second Normal Form (2NF)

**Condition:** Must be in 1NF AND every **non-prime attribute** must be **fully functionally dependent** on the primary key (no partial dependencies).

> *A partial dependency exists when a non-prime attribute depends on only PART of a composite key.*

> **Violation Example:**
> `StudentCourse(SID, CID, SName, CourseName, Grade)`
> PK = {SID, CID}
> FDs: SID → SName (partial!), CID → CourseName (partial!), {SID, CID} → Grade (full)

**Partial dependencies:**
- `SID → SName` (SName depends only on SID, not full key)
- `CID → CourseName` (CourseName depends only on CID, not full key)

> **2NF Decomposition:**
> - `Student(SID, SName)` — partial dependency removed
> - `Course(CID, CourseName)` — partial dependency removed
> - `Enrollment(SID, CID, Grade)` — only full dependency remains

---

### 8.3 Third Normal Form (3NF)

**Condition:** Must be in 2NF AND no **non-prime attribute** is **transitively dependent** on the primary key.

> *A transitive dependency: if X → Y and Y → Z (Y is not a key), then X → Z is transitive.*

> **Violation Example:**
> `Employee(EmpID, Dept, DeptHead)`
> PK = EmpID
> FDs: EmpID → Dept, Dept → DeptHead
> **Transitive:** EmpID → DeptHead (via Dept)

> **3NF Decomposition:**
> - `Employee(EmpID, Dept)` — PK: EmpID
> - `Department(Dept, DeptHead)` — PK: Dept

### Formal 3NF Definition
A relation R is in 3NF if for every non-trivial FD X → A:
- X is a **superkey**, OR
- A is a **prime attribute** (part of some candidate key)

---

### 8.4 Boyce-Codd Normal Form (BCNF)

**Condition:** Must be in 3NF AND for every non-trivial FD X → Y, X must be a **superkey**.

BCNF is **stricter than 3NF** — it eliminates even those cases where A is a prime attribute (which 3NF allows).

> **Violation Example:**
> `CourseInstructor(Student, Course, Instructor)`
> Assume each instructor teaches exactly one course, each student can take a course from only one instructor.
> Candidate Keys: {Student, Course}, {Student, Instructor}
> FD: Instructor → Course (Instructor is NOT a superkey!)

This is in 3NF (Course is prime) but **NOT BCNF**.

> **BCNF Decomposition:**
> - `InstructorCourse(Instructor, Course)` — PK: Instructor
> - `StudentInstructor(Student, Instructor)` — PK: {Student, Instructor}

### 3NF vs BCNF Comparison

| Aspect | 3NF | BCNF |
|---|---|---|
| **Condition** | X is superkey OR A is prime | X must be superkey (always) |
| **Anomalies** | May have some redundancy | Eliminates all redundancy |
| **Lossless Join** | Always achievable | Always achievable |
| **Dependency Preservation** | Always achievable | May NOT be achievable |

> **Key insight:** Always prefer BCNF. If BCNF decomposition doesn't preserve dependencies, use 3NF.

---

## 9. Lossless Join & Dependency Preservation

### 9.1 Lossless Join Decomposition

A decomposition of R into {R1, R2} is **lossless** if:
`R1 ⋈ R2 = R` (natural join gives back the original relation exactly)

**Test for Binary Decomposition:** R1 ∩ R2 → R1 or R1 ∩ R2 → R2

In other words, the common attributes of R1 and R2 must be a key in at least one of them.

> **Example:**
> R(A, B, C), F = {A → B, B → C}
> Decompose into R1(A, B) and R2(B, C)
> R1 ∩ R2 = {B}
> B → C holds, so B → R2's attributes → **Lossless!**

> **Lossy Example:**
> R(A, B, C), decompose into R1(A, B) and R2(A, C)
> R1 ∩ R2 = {A}
> If A → B is not an FD, then this may be lossy — natural join could produce extra tuples.

### 9.2 Dependency Preservation

A decomposition preserves dependencies if every FD in F can be verified using only the schema of ONE of the decomposed relations (without joining).

> **Example:**
> R(A, B, C), F = {A → B, B → C}
> Decomposed into R1(A, B), R2(B, C)
> - A → B can be checked in R1 ✓
> - B → C can be checked in R2 ✓
> **→ Dependency preserving!**

> **Non-preserving Example:**
> R(Student, Course, Instructor), FD: Instructor → Course
> BCNF decomposition: R1(Instructor, Course), R2(Student, Instructor)
> The FD is preserved (in R1). ✓
>
> But consider: FD {Student, Course} → Instructor
> This FD spans both relations → need to JOIN to verify it. **Not preserved!**

---

## 10. Multi-Valued Dependencies & 4NF

### Multi-Valued Dependency (MVD)

X →→ Y (X multi-determines Y) holds in R if:  
For any two tuples t1, t2 with t1[X] = t2[X], there exist tuples t3, t4 such that:
- t3[X] = t4[X] = t1[X]
- t3[Y] = t1[Y], t3[Z] = t2[Z]
- t4[Y] = t2[Y], t4[Z] = t1[Z]

**In simpler terms:** The set of Y values associated with an X value is **independent** of other attributes (Z = R − X − Y).

> **Example:** A professor can teach multiple courses AND speak multiple languages, independently.

| Professor | Course | Language |
|---|---|---|
| Sharma | DBMS | Hindi |
| Sharma | DBMS | English |
| Sharma | OS | Hindi |
| Sharma | OS | English |

Here: `Professor →→ Course` and `Professor →→ Language`

This redundancy arises because Course and Language are **independent** — adding a new course forces adding all language combinations.

### 4NF Definition

A relation R is in **4NF** if for every non-trivial MVD X →→ Y:
- X is a **superkey** of R

> **4NF Decomposition of above:**
> - `ProfCourse(Professor, Course)` — PK: {Professor, Course}
> - `ProfLanguage(Professor, Language)` — PK: {Professor, Language}

---

## 11. Join Dependencies & 5NF

### Join Dependency (JD)

A relation R satisfies a **join dependency** **(R1, R2, ..., Rn)** if R = R1 ⋈ R2 ⋈ ... ⋈ Rn.

**Note:** MVD is a special case of JD (binary join dependency).

### 5NF (Project-Join Normal Form / PJNF)

A relation is in **5NF** if for every non-trivial join dependency **(R1, R2, ..., Rn)**:
- Every Ri is a superkey of R

**5NF** eliminates all redundancy due to join dependencies.

> **Example:**
> `SupplierPartProject(Supplier, Part, Project)` — a supplier supplies a part for a project

If the constraint is: "If supplier S supplies part P AND supplier S works on project J AND part P is used in project J → then S supplies P for J", then JD: (SP, SJ, PJ) applies.

Decompose into:
- `SupplierPart(Supplier, Part)`
- `SupplierProject(Supplier, Project)`
- `PartProject(Part, Project)`

### Summary of Normal Forms

| Normal Form | Eliminates | Condition |
|---|---|---|
| **1NF** | Non-atomic attributes | All attributes are atomic |
| **2NF** | Partial dependencies | No partial FD on primary key |
| **3NF** | Transitive dependencies | No transitive FD on primary key (some leniency for prime attrs) |
| **BCNF** | All FD-based anomalies | Every determinant is a superkey |
| **4NF** | MVD-based redundancy | Every MVD determinant is a superkey |
| **5NF** | JD-based redundancy | Every JD component is a superkey |

```
1NF ⊃ 2NF ⊃ 3NF ⊃ BCNF ⊃ 4NF ⊃ 5NF
(each higher NF is a subset of the previous — stricter)
```

---

## 12. Practice Questions & Solutions

### FD and Closure Questions

**Q1.** Given R(A, B, C, D, G, H, I) and F = {A → B, A → C, CG → H, CG → I, B → H}

**(a)** Find A⁺
```
A⁺ = {A}
A → B → A⁺ = {A, B}
A → C → A⁺ = {A, B, C}
B → H → A⁺ = {A, B, C, H}
No more applicable → A⁺ = {A, B, C, H}
```
A is NOT a superkey (D, G, I not determined).

**(b)** Find AG⁺
```
AG⁺ = {A, G}
A → B → {A, B, G}
A → C → {A, B, C, G}
CG → H → {A, B, C, G, H}
CG → I → {A, B, C, G, H, I}
B → H (already there)
AG⁺ = {A, B, C, G, H, I}
```
AG is NOT a superkey (D missing).

**(c)** Is A → H derivable from F?
Check: Is H ∈ A⁺ = {A, B, C, H}? YES → **A → H is derivable.**

---

**Q2.** Find the minimal cover of F = {A → BC, B → C, A → B, AB → C}

**Step 1 — Single RHS:**
{A → B, A → C, B → C, A → B, AB → C}
Remove duplicate A → B:
{A → B, A → C, B → C, AB → C}

**Step 2 — Remove extraneous LHS:**
For AB → C: Is A extraneous? 
B⁺ = {B, C} (using B → C) → C ∈ B⁺ → A is extraneous.
Replace AB → C with B → C (already exists).
F = {A → B, A → C, B → C}

**Step 3 — Remove redundant FDs:**
Remove A → C: A⁺ (without A → C) = ?
A → B → C (via B → C) → C ∈ A⁺ → A → C is redundant!
F = {A → B, B → C}

**Minimal Cover:** {A → B, B → C}

---

### Normalization Questions

**Q3.** Normalize the following to BCNF:

`R(EmployeeID, ProjectID, EmployeeName, ProjectName, Hours, DeptID, DeptName)`

**FDs:**
- EmpID → EmpName, DeptID
- DeptID → DeptName
- ProjID → ProjName
- {EmpID, ProjID} → Hours

**Primary Key:** {EmpID, ProjID}

**Step 1 — Check 1NF:** All attributes atomic ✓

**Step 2 — Check 2NF:**
- EmpID → EmpName (partial — EmpID is only part of PK)
- EmpID → DeptID (partial)
- ProjID → ProjName (partial)
- {EmpID, ProjID} → Hours (full ✓)

**2NF Decomposition:**
- R1(EmpID, EmpName, DeptID) — PK: EmpID
- R2(ProjID, ProjName) — PK: ProjID
- R3(EmpID, ProjID, Hours) — PK: {EmpID, ProjID}

**Step 3 — Check 3NF on R1:**
EmpID → DeptID → DeptName (transitive!)

**3NF Decomposition of R1:**
- R1a(EmpID, EmpName, DeptID) — PK: EmpID
- R1b(DeptID, DeptName) — PK: DeptID

**Final BCNF schema:**
- `Employee(EmpID, EmpName, DeptID)` — PK: EmpID
- `Department(DeptID, DeptName)` — PK: DeptID
- `Project(ProjID, ProjName)` — PK: ProjID
- `WorksOn(EmpID, ProjID, Hours)` — PK: {EmpID, ProjID}

---

**Q4.** Check if the decomposition is lossless:
R(A, B, C, D), F = {A → B, B → CD}
Decomposed into R1(A, B) and R2(B, C, D)

**Test:** R1 ∩ R2 = {B}
Check if B → R2 attributes: B → CD ✓ (B determines all of R2)
**Result: Lossless decomposition ✓**

---

### MCQs

**Q1.** Which anomaly refers to the inability to add new data without also adding unrelated data?
- a) Update anomaly  
- b) Deletion anomaly  
- c) Insertion anomaly  
- d) Redundancy anomaly

**Answer: c) Insertion anomaly**

---

**Q2.** A relation is in 2NF if:
- a) It has no partial dependencies  
- b) It has no transitive dependencies  
- c) It is in 1NF and has no partial dependencies  
- d) Every determinant is a superkey

**Answer: c) It is in 1NF and has no partial dependencies**

---

**Q3.** BCNF is stricter than 3NF because:
- a) It eliminates multi-valued dependencies  
- b) It does not allow prime attributes to be on the RHS of non-superkey FDs  
- c) It always preserves dependencies  
- d) It eliminates join dependencies

**Answer: b) It does not allow prime attributes to be on the RHS of non-superkey FDs**

---

**Q4.** Armstrong's axiom of Transitivity states:
- a) If X → Y, then XZ → YZ  
- b) If X → Y and Y → Z, then X → Z  
- c) If Y ⊆ X, then X → Y  
- d) If X → Y and X → Z, then X → YZ

**Answer: b) If X → Y and Y → Z, then X → Z**

---

*End of Module 3 Notes*

> **Next Module:** Module 4 — Transaction Processing, Concurrency Control & Database Recovery
