# **Course Handout (2025-26 EVEN SEMESTER)**

: DATABASE MANAGEMENT
Subject Name/Code Branch/Sem/Batch :
SYSTEMS-DBMS(CS2009)

CSE 4 SEM (A),CSE 4 SEM
(B),CSE 4 SEM (C),CSE 4 SEM
(D),CSE 4 SEM (E),CSE 4 SEM
(F)

: Bhagwat Prasad Chaudhury, Kasturi Dhal, SHREELA DASH, Pragyan Paramita Das,
Name of Faculty
Sharmistha Puhan, ASHOK KUMAR PANDA
Scope & Objective -:


The objective of the course is to understand the aspects of design, implementation, and operation of relational database systems,
transaction processing, concurrency control, recovery, and some advanced database concepts.


Pre-Requisite -:


Basic knowledge of data structures and algorithms is required.


Detailed Syllabus:










|Module#|CO|Topics|Hours|
|---|---|---|---|
|MODULE_1-CO1|CO1|Introduction: Basic concepts and definitions, three-schema<br>architecture, data independence, Concept of data models, types<br>of data models, database languages, integrity, database users,<br>Entity-Relationship model, Constraints & Keys, Extended Entity<br>Relationship model, Relational model, Mapping of E-R model to<br>relational schema, System structure of DBMS, Codd’s 12 Rules.|12|
|MODULE_2-CO2|CO2|Query Languages: Relational Algebra, basic operations, join<br>operations, grouping & aggregation, Relational Calculus; Query<br>processing and optimization: Evaluation of relational algebra<br>expressions, Heuristic-based Query optimization.|11|
|MODULE_3-CO3|CO3|Database Design: Functional dependencies, Armstrong axioms,<br>Attribute closure, Equivalence sets of FD, Minimal cover;<br>Normalization: Dependency & attribute preservation, lossless<br>join; Normal Forms: 1NF, 2NF, 3NF, BCNF, Testing for lossless<br>design, Multi-Valued Dependency (MVD), 4NF and 5NF.|11|
|MODULE_4-CO4|CO4|Transaction Processing: Basic concepts, ACID Properties,<br>Serializability, Concurrency Control Schemes – lock-based &<br>timestamp-based protocols, Deadlock handling, deadlock<br>prevention, detection and recovery; Database Recovery: types<br>of database failures, Recovery techniques - log-based recovery,<br>checkpoints, shadow paging.|12|
|MODULE_5-CO5|CO5|Storage Strategies: Storage Architecture, File and Record<br>Organization, Types of Indexes, B-Tree, B+ Tree, Index Files,<br>Hashing, Data Dictionary; Distributed databases: Homogeneous<br>vs. heterogeneous, Fragmentation & replication, Data<br>transparency; Introduction to NoSQL: Properties, Columnar<br>families, different NoSQL systems.|10|
|||Total|56 Hours|










|#|Topic|Module|Chapter|Course Coverage|No of Classes|
|---|---|---|---|---|---|
|1|Introduction to CO-PO mapping and course<br>handout|MODULE_1-CO1|1|FALSE|1|
|2|Introduction to Database Systems, Basic<br>concepts and definitions, Disadvantages of<br>File System|MODULE_1-CO1|1|TRUE|1|
|3|3-level Schema architecture, Database<br>Languages, Database Users, Role of DBA|MODULE_1-CO1|1|TRUE|1|
|4|Data Models: Entity Relationship Model,<br>Network and Object Oriented Data Models|MODULE_1-CO1|1|TRUE|1|


|5|Entity Relationship Model, Constraints<br>,Types of Keys|MODULE_1-CO1|2|TRUE|1|
|---|---|---|---|---|---|
|6|Weak Entity Set,Strong Entity Set,Symbols<br>used in E-R Diagram|MODULE_1-CO1|2|TRUE|1|
|7|Extended Entity Relationship Model:<br>Generalization, Specialization, Aggregation|MODULE_1-CO1|2|TRUE|1|
|8|Relational Model, Properties of Relational<br>Model|MODULE_1-CO1|4|TRUE|1|
|9|Types of Keys, Constraint of Relational<br>Model|MODULE_2-CO2|4|TRUE|1|
|10|Mapping of E-R model to Relational schema|MODULE_1-CO1|4|TRUE|1|
|11|System structure of DBMS|MODULE_1-CO1|4|TRUE|1|
|12|Query Language: Types of Query Language;<br>Relational Algebra Operation: Selection,<br>Projection|MODULE_2-CO2|5|TRUE|1|
|13|Cartesian Product,Set Operations, Rename|MODULE_2-CO2|5|TRUE|1|
|14|Join Operation: Theta Join, Natural Join,<br>Left, Right, Full Outer Join|MODULE_2-CO2|5|TRUE|1|
|15|Division, Insert, Delete, Update Operation|MODULE_2-CO2|5|TRUE|1|
|16|Tuple Relational Calculus, Domain<br>Relational Calculus|MODULE_2-CO2|5|TRUE|1|
|17|Query Processing and Optimization, Need of<br>Query Optimization|MODULE_2-CO2|5|TRUE|1|
|18|Steps of Query Processing, Query Tree,|MODULE_2-CO2|3|TRUE|1|
|19|Heuristic-based Query optimization|MODULE_2-CO2|5|TRUE|1|
|20|Examples of Optimization of SQL Query|MODULE_2-CO2|5|TRUE|1|
|21|Using Selectivity and Cost Estimates in<br>Query Optimization|MODULE_2-CO2|5|FALSE|1|
|22|Database Design, Informal Design Guide<br>Lines|MODULE_3-CO3|6|TRUE|1|
|23|Functional dependency, Inference Rules for<br>FDS|MODULE_3-CO3|6|TRUE|1|
|24|Equivalence of Sets of FDs|MODULE_3-CO3|6|TRUE|1|
|25|Minimal Sets of FDS|MODULE_3-CO3|6|TRUE|1|
|26|Normalization, Normal forms: 1NF, 2NF|MODULE_3-CO3|6|TRUE|1|
|27|Third Normal Form, BCNF|MODULE_3-CO3|6|TRUE|1|
|28|Loss-less Join, Dependency Preservation,<br>Attribute Preservation|MODULE_3-CO3|6|TRUE|1|
|29|Dependency & attribute preservation|MODULE_3-CO3|6|TRUE|1|
|30|Multivalue Dependency, Fourth Normal<br>Form|MODULE_3-CO3|6|TRUE|1|
|31|Join Dependency, Fifth Normal Form|MODULE_3-CO3|6|TRUE|1|
|32|Transaction Processing and Concurrency<br>Control: Transaction Concepts|MODULE_4-CO4|9|TRUE|1|
|33|Transaction State Diagram, ACID Properties<br>of Transaction|MODULE_4-CO4|9|TRUE|1|
|34|Serializability, Conflict Serializability|MODULE_4-CO4|9|TRUE|1|
|35|Testing of Conflict Serializability Using<br>Precedence Graph|MODULE_4-CO4|9|TRUE|1|
|36|View Serializability, Recoverablity|MODULE_4-CO4|9|TRUE|1|
|37|Concurrency Control Schemes,Need of<br>Concurrency Control|MODULE_4-CO4|10|TRUE|1|
|38|Locking, Types of Locking, DeadLock ,<br>Starvation|MODULE_4-CO4|10|TRUE|1|
|39|Dead Lock Handling : DeadLock Prevention<br>Schemes|MODULE_4-CO4|10|TRUE|1|
|40|Deadlock Detection and Recovery|MODULE_4-CO4|10|TRUE|1|
|41|Timestamp Based Protocol|MODULE_4-CO4|10|TRUE|1|
|42|Database Recovery System: Types of<br>Database Failures|MODULE_4-CO4|10|TRUE|1|
|43|Recovery techniques, Log Based Recovery,<br>Shadow Paging|MODULE_4-CO4|10|TRUE|1|
|44|File Organizations & Indexes|MODULE_5-CO5|11|TRUE|1|
|45|Ordered Indexes,Primary, Clustering Index|MODULE_5-CO5|11|TRUE|1|
|46|B-Tree, B+ Tree Index Files|MODULE_5-CO5|11|TRUE|1|


|47|Hashing|MODULE_5-CO5|11|TRUE|1|
|---|---|---|---|---|---|
|48|Distributed databases: Homogeneous vs.<br>heterogeneous|MODULE_5-CO5|12|TRUE|1|
|49|Fragmentation & Replication, Data<br>transparency|MODULE_5-CO5||FALSE|1|
|50|Introduction to NoSQL: Properties,<br>Columnar families,|MODULE_5-CO5|12|TRUE|1|
|51|Different NoSQL systems|MODULE_5-CO5||FALSE|1|
|52|Revision|MODULE_5-CO5||FALSE|1|


Total no. of classes : 52


Text Book

A. Silberschatz, H. F. Korth, and S. Sudarshan, Database System Concepts, 6th Ed., McGraw-Hill Education, 2013.,,,,
R. Elmasri and S. B. Navathe, Fundamentals of Database Systems, 7th Ed., Pearson Education, 2016.,,,,
P. J. Sadalage and M. Fowler, NoSQL Distilled, 1st Ed., Pearson Education, 2012.,,,,


Reference Book

R. Ramakrishnan and J. Gekhre, Database Management Systems, 3rd Ed., McGraw-Hill, 2003.,,,,
R. P. Mahapatra and G. Verma, Database Management Systems, 1st Ed., Khanna Publishing, 2013.,,,,
C. J. Date, Introduction to Database Systems, 8th Ed., Pearson Education, 2003.,,,,

Online Reference Material(s):


1. https://nptel.ac.in/courses/106104135/: by Dr. A. Bhattacharya, IIT Kanpur
2. https://nptel.ac.in/courses/106105175/: by Prof. P. P. Das et. al., IIT Kharagpur
3. https://cs145-fa18.github.io/: by Prof. S. Shivakumar
4. https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-830-database-systemsfall2010/lecture-notes/
5. https://docs.oracle.com/database/121/SQLRF/toc.htm

Course Outcome:

|CO1|Understand the components of DBMS and create E-R model for real world applications.|
|---|---|
|**CO2**|Construct queries using relational algebra and explain query processing & optimization.|
|**CO3**|Design relational databases and normalize the designs using different normalization techniques.|
|**CO4**|Resolve concurrency control issues and recover from database failures.|
|**CO5**|Visualize storage structures, indexing techniques and explore distributed & NoSQL databases.|



Program Outcomes Relevent to the Course:






|PO1|Engineering knowledge: Apply the knowledge of mathematics, science, engineering fundamentals,<br>and an engineering specialization to the solution of complex engineering problems|
|---|---|
|**PO2**|Problem analysis: Identify, formulate, review research literature, and analyze complex engineering<br>problems reaching substantiated conclusions using first principles of mathematics, natural<br>sciences, and engineering sciences.|
|**PO3**|Design/development of solutions: Design solutions for complex engineering problems and design<br>system components or processes that meet the specified needs with appropriate consideration for<br>the public health and safety, and the cultural, societal, and environmental considerations.|
|**PO4**|Conduct investigations of complex problems: Use research-based knowledge and research methods<br>including design of experiments, analysis and interpretation of data, and synthesis of the<br>information to provide valid conclusions.|
|**PO5**|Modern tool usage: Create, select, and apply appropriate techniques, resources, and modern<br>engineering and IT tools including prediction and modeling to complex engineering activities with<br>an understanding of the limitations.|
|**PO6**|The engineer and society: Apply reasoning informed by the contextual knowledge to assess<br>societal, health, safety, legal and cultural issues and the consequent responsibilities relevant to the<br>professional engineering practice.|


|PO7|Environment and sustainability: Understand the impact of the professional engineering solutions in<br>societal and environmental contexts, and demonstrate the knowledge of, and need for sustainable<br>development.|
|---|---|
|**PO8**|Ethics: Apply ethical principles and commit to professional ethics and responsibilities and norms of<br>the engineering practice.|
|**PO9**|Individual and team work: Function effectively as an individual, and as a member or leader in<br>diverse teams, and in multidisciplinary settings.|
|**PO10**|Communication: Communicate effectively on complex engineering activities with the engineering<br>community and with society at large, such as, being able to comprehend and write effective reports<br>and design documentation, make effective presentations, and give and receive clear instructions.|
|**PO11**|Project management and finance: Demonstrate knowledge and understanding of the engineering<br>and management principles and apply these to one’s own work, as a member and leader in a team,<br>to manage projects and in multidisciplinary environments.|
|**PO12**|Life-long learning: Recognize the need for, and have the preparation and ability to engage in<br>independent and life-long learning in the broadest context of technological change.|


Mapping of CO's to PO's: (1: Low, 2: Medium, 3: High)


|Col1|PO1|PO2|PO3|PO4|PO5|PO6|PO11|
|---|---|---|---|---|---|---|---|
|**CO1**|2|3|2|1||2|1|
|**CO2**|3|3|3|2|1|1|1|
|**CO3**|3|3|3|2|1|2|2|
|**CO4**|2|3|3|2|1|1|1|
|**CO5**|2|2|2|2|2|1|2|


