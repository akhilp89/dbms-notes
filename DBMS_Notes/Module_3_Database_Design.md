# 🟠 MODULE 3: Database Design & Normalization

## 📝 1. Functional Dependencies (FD)

A Functional Dependency is a constraint that specifies the relationship between two sets of attributes. It is the core concept behind database normalization.
*   **Definition**: $X \rightarrow Y$ (Read as "X determines Y"). This means if two tuples agree on the attributes in set $X$, they MUST also agree on the attributes in set $Y$.
    *   *Example*: $\text{SSN} \rightarrow \text{Name}$. If two records have the same SSN, they must have the same Name.
*   **Trivial vs Non-Trivial**:
    *   *Trivial FD*: $X \rightarrow Y$ is trivial if $Y$ is a subset of $X$ ($Y \subseteq X$). E.g., $\{\text{SSN, Name}\} \rightarrow \text{Name}$. This is always true.
    *   *Non-Trivial FD*: $Y$ is not a subset of $X$. E.g., $\text{SSN} \rightarrow \text{Name}$.

### 1.1 Armstrong's Axioms
Rules used to infer new FDs from a given set of FDs ($F$). They are *sound* (do not generate incorrect FDs) and *complete* (can generate all possible FDs).
1.  **Reflexivity**: If $Y \subseteq X$, then $X \rightarrow Y$.
2.  **Augmentation**: If $X \rightarrow Y$, then $XZ \rightarrow YZ$.
3.  **Transitivity**: If $X \rightarrow Y$ and $Y \rightarrow Z$, then $X \rightarrow Z$.
*Derived Rules*:
4.  **Union**: If $X \rightarrow Y$ and $X \rightarrow Z$, then $X \rightarrow YZ$.
5.  **Decomposition**: If $X \rightarrow YZ$, then $X \rightarrow Y$ and $X \rightarrow Z$.
6.  **Pseudotransitivity**: If $X \rightarrow Y$ and $WY \rightarrow Z$, then $WX \rightarrow Z$.

### 1.2 Attribute Closure ($X^+$)
The set of all attributes that can be functionally determined by an attribute set $X$ under a set of FDs $F$.
*   **Usage**: To determine if an attribute set is a Super Key. If $X^+$ contains all attributes of the relation, then $X$ is a Super Key.

### 1.3 Minimal Cover (Canonical Cover)
A minimal cover $F_c$ of a set of FDs $F$ is an equivalent set of FDs that is as small as possible.
*Algorithm*:
1.  **Right-hand side reduction**: Decompose FDs so every RHS has only one attribute. (e.g., $A \rightarrow BC$ becomes $A \rightarrow B, A \rightarrow C$).
2.  **Left-hand side reduction**: Remove extraneous attributes from the LHS. If $AB \rightarrow C$, check if $A \rightarrow C$ or $B \rightarrow C$ holds by themselves. If $A^+$ contains $B$, then $B$ is extraneous.
3.  **Remove redundant FDs**: Check each FD $X \rightarrow Y$. Compute $X^+$ using the remaining FDs (excluding $X \rightarrow Y$). If $Y$ is still in $X^+$, the FD is redundant and can be deleted.

## 📝 2. Normalization

Normalization is the process of decomposing a database schema into smaller, well-structured relations to eliminate data anomalies.
*   **Anomalies**:
    *   *Insertion Anomaly*: Inability to insert data because other unrelated data is missing. (e.g., Cannot insert a new department until an employee is assigned to it).
    *   *Deletion Anomaly*: Deleting one piece of data accidentally deletes other unrelated data. (e.g., Deleting the last employee in a department deletes the department's information).
    *   *Update Anomaly*: Updating a piece of data requires updating multiple rows, risking inconsistency.

### 2.1 First Normal Form (1NF)
A relation is in 1NF if all its attributes are **atomic** (indivisible) and it contains no repeating groups or multi-valued attributes.
*   *Fix*: If a tuple has a multi-valued attribute (e.g., Phone = "123, 456"), create a new tuple for each value, or move it to a new table.

### 2.2 Second Normal Form (2NF)
A relation is in 2NF if it is in 1NF AND every non-prime attribute is **fully functionally dependent** on the primary key.
*   *Prime Attribute*: An attribute that is part of any candidate key.
*   *Partial Dependency*: When a non-prime attribute depends on only a *part* of a composite candidate key.
*   *Fix*: Decompose the table. Move the partially dependent attributes and the part of the key they depend on into a new table.

### 2.3 Third Normal Form (3NF)
A relation is in 3NF if it is in 2NF AND there are no **transitive dependencies** of non-prime attributes on the primary key.
*   *Transitive Dependency*: $X \rightarrow Y$ and $Y \rightarrow Z$, where $Y$ is not a candidate key, meaning $X \rightarrow Z$ transitively.
*   *Formal Definition*: For every non-trivial FD $X \rightarrow Y$, either:
    1.  $X$ is a Super Key, OR
    2.  $Y$ is a Prime Attribute.

### 2.4 Boyce-Codd Normal Form (BCNF)
A stricter version of 3NF. It eliminates anomalies that can still occur in 3NF if the relation has overlapping composite candidate keys.
*   *Formal Definition*: For every non-trivial FD $X \rightarrow Y$, $X$ **MUST** be a Super Key.
*   Every BCNF relation is in 3NF, but a 3NF relation is not necessarily in BCNF.

### 2.5 Multi-Valued Dependencies & 4NF
*   **Multi-Valued Dependency (MVD)**: Denoted $X \twoheadrightarrow Y$. Occurs when a single value of $X$ determines multiple values of $Y$ independently of other attributes in the relation.
*   **4NF**: A relation is in 4NF if it is in BCNF and for every non-trivial MVD $X \twoheadrightarrow Y$, $X$ is a superkey. Eliminates independent multi-valued facts stored in the same table.

### 2.6 Join Dependencies & 5NF
*   **Join Dependency (JD)**: Denoted $\bowtie(R_1, R_2, \dots, R_n)$. Exists if relation $R$ is equal to the join of its projections $R_1, R_2, \dots, R_n$.
*   **5NF (Project-Join Normal Form)**: A relation is in 5NF if it is in 4NF and every non-trivial join dependency is implied by the candidate keys. It cannot be decomposed further losslessly.

## 📝 3. Decomposition Properties

When decomposing a relation $R$ into $R_1$ and $R_2$, two properties are crucial:

### 3.1 Lossless-Join Decomposition
Ensures that no data is lost and no fake (spurious) data is generated when joining the decomposed tables back together.
*   *Test*: $R_1 \bowtie R_2$ must equal $R$.
*   *Condition*: The intersection of the two schemas must be a superkey for at least one of the schemas. That is, $R_1 \cap R_2 \rightarrow R_1$ OR $R_1 \cap R_2 \rightarrow R_2$.
*   **BCNF decomposition ALWAYS guarantees lossless join.**

### 3.2 Dependency Preservation
Ensures that all original constraints (FDs) can be checked on the decomposed tables without having to join them back together.
*   Let $F$ be the set of FDs on $R$. The decomposition is dependency preserving if $(F_1 \cup F_2 \cup \dots \cup F_n)^+ = F^+$.
*   **BCNF decomposition DOES NOT always guarantee dependency preservation.** 3NF decomposition can be engineered to guarantee both lossless join and dependency preservation.

---

## ❓ Deep-Dive Exam Questions & Solutions

**Q1: Let R = (A, B, C, D, E, F) and FDs = {A $\rightarrow$ BC, C $\rightarrow$ DA, E $\rightarrow$ ABC, F $\rightarrow$ V}. Calculate the closure of {C, E}.**
**Solution**:
1.  Initialize $\{C, E\}^+ = \{C, E\}$.
2.  Check FDs:
    *   $C \rightarrow DA$: C is in the closure, so add D, A. Closure = $\{C, E, D, A\}$.
    *   $A \rightarrow BC$: A is in the closure, so add B, C. Closure = $\{C, E, D, A, B\}$.
    *   $E \rightarrow ABC$: E is in the closure, so add A, B, C (already there).
    *   $F \rightarrow V$: F is not in the closure.
3.  Final Closure: $\{C, E\}^+ = \{A, B, C, D, E\}$.

**Q2: A relation R(A, B, C, D) has FDs {AB $\rightarrow$ C, C $\rightarrow$ D, D $\rightarrow$ A}. Find all candidate keys and determine the highest normal form.**
**Solution**:
*   *Step 1: Find Candidate Keys*.
    *   Check AB: $\{AB\}^+ = \{A, B, C, D\}$. (AB is a candidate key).
    *   Check BC: $\{BC\}^+ = \{B, C, D, A\}$. (BC is a candidate key).
    *   Check BD: $\{BD\}^+ = \{B, D, A, C\}$. (BD is a candidate key).
    *   Prime attributes = {A, B, C, D}. All attributes are prime!
*   *Step 2: Check Normal Forms*.
    *   Is it in 2NF? All attributes are prime, so there are no non-prime attributes to have partial dependencies. Yes, it is in 2NF.
    *   Is it in 3NF? Since all attributes are prime, condition 2 of 3NF (Y is a prime attribute) is satisfied for all FDs. Yes, it is in 3NF.
    *   Is it in BCNF? Check LHS of all FDs:
        *   $AB \rightarrow C$: AB is a superkey (Valid).
        *   $C \rightarrow D$: C is NOT a superkey (Violates BCNF).
        *   $D \rightarrow A$: D is NOT a superkey (Violates BCNF).
*   *Conclusion*: The relation is in **3NF** but not BCNF.

**Q3: Explain the Canonical Cover algorithm with an example.**
**Solution**: Find canonical cover for $F = \{A \rightarrow BC, B \rightarrow C, A \rightarrow B, AB \rightarrow C\}$.
1.  *RHS Reduction*: $\{A \rightarrow B, A \rightarrow C, B \rightarrow C, A \rightarrow B, AB \rightarrow C\}$. Remove duplicate $A \rightarrow B$. $F = \{A \rightarrow B, A \rightarrow C, B \rightarrow C, AB \rightarrow C\}$.
2.  *LHS Reduction*: Look at $AB \rightarrow C$. Can we remove A or B?
    *   Is A extraneous? Check if $B \rightarrow C$ holds. Yes, it's explicitly in F. So A is extraneous. Remove A. The FD becomes $B \rightarrow C$ (which is a duplicate, so discard).
    *   Current $F = \{A \rightarrow B, A \rightarrow C, B \rightarrow C\}$.
3.  *Redundancy Check*:
    *   Check $A \rightarrow C$: If we remove it, can we still derive C from A using the rest? Using $\{A \rightarrow B, B \rightarrow C\}$, yes! By transitivity, $A \rightarrow C$ holds. Thus, $A \rightarrow C$ is redundant. Remove it.
*Final Canonical Cover*: $F_c = \{A \rightarrow B, B \rightarrow C\}$.
