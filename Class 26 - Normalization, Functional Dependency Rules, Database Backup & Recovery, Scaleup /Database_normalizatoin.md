<img width="622" height="404" alt="image" src="https://github.com/user-attachments/assets/5f73f668-1e7d-4eab-a178-a07755ae08d1" />

# Functional Dependency in DBMS

## 1. Definition

**English Definition:**

A Functional Dependency is a relationship between two attributes (columns) in a database table where one attribute uniquely determines the value of another attribute.

**Simple English:**

If we know the value of one column, we can uniquely identify the value of another column.

**বাংলা অর্থ:**

একটি Column-এর Value জানা থাকলে অন্য একটি Column-এর Value uniquely identify করা গেলে তাকে Functional Dependency বলে।

## 2. Functional Dependency Notation

Functional Dependency is represented as:

<img width="389" height="209" alt="image" src="https://github.com/user-attachments/assets/7f3ecc11-9e0e-48cd-8557-1323a1dadb72" />

Where:

- **X:** Determinant (নির্ধারক Attribute)
- **Y:** Dependent Attribute (নির্ভরশীল Attribute)
- **→:** Functionally determines

It means X determines Y.

## 3. Example

Consider the following Student table:

| Student_ID | Student_Name | Department |
|---|---|---|
| 101 | Abdullah | CSE |
| 102 | Rahim | ICT |
| 103 | Karim | SWE |
| 104 | Hasan | CSE |

Here:

\[
Student\_ID \rightarrow Student\_Name
\]

\[
Student\_ID \rightarrow Department
\]

**Explanation:**

- If we know Student_ID = 101, we can uniquely identify Student_Name = Abdullah.
- If we know Student_ID = 101, we can uniquely identify Department = CSE.

Therefore, Student_ID functionally determines Student_Name and Department.

**Important:** Student_ID is the Determinant, while Student_Name and Department are Dependent Attributes.

## 4. Types of Functional Dependency

### 1. Trivial Functional Dependency

A Functional Dependency is trivial if the right-hand side (RHS) attributes are a subset of the left-hand side (LHS) attributes.

**Example:**
<img width="504" height="123" alt="image" src="https://github.com/user-attachments/assets/8c6bf00e-40f6-4112-8e1b-1406c4eb9b2d" />


### 2. Non-Trivial Functional Dependency

A Functional Dependency is non-trivial if the right-hand side attribute is not a subset of the left-hand side attributes.

**Example:**

<img width="485" height="125" alt="image" src="https://github.com/user-attachments/assets/875c6bff-840c-434e-b04a-19fd23dd31af" />


Here, Student_Name is not part of the left-hand side.

### 3. Full Functional Dependency

A Full Functional Dependency occurs when a non-key attribute depends on the entire composite key, not just a part of it.

**Example:**

Consider the following Student_Course table:

| Student_ID | Course_ID | Marks |
|---|---|---|
| 101 | C01 | 85 |
| 101 | C02 | 90 |
| 102 | C01 | 78 |

<img width="648" height="274" alt="image" src="https://github.com/user-attachments/assets/1eb0cca8-f12b-4548-a770-41819bc255ce" />

**Explanation:**

- Student_ID alone cannot determine Marks.
- Course_ID alone cannot determine Marks.
- Both Student_ID and Course_ID are required to determine Marks.

Therefore, Marks is fully functionally dependent on the entire composite key.

### 4. Partial Functional Dependency

A Partial Functional Dependency occurs when a non-key attribute depends on only a part of a composite candidate key, rather than the entire key.

**Example:**

<img width="514" height="210" alt="image" src="https://github.com/user-attachments/assets/82205a19-f670-441d-ac93-f822de8bda06" />


**Explanation:**

Student_Name depends only on Student_ID, which is a part of the composite key.

Therefore, Student_Name has Partial Functional Dependency.

### 5. Transitive Functional Dependency

A Transitive Functional Dependency occurs when one non-key attribute determines another non-key attribute through an intermediate attribute.
যখন একটি Attribute অন্য একটি Attribute-কে সরাসরি নির্ধারণ না করে, মাঝখানে অন্য একটি Attribute-এর মাধ্যমে পরোক্ষভাবে নির্ধারণ করে, তখন তাকে Transitive Functional Dependency বলে।
**Example:**

Consider the following Student table:

| Student_ID | Department_ID | Department_Name |
|---|---|---|
| 101 | D01 | Computer Science |
| 102 | D02 | Information Technology |

**Dependencies:**
<img width="461" height="387" alt="image" src="https://github.com/user-attachments/assets/22849696-099f-4ed4-a55f-02ebe4997c04" />


**Explanation:**

Student_ID indirectly determines Department_Name through Department_ID.

This is called Transitive Functional Dependency.

## 5. Why is Functional Dependency Important?

1. Helps identify Candidate Keys and Primary Keys.
2. Helps eliminate data redundancy.
3. Helps prevent insertion, deletion, and update anomalies.
4. Helps perform database normalization (1NF, 2NF, 3NF, BCNF).
# Inference Rules in DBMS

## 1. Definition

**English Definition:**

Inference Rules are logical rules used to derive new Functional Dependencies (FDs) from a given set of Functional Dependencies.

**Simple English:**

Inference Rules help us find new Functional Dependencies using already known Functional Dependencies.

**বাংলা অর্থ:**

Inference Rules হলো কিছু যৌক্তিক নিয়ম, যার সাহায্যে আগে থেকে জানা Functional Dependencies ব্যবহার করে নতুন Functional Dependencies নির্ণয় করা যায়।

---

## 2. Armstrong's Axioms

**Definition:**

Armstrong's Axioms are three fundamental inference rules used to derive Functional Dependencies in DBMS.

There are three basic rules:

### 1. Reflexivity Rule

**Rule:**

If `Y ⊆ X`, then:

```text
X → Y
```

**Explanation:**

A set of attributes always determines its own subset.

**Example:**

```text
(StudentID, StudentName) → StudentID
```

**বাংলা অর্থ:**

কোনো Attribute Set তার নিজের যেকোনো Subset-কে determine করতে পারে।

### 2. Augmentation Rule

**Rule:**

If:

```text
X → Y
```

Then:

```text
XZ → YZ
```

**Explanation:**

If X determines Y, adding the same attribute Z to both sides preserves the Functional Dependency.

**Example:**

Given:

```text
StudentID → StudentName
```

Then:

```text
(StudentID, CourseID) → (StudentName, CourseID)
```

**বাংলা অর্থ:**

কোনো Functional Dependency-এর উভয় পাশে একই Attribute যোগ করলে Functional Dependency বজায় থাকে।

### 3. Transitivity Rule

**Rule:**

If:

```text
X → Y
Y → Z
```

Then:

```text
X → Z
```

**Explanation:**

If X determines Y, and Y determines Z, then X also determines Z.

**Example:**

Given:

```text
StudentID → DepartmentID
DepartmentID → DepartmentName
```

Therefore:

```text
StudentID → DepartmentName
```

**বাংলা অর্থ:**

X যদি Y-কে determine করে এবং Y যদি Z-কে determine করে, তাহলে X অবশ্যই Z-কে determine করবে।

---

## 3. Additional Inference Rules

The following rules can be derived from Armstrong's Axioms.

### 4. Union Rule (Additivity)

**Rule:**

If:

```text
X → Y
X → Z
```

Then:

```text
X → YZ
```

**Example:**

Given:

```text
StudentID → StudentName
StudentID → DepartmentID
```

Therefore:

```text
StudentID → StudentName, DepartmentID
```

**বাংলা অর্থ:**

একই Attribute যদি দুটি আলাদা Attribute Set-কে determine করে, তাহলে তারা একসঙ্গে যুক্ত হলেও determine করতে পারবে।

### 5. Decomposition Rule (Projectivity)

**Rule:**

If:

```text
X → YZ
```

Then:

```text
X → Y
X → Z
```

**Example:**

Given:

```text
StudentID → StudentName, DepartmentID
```

Therefore:

```text
StudentID → StudentName
StudentID → DepartmentID
```

**বাংলা অর্থ:**

একটি Functional Dependency-এর Right Hand Side-এ একাধিক Attribute থাকলে সেগুলোকে আলাদা Functional Dependency-তে ভাগ করা যায়।

### 6. Pseudo-Transitivity Rule

**Rule:**

If:

```text
X → Y
WY → Z
```

Then:

```text
WX → Z
```

**Example:**

Given:

```text
StudentID → DepartmentID
(DepartmentID, CourseID) → InstructorName
```

Therefore:

```text
(StudentID, CourseID) → InstructorName
```

**বাংলা অর্থ:**

একটি Functional Dependency এবং অন্য একটি Dependency-এর মাধ্যমে অতিরিক্ত Attribute যুক্ত করে নতুন Dependency নির্ণয় করাকে Pseudo-Transitivity বলে।

---

<img width="457" height="202" alt="image" src="https://github.com/user-attachments/assets/c0140b6a-f6ad-4cbc-95be-b38ed78900c5" />


---

## 5. Important Exam Notes

1. Armstrong's Axioms consist of only three basic rules:
   - Reflexivity
   - Augmentation
   - Transitivity

2. Union, Decomposition, and Pseudo-Transitivity are derived rules.

3. Armstrong's Axioms are **Sound and Complete**.
   - **Sound:** They derive only valid Functional Dependencies.
   - **Complete:** They can derive all Functional Dependencies logically implied by a given set of FDs.

4. Inference Rules are used in:
   - Functional Dependency analysis.
   - Attribute Closure calculation.
   - Candidate Key identification.
   - Database Normalization.

---
# Attribute Closure in DBMS

## 1. Definition

**English Definition:**

Attribute Closure is the set of all attributes that can be functionally determined by a given attribute or a set of attributes using a given set of Functional Dependencies (FDs).

**Simple English:**

Attribute Closure helps us find all attributes that can be determined from a particular attribute or attribute set.

**বাংলা অর্থ:**

কোনো নির্দিষ্ট Attribute বা Attribute Set থেকে প্রদত্ত Functional Dependencies ব্যবহার করে যেসব Attribute নির্ণয় করা যায়, তাদের সমষ্টিকে Attribute Closure বলে।

**Notation:**

```text
X⁺
```

Here, `X⁺` represents the closure of attribute set X.

---

## 2. Why Do We Need Attribute Closure?

Attribute Closure is used to:

1. Identify Candidate Keys.
2. Identify Super Keys.
3. Check Functional Dependencies.
4. Find all attributes determined by a given attribute set.
5. Analyze Database Normalization.

---

## 3. Steps to Calculate Attribute Closure

Follow these steps:

1. Initialize the closure with the given attribute set.
2. Check all given Functional Dependencies.
3. If the Left-Hand Side (LHS) of an FD is available in the closure, add its Right-Hand Side (RHS).
4. Repeat the process until no new attributes can be added.
5. The final set is the Attribute Closure.

**বাংলা ব্যাখ্যা:**

1. প্রথমে প্রদত্ত Attribute দিয়ে Closure শুরু করতে হবে।
2. সব Functional Dependencies পরীক্ষা করতে হবে।
3. কোনো FD-এর LHS-এর সব Attribute Closure-এ থাকলে RHS-এর Attribute যোগ করতে হবে।
4. নতুন Attribute যোগ হওয়া বন্ধ না হওয়া পর্যন্ত প্রক্রিয়াটি চালিয়ে যেতে হবে।
5. শেষে যে Attribute Set পাওয়া যাবে, সেটিই Attribute Closure।

---

<img width="1097" height="727" alt="image" src="https://github.com/user-attachments/assets/73b260f8-1116-4668-a46c-e6acaeab94f8" />
<img width="1231" height="602" alt="image" src="https://github.com/user-attachments/assets/585e9ae4-91a5-4434-a487-5ed99e297ba4" />
<img width="1128" height="588" alt="image" src="https://github.com/user-attachments/assets/cb379945-e484-4a5a-a57d-9faf0aaa44f5" />
<img width="556" height="359" alt="image" src="https://github.com/user-attachments/assets/ac88fa76-20b0-436c-8c12-5bab7b40324c" />

## 4. Example 1: Calculate A⁺

Given Relation:

```text
R(A, B, C, D, E)
```

Functional Dependencies:

```text
A → B
B → C
AC → D
D → E
```

**Question:** Find A⁺.

### Step 1: Initialize

```text
A⁺ = {A}
```

### Step 2: Apply A → B

Since A is available, add B.

```text
A⁺ = {A, B}
```

### Step 3: Apply B → C

Since B is available, add C.

```text
A⁺ = {A, B, C}
```

### Step 4: Apply AC → D

Since both A and C are available, add D.

```text
A⁺ = {A, B, C, D}
```

### Step 5: Apply D → E

Since D is available, add E.

```text
A⁺ = {A, B, C, D, E}
```

**Final Answer:**

```text
A⁺ = {A, B, C, D, E}
```

**Conclusion:**

A⁺ contains all attributes of relation R.

Therefore, A is a Super Key.

Since A is a single attribute, it has no proper non-empty subset. Therefore, A is also a Candidate Key.

---

## 5. Example 2: Calculate AB⁺

Given Relation:

```text
R(A, B, C, D, E)
```

Functional Dependencies:

```text
A → C
B → D
CD → E
```

**Question:** Find AB⁺.

### Step 1: Initialize

```text
AB⁺ = {A, B}
```

### Step 2: Apply A → C

```text
AB⁺ = {A, B, C}
```

### Step 3: Apply B → D

```text
AB⁺ = {A, B, C, D}
```

### Step 4: Apply CD → E

Since both C and D are available, add E.

```text
AB⁺ = {A, B, C, D, E}
```

**Final Answer:**

```text
AB⁺ = {A, B, C, D, E}
```

Therefore, AB is a Super Key.

### Check Candidate Key

Check the proper subsets of AB:

```text
A⁺ = {A, C}

B⁺ = {B, D}
```

Neither A nor B alone determines all attributes.

Therefore, AB is a Candidate Key.

---

## 6. Attribute Closure vs Candidate Key vs Super Key

| Concept | Meaning |
|---|---|
| Attribute Closure | Finds all attributes determined by an attribute set. |
| Super Key | An attribute set that determines all attributes of a relation. |
| Candidate Key | A minimal Super Key. |

**Important Rules:**

- If X⁺ contains all attributes of R, X is a Super Key.
- If X is a minimal Super Key, X is a Candidate Key.
- Every Candidate Key is a Super Key.
- Every Super Key is not necessarily a Candidate Key.

---

## 7. Important Exam Notes

| Topic | Key Point |
|---|---|
| Notation | X⁺ |
| Input | Attribute Set + Functional Dependencies |
| Output | Set of functionally determined attributes |
| Main use | Finding Candidate Keys |
| Super Key condition | X⁺ = All attributes of R |
| Candidate Key condition | Minimal Super Key |

---

## 8. Practice Questions

Given:

```text
R(A, B, C, D, E)

A → B
B → C
C → D
D → E
```

Find:

1. A⁺
2. B⁺
3. AB⁺
4. Candidate Key of R.

### Solution

```text
A⁺ = {A, B, C, D, E}

B⁺ = {B, C, D, E}

AB⁺ = {A, B, C, D, E}
```

**Candidate Key = A**

Because A⁺ contains all attributes of R, and A is minimal.

---

# Decomposition Method in DBMS

## 1. Definition

**English Definition:**

Decomposition is the process of dividing a large database relation (table) into two or more smaller relations (tables) to reduce data redundancy, eliminate database anomalies, and maintain data consistency.

**বাংলা অর্থ:**

Decomposition হলো একটি বড় Database Table-কে একাধিক ছোট Table-এ বিভক্ত করার প্রক্রিয়া, যাতে Data Redundancy কমানো যায়, Database Anomalies দূর করা যায় এবং Data Consistency বজায় থাকে।

**Simple English:**

Breaking a large table into smaller tables is called Decomposition.
<img width="697" height="382" alt="image" src="https://github.com/user-attachments/assets/8cbafdd0-c378-4139-a9b5-7fda92e02b61" />

## 2. Why is Decomposition Needed?

The main purposes of decomposition are:

1. **Reduce Data Redundancy:** Avoid storing the same data repeatedly.
2. **Avoid Update Anomaly:** Prevent problems when updating duplicate data.
3. **Avoid Insertion Anomaly:** Allow inserting data without requiring unrelated information.
4. **Avoid Deletion Anomaly:** Prevent accidental loss of important information.
5. **Improve Database Design:** Make database tables more organized.

## 3. Example of Decomposition

Suppose we have the following Student table:

### Before Decomposition

| Student_ID | Student_Name | Dept_ID | Dept_Name |
|---|---|---|---|
| 101 | Mamun | D01 | CSE |
| 102 | Rahim | D01 | CSE |
| 103 | Karim | D02 | ICT |
| 104 | Hasan | D02 | ICT |

**Problem:** Dept_Name is repeated multiple times, causing data redundancy.

### After Decomposition

We divide the original table into two smaller tables.

**Student Table**

| Student_ID | Student_Name | Dept_ID |
|---|---|---|
| 101 | Mamun | D01 |
| 102 | Rahim | D01 |
| 103 | Karim | D02 |
| 104 | Hasan | D02 |

**Department Table**

| Dept_ID | Dept_Name |
|---|---|
| D01 | CSE |
| D02 | ICT |

Here:
- `Student_ID` is the Primary Key of the Student table.
- `Dept_ID` is the Primary Key of the Department table.
- `Dept_ID` in the Student table is a Foreign Key.

### Decomposition Process

```text
           Original Table
                 |
                 |
            Decomposition
                 |
          -----------------
          |               |
     Student Table   Department Table
          |               |
     Student_ID        Dept_ID
     Student_Name      Dept_Name
     Dept_ID
```

## 4. Types / Properties of Decomposition

Two important properties of decomposition are:

### A. Lossless Join Decomposition

**English Definition:**

A decomposition is called Lossless Join Decomposition if we can reconstruct the original relation by joining the decomposed relations without losing any information or generating extra (spurious) tuples.

**বাংলা অর্থ:**

একটি Table-কে একাধিক ছোট Table-এ ভাগ করার পর JOIN করে যদি আগের Original Table-টি সম্পূর্ণভাবে ফিরে পাওয়া যায় এবং কোনো অতিরিক্ত বা ভুল Record তৈরি না হয়, তাহলে তাকে Lossless Join Decomposition বলে।

**Example:**

We can join the Student and Department tables using `Dept_ID` to reconstruct the original table.

```sql
SELECT
    S.Student_ID,
    S.Student_Name,
    S.Dept_ID,
    D.Dept_Name
FROM Student S
JOIN Department D
    ON S.Dept_ID = D.Dept_ID;
```

**Characteristics:**
- No information is lost.
- No spurious tuples are generated.
- Original relation can be reconstructed correctly.

### B. Lossy Join Decomposition

**English Definition:**

A decomposition is called Lossy Join Decomposition if joining the decomposed relations does not produce exactly the original relation. It may generate spurious tuples or lose information.

**বাংলা অর্থ:**

Decomposition করার পর ছোট Table-গুলো JOIN করলে যদি Original Table-এর সঠিক তথ্য পাওয়া না যায় অথবা অতিরিক্ত ভুল Record তৈরি হয়, তাহলে তাকে Lossy Join Decomposition বলে।

**Characteristics:**
- Original relation cannot be reconstructed exactly.
- May generate spurious tuples.
- May result in incorrect information.

## 5. Lossless vs Lossy Decomposition

| Lossless Decomposition | Lossy Decomposition |
|---|---|
| No information is lost. | Information may be lost. |
| No spurious tuples are generated. | May generate spurious tuples. |
| Original relation can be reconstructed correctly. | Original relation cannot be reconstructed exactly. |
| It is a desirable property. | It is an undesirable property. |

## 6. Condition for Lossless Join Decomposition

Suppose a relation `R` is decomposed into two relations `R1` and `R2`.

The binary decomposition is lossless if:

**Condition:**

```text
(R1 ∩ R2) → R1

OR

(R1 ∩ R2) → R2
```

In other words:

The common attributes between R1 and R2 must functionally determine all attributes of at least one of the decomposed relations.

**Simple English:**

The common attribute must be a Super Key (or contain a Candidate Key) of at least one decomposed relation.

**বাংলা অর্থ:**

দুটি Decomposed Table-এর Common Attribute দিয়ে যদি অন্তত একটি Table-এর সম্পূর্ণ Record uniquely identify করা যায়, তাহলে Decomposition Lossless হবে।

## 7. Dependency Preservation

**English Definition:**

A decomposition is called Dependency Preserving if all functional dependencies of the original relation can be enforced without joining the decomposed relations.

**বাংলা অর্থ:**

Original Table-এর Functional Dependencies যদি ছোট ছোট Table-এর মধ্যেই আলাদাভাবে যাচাই ও বজায় রাখা যায় এবং JOIN করার প্রয়োজন না হয়, তাহলে তাকে Dependency Preservation বলে।

**Important Points:**
- Functional dependencies should be preserved.
- No need to join tables to check the dependencies.
- Helps maintain database consistency.

## 8. Properties of Good Decomposition

A good decomposition should ideally satisfy:

1. **Lossless Join Property:** The original relation can be reconstructed without losing information or generating spurious tuples.
2. **Dependency Preservation:** All functional dependencies can be maintained without joining tables.
# Normalization in DBMS

## 1. Definition

**English Definition:**

Normalization is the process of organizing data in a database into multiple related tables to reduce data redundancy, eliminate database anomalies, and improve data integrity.

**বাংলা অর্থ:**

Normalization হলো Database-এর Data-কে সুশৃঙ্খলভাবে একাধিক Related Table-এ সাজানোর প্রক্রিয়া, যার মাধ্যমে Data Redundancy কমানো, Database Anomalies দূর করা এবং Data Integrity বজায় রাখা হয়।

**Simple English:**

Normalization means organizing database tables to reduce duplicate data and avoid anomalies.

---

## 2. Why is Normalization Needed?

The main purposes of normalization are:

1. **Reduce Data Redundancy:** Avoid storing the same data repeatedly.
2. **Avoid Insertion Anomaly:** Prevent problems when inserting new records.
3. **Avoid Update Anomaly:** Prevent inconsistent data during updates.
4. **Avoid Deletion Anomaly:** Prevent accidental loss of important information.
5. **Improve Data Integrity:** Maintain accurate and consistent data.
6. **Better Database Design:** Organize data into properly structured tables.

---

## 3. Database Anomalies

There are three main types of database anomalies.

### A. Insertion Anomaly

**Definition:**

An insertion anomaly occurs when we cannot insert data into a table without adding some unrelated information.

**বাংলা অর্থ:**

প্রয়োজনীয় তথ্য Insert করতে গেলে যদি অপ্রয়োজনীয় অন্য তথ্য দিতে হয়, তাহলে তাকে Insertion Anomaly বলে।

### B. Update Anomaly

**Definition:**

An update anomaly occurs when the same data is stored in multiple rows and updating one row without updating the others causes inconsistency.

**বাংলা অর্থ:**

একই তথ্য একাধিক Row-তে থাকলে একটি Row Update করার পর অন্যগুলো Update না করলে Data Inconsistency তৈরি হয়। একে Update Anomaly বলে।

### C. Deletion Anomaly

**Definition:**

A deletion anomaly occurs when deleting one record unintentionally removes other important information.

**বাংলা অর্থ:**

একটি Record Delete করার কারণে অন্য গুরুত্বপূর্ণ তথ্যও হারিয়ে গেলে তাকে Deletion Anomaly বলে।

---

## 4. Types of Normalization (Normal Forms)

There are several Normal Forms in DBMS:

1. First Normal Form (1NF)
2. Second Normal Form (2NF)
3. Third Normal Form (3NF)
4. Boyce-Codd Normal Form (BCNF)
5. Fourth Normal Form (4NF)
6. Fifth Normal Form (5NF)

---

## 5. First Normal Form (1NF)

**English Definition:**

A relation is in First Normal Form (1NF) if every attribute contains only atomic (indivisible) values and there are no repeating groups or multivalued attributes.

**বাংলা অর্থ:**

একটি Table-এর প্রতিটি Column-এ যদি শুধুমাত্র Atomic বা একক Value থাকে এবং কোনো Repeating Group বা Multiple Value না থাকে, তাহলে Table-টি 1NF-এ আছে।

**Example:**

Before 1NF:

| Student_ID | Student_Name | Phone |
|---|---|---|
| 101 | Mamun | 01711, 01822 |
| 102 | Rahim | 01933 |

Here, the Phone column contains multiple values in one cell. So, it violates 1NF.

After 1NF:

| Student_ID | Student_Name | Phone |
|---|---|---|
| 101 | Mamun | 01711 |
| 101 | Mamun | 01822 |
| 102 | Rahim | 01933 |

**Remember:**

`1NF = Atomic Values + No Repeating Groups`

---

## 6. Second Normal Form (2NF)

**English Definition:**

A relation is in Second Normal Form (2NF) if it is already in 1NF and every non-prime attribute is fully functionally dependent on every candidate key. In other words, there must be no partial dependency.

**বাংলা অর্থ:**

একটি Table প্রথমে 1NF-এ থাকতে হবে এবং প্রতিটি Non-prime Attribute সম্পূর্ণ Candidate Key-এর উপর নির্ভরশীল হতে হবে। অর্থাৎ, কোনো Partial Dependency থাকা যাবে না।

### What is Partial Dependency?

**Definition:**

When a non-prime attribute depends on only a part of a composite candidate key instead of the whole key, it is called Partial Dependency.

**বাংলা অর্থ:**

Composite Candidate Key-এর সম্পূর্ণ অংশের পরিবর্তে শুধুমাত্র একটি অংশের উপর কোনো Non-prime Attribute নির্ভর করলে তাকে Partial Dependency বলে।

### Example

Consider the following table:

| Student_ID | Course_ID | Student_Name | Course_Name |
|---|---|---|---|
| 101 | C01 | Mamun | DBMS |
| 101 | C02 | Mamun | Java |
| 102 | C01 | Rahim | DBMS |

**Composite Primary Key:**

`(Student_ID, Course_ID)`

**Functional Dependencies:**

```text
Student_ID → Student_Name

Course_ID → Course_Name

(Student_ID, Course_ID) → Student_Name, Course_Name
```

Here:

- Student_Name depends only on Student_ID.
- Course_Name depends only on Course_ID.

Therefore, partial dependency exists and the table violates 2NF.

### After 2NF Decomposition

**Student Table**

| Student_ID | Student_Name |
|---|---|
| 101 | Mamun |
| 102 | Rahim |

**Course Table**

| Course_ID | Course_Name |
|---|---|
| C01 | DBMS |
| C02 | Java |

**Enrollment Table**

| Student_ID | Course_ID |
|---|---|
| 101 | C01 |
| 101 | C02 |
| 102 | C01 |

**Remember:**

`2NF = 1NF + No Partial Dependency`

**Important:** Partial dependency can occur only when a candidate key is composite.

---

## 7. Third Normal Form (3NF)

**English Definition:**

A relation is in Third Normal Form (3NF) if it is already in 2NF and has no transitive dependency of non-prime attributes on candidate keys.

**Formal Definition:**

For every non-trivial functional dependency X → A, at least one of the following must hold:

1. X is a Super Key.
2. A is a Prime Attribute.

**বাংলা অর্থ:**

একটি Table 2NF-এ থাকতে হবে এবং Candidate Key-এর মাধ্যমে Non-prime Attribute-এর উপর অন্য Non-prime Attribute-এর Transitive Dependency থাকা যাবে না।

### What is Transitive Dependency?

**Definition:**

When a non-key attribute depends on another non-key attribute instead of directly depending on the candidate key, it is called Transitive Dependency.

**বাংলা অর্থ:**

যখন একটি Non-key Attribute সরাসরি Candidate Key-এর উপর নির্ভর না করে অন্য একটি Non-key Attribute-এর উপর নির্ভর করে, তখন তাকে Transitive Dependency বলে।

### Example

| Student_ID | Student_Name | Dept_ID | Dept_Name |
|---|---|---|---|
| 101 | Mamun | D01 | CSE |
| 102 | Rahim | D02 | ICT |
| 103 | Karim | D01 | CSE |

**Functional Dependencies:**

```text
Student_ID → Student_Name, Dept_ID

Dept_ID → Dept_Name
```

Therefore:

```text
Student_ID → Dept_ID → Dept_Name
```

Here, Dept_Name depends on Student_ID through Dept_ID.

So, transitive dependency exists.

### After 3NF Decomposition

**Student Table**

| Student_ID | Student_Name | Dept_ID |
|---|---|---|
| 101 | Mamun | D01 |
| 102 | Rahim | D02 |
| 103 | Karim | D01 |

**Department Table**

| Dept_ID | Dept_Name |
|---|---|
| D01 | CSE |
| D02 | ICT |

**Remember:**

`3NF = 2NF + No Transitive Dependency of Non-prime Attributes`

---

## 8. Boyce-Codd Normal Form (BCNF)

**English Definition:**

A relation is in Boyce-Codd Normal Form (BCNF) if for every non-trivial functional dependency X → Y, X must be a Super Key.

**বাংলা অর্থ:**

একটি Table-এর প্রতিটি Non-trivial Functional Dependency-এর ক্ষেত্রে Determinant (X) অবশ্যই Super Key হতে হবে।

**Condition:**

```text
For every non-trivial FD:

X → Y

X must be a Super Key.
```
# BCNF (Boyce-Codd Normal Form) in DBMS

## 1. Definition

**English Definition:**

Boyce-Codd Normal Form (BCNF) is a higher level of database normalization in which, for every non-trivial Functional Dependency, the determinant must be a Super Key.

**Simple English:**

Every determinant must be a Super Key.

**বাংলা অর্থ:**

একটি Relation-এর প্রতিটি Non-Trivial Functional Dependency-এর ক্ষেত্রে Left-Hand Side (LHS) অবশ্যই একটি Super Key হতে হবে।

## 2. BCNF Condition

For every Functional Dependency:

<img width="644" height="335" alt="image" src="https://github.com/user-attachments/assets/c852f409-b5c5-4f7b-948b-122cb0013be2" />


Where:

- **X:** Determinant (নির্ধারক Attribute)
- **Y:** Dependent Attribute (নির্ভরশীল Attribute)
- **Super Key:** An attribute or combination of attributes that uniquely identifies each row.
- **Non-Trivial FD:** A Functional Dependency where RHS is not a subset of LHS.

**Important:** Every determinant of a non-trivial Functional Dependency must be a Super Key.

## 3. Example: Relation NOT in BCNF

Consider the following Student_Course_Instructor table:

| Student | Course | Instructor |
|---|---|---|
| Abdullah | DBMS | Rahim |
| Karim | DBMS | Rahim |
| Hasan | DBMS | Rahim |
| Mamun | Java | Karim |

### Given Conditions

1. A student can enroll in multiple courses.
2. Each course has one instructor.
3. Each instructor teaches only one course.
4. One instructor can teach multiple students.

### Step 1: Identify Functional Dependencies

<img width="675" height="230" alt="image" src="https://github.com/user-attachments/assets/95c41866-deb5-4399-8432-2fbf6cb68e7a" />



### Step 2: Find Candidate Key

The combination of Student and Course uniquely identifies each row.
<img width="722" height="615" alt="image" src="https://github.com/user-attachments/assets/03c26d2b-6844-443f-9a1c-76dd8f14f3f8" />


### Step 3: Check BCNF Condition

Consider:

\[
Instructor \rightarrow Course
\]

- LHS = Instructor
- RHS = Course

Can Instructor uniquely identify every row?

**No!** Because one instructor can teach multiple students.

Therefore:

- Instructor is NOT a Super Key.
- Instructor → Course violates BCNF.

**Conclusion:** The original relation is NOT in BCNF.

## 4. BCNF Decomposition

**Main Rule:**

If a Functional Dependency violates BCNF:



**Simple Explanation:**

1. Create the first table using the determinant and dependent attributes.
2. Create the second table by removing the dependent attributes from the original table while keeping the determinant.

### Step 1: Identify the Violating Dependency

\[
Instructor \rightarrow Course
\]

Instructor is not a Super Key.

### Step 2: Create Table 1 (Instructor_Course)

Take Instructor and Course.

| Instructor (PK) | Course |
|---|---|
| Rahim | DBMS |
| Karim | Java |

Functional Dependency:

\[
Instructor \rightarrow Course
\]

Here, Instructor uniquely identifies each row.

Therefore, this table satisfies BCNF.

### Step 3: Create Table 2 (Student_Instructor)

Remove Course from the original table and keep Student and Instructor.

| Student (PK) | Instructor (PK) |
|---|---|
| Abdullah | Rahim |
| Karim | Rahim |
| Hasan | Rahim |
| Mamun | Karim |

Candidate Key:

\[
(Student, Instructor)
\]

Both attributes together uniquely identify each row.

Therefore, this table also satisfies BCNF.


Both relations satisfy BCNF.

## 5. Lossless Decomposition

A decomposition is lossless if we can reconstruct the original relation without losing information or generating incorrect extra rows.

In this example, we can reconstruct the original table by joining both tables using Instructor.

```sql
SELECT
    SI.Student,
    IC.Course,
    SI.Instructor
FROM Student_Instructor SI
JOIN Instructor_Course IC
    ON SI.Instructor = IC.Instructor;
```

The decomposition is lossless because the common attribute Instructor is a key of Instructor_Course.

## 6. Difference Between 3NF and BCNF

| 3NF | BCNF |
|---|---|
| Less strict than BCNF. | Stricter than 3NF. |
| Allows certain dependencies where RHS is a Prime Attribute. | Every determinant of a non-trivial FD must be a Super Key. |
| Removes transitive dependency of non-prime attributes on candidate keys. | Eliminates BCNF violations caused by non-super-key determinants. |

**Important:**

Every BCNF relation is in 3NF, but every 3NF relation is not necessarily in BCNF.

\[
BCNF \Rightarrow 3NF
\]

\[
3NF \nRightarrow BCNF
\]

## 7. Normalization Hierarchy

| Normal Form | Main Condition |
|---|---|
| 1NF | Atomic values; no repeating groups. |
| 2NF | 1NF + No partial dependency of non-prime attributes. |
| 3NF | 2NF + No transitive dependency of non-prime attributes on candidate keys. |
| BCNF | Every determinant of a non-trivial FD must be a Super Key. |

## 8. Why is BCNF Important?

1. Reduces data redundancy.
2. Helps prevent insertion, deletion, and update anomalies.
3. Removes certain functional dependency-based anomalies that may remain in 3NF.
4. Improves database design and data consistency.



## 11. Comparison of Normal Forms

| Normal Form | Main Condition |
|---|---|
| 1NF | Atomic Values |
| 2NF | No Partial Dependency |
| 3NF | No Transitive Dependency of Non-prime Attributes |
| BCNF | Every Determinant Must Be a Super Key |
| 4NF | No Improper Multivalued Dependency |
| 5NF | No Improper Join Dependency |

---

## 12. Normalization Hierarchy

```text
       UNNORMALIZED TABLE
                |
                v
               1NF
         (Atomic Values)
                |
                v
               2NF
      (No Partial Dependency)
                |
                v
               3NF
     (No Transitive Dependency
      of Non-prime Attributes)
                |
                v
              BCNF
    (Every Determinant is
         a Super Key)
                |
                v
               4NF
    (Multivalued Dependency)
                |
                v
               5NF
       (Join Dependency)
```

---
<img width="1010" height="496" alt="image" src="https://github.com/user-attachments/assets/472a3ebb-0304-4428-8ce6-e047902d00bd" />
# Database Failure in DBMS

## 1. Definition

**Database Failure** occurs when a database system cannot perform its normal operations due to unexpected problems or errors.

**বাংলা অর্থ:** কোনো কারণে Database System স্বাভাবিকভাবে কাজ করতে না পারলে তাকে Database Failure বলে।

## 2. Types of Database Failure

According to the lecture, Database Failure is divided into three main types:

### 1. Transaction Failure

**Definition:** When a transaction cannot complete successfully due to an error or unexpected problem, it is called Transaction Failure.

**Reasons:**
- Logical error
- Invalid input
- Insufficient balance
- Deadlock
- Constraint violation

**Example:**

Suppose Account A has Tk. 500. A user tries to withdraw Tk. 1,000. The transaction fails because of insufficient balance.

**বাংলা ব্যাখ্যা:** কোনো Transaction সফলভাবে সম্পন্ন হতে না পারলে তাকে Transaction Failure বলে।

### 2. System Crash

**Definition:** When the entire database system suddenly stops working due to hardware or software problems, it is called System Crash.

**Reasons:**
- Power failure
- Operating system crash
- Hardware malfunction
- Unexpected server shutdown

**Example:**

While transferring money, suddenly the electricity goes off and the database server shuts down.

**বাংলা ব্যাখ্যা:** বিদ্যুৎ চলে যাওয়া বা System-এর সমস্যার কারণে Database Server হঠাৎ বন্ধ হয়ে যাওয়াকে System Crash বলে।

### 3. Data Transfer Failure

**Definition:** When data cannot be transferred successfully from one system to another due to communication problems, it is called Data Transfer Failure.

**Reasons:**
- Network failure
- Connection lost
- Communication error
- Network timeout

**Example:**

A customer transfers money from Bank A to Bank B. Due to a network failure, the transaction information does not reach Bank B successfully.

**বাংলা ব্যাখ্যা:** Network বা Communication সমস্যার কারণে এক System থেকে অন্য System-এ Data সঠিকভাবে Transfer না হলে তাকে Data Transfer Failure বলে।

## 3. Difference Between Three Types

| Type | Main Reason | Example |
|---|---|---|
| Transaction Failure | Transaction error | Deadlock |
| System Crash | System stops working | Power failure |
| Data Transfer Failure | Communication problem | Network failure |

# Database Recovery and Backup in DBMS

## 1. Database Recovery

### Definition (English)

Database Recovery is the process of restoring a database to a correct and consistent state after a failure.

**বাংলা অর্থ:**

Database Failure হওয়ার পর Database-কে আগের সঠিক ও Consistent অবস্থায় ফিরিয়ে আনার প্রক্রিয়াকে Database Recovery বলে।

### Example

Suppose a bank transfers Tk. 1,000 from Account A to Account B.

1. Tk. 1,000 is deducted from Account A.
2. Before adding Tk. 1,000 to Account B, the server crashes.
3. Database Recovery ensures that the database returns to a consistent state.

---

## 2. Database Backup

### Definition (English)

Database Backup is the process of creating a copy of database data so that it can be restored if the original database is lost or damaged.

**বাংলা অর্থ:**

Database-এর Data হারিয়ে গেলে বা নষ্ট হয়ে গেলে পুনরুদ্ধার করার জন্য Data-এর অতিরিক্ত Copy তৈরি করে রাখাকে Database Backup বলে।

**Example:**

A bank takes a daily backup of its database to protect customer information.

### Types of Database Backup

### 1. Full Backup

**Definition:** A Full Backup creates a complete copy of the entire database.

**বাংলা:** সম্পূর্ণ Database-এর সব Data-এর Copy তৈরি করাকে Full Backup বলে।

**Example:**

Monday: Backup of the entire database.

### 2. Incremental Backup

**Definition:** Incremental Backup stores only the data changed since the most recent backup (full or incremental).

**বাংলা:** সর্বশেষ Full অথবা Incremental Backup-এর পর যেসব Data পরিবর্তন হয়েছে, শুধু সেগুলোর Backup নেওয়াকে Incremental Backup বলে।

**Example:**

- Sunday: Full Backup
- Monday: Changes on Monday
- Tuesday: Only Tuesday's changes since Monday's backup

### 3. Differential Backup

**Definition:** Differential Backup stores all data changes made since the last Full Backup.

**বাংলা:** সর্বশেষ Full Backup-এর পর থেকে যত Data পরিবর্তন হয়েছে, সবগুলোর Backup নেওয়াকে Differential Backup বলে।

**Example:**

- Sunday: Full Backup
- Monday: Monday's changes
- Tuesday: Monday's + Tuesday's changes
- Wednesday: Monday's + Tuesday's + Wednesday's changes

---
<img width="1239" height="563" alt="image" src="https://github.com/user-attachments/assets/c94a273e-3705-417e-bcc6-054ff06bdced" />

## 3. Log Backup (Transaction Log Backup)

### Definition (English)

Log Backup is the process of creating a backup of transaction log records that contain information about database changes.

**বাংলা অর্থ:**

Database-এ সংঘটিত Transaction এবং Data পরিবর্তনের তথ্য Log File-এ সংরক্ষিত থাকে। সেই Log File-এর Backup তৈরি করাকে Log Backup বলে।

### What is a Transaction Log?

A Transaction Log is a file that records database transactions and changes made by those transactions.

**বাংলা:** Database-এ কোন Transaction কখন শুরু হয়েছে, কী Data পরিবর্তন করেছে এবং Commit হয়েছে কি না, এসব তথ্য Transaction Log-এ সংরক্ষিত থাকে।

### Example

Suppose Account A has Tk. 1,000.

A transaction withdraws Tk. 200.

Transaction Log:

```text
<T1, START>
<T1, A, 1000, 800>
<T1, COMMIT>
```

Explanation:

- START → Transaction started.
- A, 1000, 800 → Account A changed from 1000 to 800.
- COMMIT → Transaction completed successfully.

### Why is Log Backup Important?

1. Helps recover database after failure.
2. Helps restore committed transactions.
3. Supports Point-in-Time Recovery in supported DBMS configurations.
4. Reduces the risk of losing recent database changes.

**বাংলা:** Database Crash বা Failure হলে Transaction Log ব্যবহার করে Database-এর পরিবর্তনগুলো পুনরুদ্ধার করা যায়।

---

## 4. Database Recovery Techniques

### 1. Log-Based Recovery

**Definition:** Log-Based Recovery uses transaction log records to recover a database after a failure.

**বাংলা:** Transaction Log-এর তথ্য ব্যবহার করে Database-কে আগের সঠিক অবস্থায় ফিরিয়ে আনার পদ্ধতিকে Log-Based Recovery বলে।

Example:

```text
<T1, START>
<T1, A, 500, 400>
<T1, COMMIT>
```

If the transaction was committed but its changes were not completely written to the database files, the system can use REDO during recovery.

### 2. Undo

**Definition:** Undo reverses the changes made by an incomplete or uncommitted transaction.

**বাংলা:** কোনো Transaction Commit হওয়ার আগে Failure হলে তার পরিবর্তনগুলো বাতিল করে আগের অবস্থায় ফিরিয়ে আনাকে Undo বলে।

Example:

```text
Before: A = 500
Transaction: A = 400
Undo: A = 500
```

### 3. Redo

**Definition:** Redo reapplies the changes of a committed transaction when necessary.

**বাংলা:** কোনো Transaction Commit হওয়ার পর তার পরিবর্তনগুলো Database-এ সঠিকভাবে সংরক্ষিত না হলে সেই পরিবর্তনগুলো আবার প্রয়োগ করাকে Redo বলে।

Example:

```text
Before: A = 500
Transaction: A = 400
Redo: A = 400
```

### 4. Checkpoint

**Definition:** A Checkpoint is a point where the DBMS records recovery information and helps reduce database recovery time.

**বাংলা:** নির্দিষ্ট সময়ে Database-এর Recovery Information সংরক্ষণ করাকে Checkpoint বলে। এটি Database Recovery-এর সময় কমাতে সাহায্য করে।

**Example:**

```text
10:00 AM → Checkpoint
10:10 AM → Transaction T1
10:15 AM → Transaction T2
10:20 AM → System Crash
```

During recovery, the DBMS can use checkpoint information to reduce the amount of log that needs to be processed.

---

## 5. Difference Between Backup and Recovery

| Database Backup | Database Recovery |
|---|---|
| Creates a copy of data | Restores database data |
| Protects against data loss | Handles database failure |
| Usually performed before failure | Performed after failure |
| Example: Daily backup | Example: Restore from backup |

## 6. Difference Between Full, Incremental and Differential Backup

| Full Backup | Incremental Backup | Differential Backup |
|---|---|---|
| Copies entire database | Copies changes since the latest backup | Copies changes since last full backup |
| Requires more storage | Requires less storage | Storage requirement increases over time |
| Simple restoration | Restoration needs full + all required incremental backups | Restoration needs full + latest differential backup |

## 7. Difference Between Undo and Redo

| Undo | Redo |
|---|---|
| Reverses changes | Reapplies changes |
| Used for uncommitted transactions | Used for committed transactions when necessary |
| Restores previous values | Restores updated values |

## 8. Difference Between Database Backup and Log Backup

| Database Backup | Log Backup |
|---|---|
| Copies database data | Copies transaction log records |
| Contains database objects and data | Contains recorded database changes |
| Used to restore database | Used to recover changes after a backup |
| Example: Full Backup | Example: Transaction Log Backup |

**Important:** Log backup is not the same as database backup. Log backups depend on the DBMS and its recovery configuration. For example, SQL Server requires the FULL or BULK_LOGGED recovery model for regular transaction log backups.

---


<img width="1250" height="595" alt="image" src="https://github.com/user-attachments/assets/7a9c8495-8129-4c76-8f8a-dabec692d166" />

# Speedup and Scaleup in DBMS

## 1. Speedup

### Definition (English)

Speedup measures how much faster a database system performs the same task when additional resources (such as CPUs or processors) are added.

**বাংলা অর্থ:**

একই পরিমাণ কাজ সম্পন্ন করার জন্য Processor বা Computing Resources বাড়ালে Database কত দ্রুত কাজ সম্পন্ন করতে পারে, সেটিকে Speedup বলে।

### Formula

\[
Speedup = \frac{T_1}{T_N}
\]

Where:

- \(T_1\) = Execution time using 1 processor.
- \(T_N\) = Execution time using N processors.

### Example

Suppose a database query takes 100 seconds using 1 processor.

After adding 4 processors, the same query takes 25 seconds.

\[
Speedup = \frac{100}{25}=4
\]

**Result:** Speedup = 4 times.

**Explanation:** The database performs the same task 4 times faster using 4 processors.

### বাংলা ব্যাখ্যা

এখানে কাজের পরিমাণ একই রয়েছে, কিন্তু Processor বাড়ানোর কারণে কাজটি সম্পন্ন করতে কম সময় লাগছে।

---

## 2. Scaleup

### Definition (English)

Scaleup measures the ability of a database system to handle a proportionally larger workload when additional resources are added, while keeping the execution time approximately the same.

**বাংলা অর্থ:**

Database-এর Resources বাড়ানোর পাশাপাশি Workload বা কাজের পরিমাণও সমানুপাতিকভাবে বাড়ালে যদি প্রায় একই সময়ে কাজ সম্পন্ন করা যায়, তাকে Scaleup বলে।

### Example

Suppose:

- 1 processor handles 1 GB of data in 10 seconds.
- 4 processors handle 4 GB of data in 10 seconds.

Here, both the resources and workload increase proportionally, but execution time remains the same.

**Result:** 4 times more workload is handled in approximately the same time.

### বাংলা ব্যাখ্যা

এখানে Processor-এর সংখ্যা বাড়ানোর পাশাপাশি Data-এর পরিমাণও বাড়ানো হয়েছে। কিন্তু কাজ সম্পন্ন করতে প্রায় একই সময় লাগছে।

---

## 3. Difference Between Speedup and Scaleup

| Speedup | Scaleup |
|---|---|
| Same workload | Increased workload |
| More resources | More resources |
| Execution time decreases | Execution time remains approximately the same |
| Measures performance improvement | Measures workload handling capacity |
| Example: 100 sec → 25 sec | Example: 1 GB → 4 GB in 10 sec |

---

## 4. Types of Speedup and Scaleup

### A. Linear Speedup

**Definition:** When the number of processors increases N times, execution time decreases N times.

**Example:**

| Processors | Execution Time |
|---|---|
| 1 | 100 seconds |
| 2 | 50 seconds |
| 4 | 25 seconds |

**বাংলা:** Processor N গুণ বাড়ালে Execution Time N গুণ কমে গেলে তাকে Linear Speedup বলে।

### B. Linear Scaleup

**Definition:** When resources and workload increase N times, execution time remains approximately the same.

**Example:**

| Processors | Data Size | Execution Time |
|---|---|---|
| 1 | 1 GB | 10 seconds |
| 2 | 2 GB | 10 seconds |
| 4 | 4 GB | 10 seconds |

**বাংলা:** Resources এবং Workload N গুণ বাড়ানোর পরেও Execution Time একই থাকলে তাকে Linear Scaleup বলে।

---

## 5. Practical Examples

### Speedup Example

A database query takes 100 seconds with 1 processor.

After adding 4 processors, the same query takes 25 seconds.

- Workload = Same
- Resources = Increased
- Execution time = Decreased

**Result: Speedup**

### Scaleup Example

A database processes 1 GB of data using 1 processor in 10 seconds.

After increasing to 4 processors, it processes 4 GB of data in 10 seconds.

- Workload = Increased
- Resources = Increased
- Execution time = Same

**Result: Scaleup**

---

## 6. Important Note

In real-world systems, perfect linear speedup and scaleup may not be achieved because of:

- Communication overhead
- Synchronization overhead
- Resource limitations
- Data distribution problems

---



