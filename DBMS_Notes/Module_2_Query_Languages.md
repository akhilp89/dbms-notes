# 🟡 MODULE 2: Query Languages & Optimization

## 📝 1. Relational Algebra

Relational Algebra is a theoretical, procedural query language. It consists of a set of operations that take one or two relations as input and produce a new relation as output. It is the mathematical foundation for SQL.

### 1.1 Fundamental (Basic) Operations
These are the primitive operations that cannot be derived from others.
*   **Select ($\sigma$)**: Unary operation. Selects rows (tuples) that satisfy a specific predicate. 
    *   *Syntax*: $\sigma_P(R)$
    *   *Example*: $\sigma_{\text{Salary} > 50000}(\text{Employee})$ filters all employees earning over 50K.
*   **Project ($\pi$)**: Unary operation. Selects specific columns (attributes) and discards the rest. By definition of a set, it automatically removes duplicate rows.
    *   *Syntax*: $\pi_{A_1, A_2}(R)$
    *   *Example*: $\pi_{\text{Name, Dept}}(\text{Employee})$ returns only the Name and Dept columns.
*   **Union ($\cup$)**: Binary operation. Returns all tuples present in relation R, relation S, or both.
    *   *Condition*: R and S must be **union-compatible** (same number of attributes, and corresponding attributes must have compatible domains).
*   **Set Difference ($-$)**: Binary operation. Returns tuples present in relation R but NOT in relation S. Must be union-compatible.
    *   *Syntax*: $R - S$
*   **Cartesian Product ($\times$)**: Binary operation. Also called cross-product. Pairs every tuple in R with every tuple in S. If R has $n$ tuples and S has $m$ tuples, the result has $n \times m$ tuples.
    *   *Syntax*: $R \times S$
*   **Rename ($\rho$)**: Unary operation. Allows us to rename a relation or its attributes.
    *   *Syntax*: $\rho_X(E)$ renames expression $E$ to $X$.

### 1.2 Derived (Additional) Operations
These are built using the fundamental operations for convenience.
*   **Set Intersection ($\cap$)**: Returns tuples present in BOTH R and S. $R \cap S = R - (R - S)$.
*   **Theta Join ($\bowtie_\theta$)**: A Cartesian product followed by a selection. 
    *   $R \bowtie_\theta S = \sigma_\theta (R \times S)$.
*   **Equijoin**: A Theta Join where the condition $\theta$ contains only equality comparisons ($=$).
*   **Natural Join ($\bowtie$)**: A special case of Equijoin. It automatically joins on all attributes with the *same name* in both relations, and it removes the duplicate columns from the output.
*   **Outer Joins**: Used to keep data that doesn't match the join condition. Pad missing values with NULL.
    *   **Left Outer Join (⟕)**: Keeps all tuples from the left relation.
    *   **Right Outer Join (⟖)**: Keeps all tuples from the right relation.
    *   **Full Outer Join (⟗)**: Keeps all tuples from both relations.

## 📝 2. Relational Calculus

Unlike Relational Algebra (which tells *how* to compute the result), Relational Calculus is non-procedural (it tells *what* the result should be). It uses mathematical logic/predicates.

### 2.1 Tuple Relational Calculus (TRC)
Queries are of the form: $\{t \mid P(t)\}$ (Read as: "The set of all tuples $t$ such that predicate $P$ is true for $t$").
*   *Example*: Find names of all employees making more than 50K.
    $\{ t.\text{Name} \mid \text{Employee}(t) \land t.\text{Salary} > 50000 \}$

### 2.2 Domain Relational Calculus (DRC)
Uses domain variables that represent attribute values rather than entire tuples.
Queries are of the form: $\{ \langle x_1, x_2, \dots, x_n \rangle \mid P(x_1, x_2, \dots, x_n) \}$
*   *Example*: Find names of all employees making more than 50K.
    $\{ \langle n \rangle \mid \exists s (\langle n, s \rangle \in \text{Employee} \land s > 50000) \}$

## 📝 3. Query Processing & Optimization

When you execute an SQL query, the DBMS must figure out the best way to execute it.

### 3.1 Steps of Query Processing
1.  **Parsing and Translation**: The SQL query is parsed for syntax errors, relation/attribute names are verified against the system catalog, and it is translated into an internal representation (a Relational Algebra expression / Query Tree).
2.  **Optimization**: A query can often be executed in many different ways (different execution plans). The optimizer calculates the estimated cost of each plan (based on disk I/O, CPU, etc.) and chooses the most efficient one.
3.  **Evaluation**: The query evaluation engine takes the chosen plan, executes it against the database files, and returns the output to the user.

### 3.2 Query Optimization using Heuristics
Heuristic optimization applies rule-of-thumb transformations to the query tree to reduce the size of intermediate relations.
*   **Equivalence Rules**:
    1.  *Cascade of Selections*: $\sigma_{\theta_1 \land \theta_2}(R) = \sigma_{\theta_1}(\sigma_{\theta_2}(R))$. You can break complex AND conditions into a sequence of smaller selections.
    2.  *Commutativity of Selections*: $\sigma_{\theta_1}(\sigma_{\theta_2}(R)) = \sigma_{\theta_2}(\sigma_{\theta_1}(R))$. Order doesn't matter.
    3.  *Commutativity of Joins*: $R \bowtie S = S \bowtie R$.
*   **Key Heuristic Rules for Optimization**:
    *   **Push Selection Down**: Apply `Select ($\sigma$)` operations as early as possible (move them down the query tree). This drastically reduces the number of tuples passed to expensive operations like joins.
    *   **Push Projection Down**: Apply `Project ($\pi$)` operations as early as possible to reduce the size (width) of the tuples.
    *   **Join Ordering**: If joining multiple tables, execute the most restrictive joins (those resulting in the fewest tuples) first. Replace Cartesian Products followed by selections with Join operations.

---

## ❓ Deep-Dive Exam Questions & Solutions

**Q1: Let relation $R(A, B, C)$ have 100 tuples and $S(C, D)$ have 200 tuples. What is the maximum number of tuples possible in $R \times S$ and $R \bowtie S$?**
**Solution**:
*   *Cartesian Product ($R \times S$)*: Combines every tuple of R with every tuple of S. Output size is ALWAYS $100 \times 200 = 20,000$ tuples.
*   *Natural Join ($R \bowtie S$)*: Joins on the common attribute 'C'. The maximum number of tuples occurs when all values of C in R match all values of C in S. If every tuple in R has $C=1$, and every tuple in S has $C=1$, then it acts like a cross product. Max possible is $100 \times 200 = 20,000$ tuples. (Minimum is 0, if there are no matching C values).

**Q2: Write the relational algebra expression for: "Find the names of all branches located in 'Brooklyn' that have assets greater than 5 million." Relations: `Branch(branch_name, branch_city, assets)`**
**Solution**:
We need to select the rows that meet the criteria, and then project the branch_name column.
$\pi_{\text{branch\_name}}(\sigma_{\text{branch\_city} = '\text{Brooklyn}' \land \text{assets} > 5000000}(\text{Branch}))$

**Q3: Describe the heuristic optimization process for query trees with an example.**
**Solution**:
Consider the query: Find names of employees working in the "IT" department.
*Initial Translation*: $\pi_{\text{Name}}(\sigma_{\text{DeptName} = '\text{IT}'} (\text{Employee} \times \text{Department}))$
*Heuristic Process*:
1.  **Replace Cartesian Product**: The product followed by a selection condition (assuming a hidden join condition like `Emp.DeptID = Dept.DeptID` exists in the WHERE clause) is replaced by an Equijoin.
2.  **Push Selection Down**: Instead of joining all employees with all departments and *then* filtering for 'IT', we apply $\sigma_{\text{DeptName} = '\text{IT}'}(\text{Department})$ FIRST. This filters the Department table down to just ONE row before the join!
3.  **Push Projection Down**: Discard unneeded columns (like DeptLocation) early on.
*Optimized Tree*: $\pi_{\text{Name}} (\text{Employee} \bowtie_{\text{Emp.DeptID} = \text{Dept.DeptID}} (\sigma_{\text{DeptName} = '\text{IT}'}(\text{Department})))$
This optimized plan processes drastically less data.

**Q4: Differentiate between Left Outer Join and Right Outer Join with an example.**
**Solution**: Let $T_1$ be (A, B) containing {(1, 'x'), (2, 'y')} and $T_2$ be (A, C) containing {(1, 'z'), (3, 'w')}.
*   $T_1$ Left Outer Join $T_2$: Keeps all rows from $T_1$. Result: {(1, 'x', 'z'), (2, 'y', NULL)}. The row with A=2 from $T_1$ is kept and padded with NULL for C.
*   $T_1$ Right Outer Join $T_2$: Keeps all rows from $T_2$. Result: {(1, 'x', 'z'), (3, NULL, 'w')}. The row with A=3 from $T_2$ is kept and padded with NULL for B.
