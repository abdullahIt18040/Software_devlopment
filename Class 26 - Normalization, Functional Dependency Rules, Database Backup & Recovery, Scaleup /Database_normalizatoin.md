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

**Important Points:**

- BCNF is stricter than 3NF.
- Every relation in BCNF is also in 3NF.
- Every relation in 3NF is not necessarily in BCNF.

**Remember:**

`BCNF = Every Determinant Must Be a Super Key`

---

## 9. Fourth Normal Form (4NF)

**English Definition:**

A relation is in Fourth Normal Form (4NF) if it is in BCNF and has no non-trivial multivalued dependency unless the determinant is a Super Key.

**বাংলা অর্থ:**

একটি Table BCNF-এ থাকতে হবে এবং কোনো Non-trivial Multivalued Dependency থাকলে তার Determinant অবশ্যই Super Key হতে হবে।

**Remember:**

`4NF = BCNF + No Improper Multivalued Dependency`

---

## 10. Fifth Normal Form (5NF)

**English Definition:**

A relation is in Fifth Normal Form (5NF) if every non-trivial join dependency is implied by its candidate keys.

**বাংলা অর্থ:**

একটি Table-এর প্রতিটি Non-trivial Join Dependency যদি Candidate Key দ্বারা নির্ধারিত হয়, তাহলে Table-টি 5NF-এ থাকে।

**Remember:**

`5NF = Join Dependency`

---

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

## 13. Important Exam Points

1. Normalization reduces data redundancy.
2. Normalization helps eliminate insertion, update, and deletion anomalies.
3. 1NF requires atomic values.
4. 2NF removes partial dependency.
5. 3NF removes transitive dependency of non-prime attributes.
6. BCNF is stricter than 3NF.
7. In BCNF, every determinant must be a Super Key.
8. 4NF deals with Multivalued Dependency.
9. 5NF deals with Join Dependency.
10. Normalization commonly uses decomposition to improve database design.

---

## 14. Quick Revision Table

| Topic | Key Concept |
|---|---|
| Normalization | Organizing database tables |
| 1NF | Atomic Values |
| 2NF | No Partial Dependency |
| 3NF | No Transitive Dependency of Non-prime Attributes |
| BCNF | Determinant = Super Key |
| 4NF | Multivalued Dependency |
| 5NF | Join Dependency |
| Main Goal | Reduce Redundancy |
| Anomalies | Insert, Update, Delete |

---

## 15. Normalization vs Decomposition

| Normalization | Decomposition |
|---|---|
| Process of organizing database tables | Process of splitting a relation into smaller relations |
| Reduces redundancy | Creates smaller relations |
| Eliminates anomalies | Helps achieve normal forms |
| Improves database design | Used during normalization |

**Important Properties of Decomposition:**

1. **Lossless Join:** Reconstructing the original relation correctly without losing information or generating spurious tuples.
2. **Dependency Preservation:** Preserving functional dependencies after decomposition.

---

## 16. MCQ Practice

**Q1. Which normal form eliminates partial dependency?**

- A. 1NF
- B. 2NF
- C. 3NF
- D. BCNF

**Answer: B. 2NF**

**Q2. Which normal form eliminates transitive dependency of non-prime attributes?**

- A. 1NF
- B. 2NF
- C. 3NF
- D. 4NF

**Answer: C. 3NF**

**Q3. Which normal form deals with multivalued dependency?**

- A. 2NF
- B. 3NF
- C. 4NF
- D. 5NF

**Answer: C. 4NF**

**Q4. In which normal form must every determinant be a Super Key?**

- A. 1NF
- B. 2NF
- C. 3NF
- D. BCNF

**Answer: D. BCNF**

**Q5. Which normal form deals with Join Dependency?**

- A. 2NF
- B. 3NF
- C. 4NF
- D. 5NF

**Answer: D. 5NF**

---

## 17. Final Memory Trick

```text
1NF  → Atomic Values

2NF  → No Partial Dependency

3NF  → No Transitive Dependency
        (Non-prime Attributes)

BCNF → Every Determinant is a Super Key

4NF  → Multivalued Dependency

5NF  → Join Dependency
```

**Exam Tip:** Remember the sequence:

`1NF → 2NF → 3NF → BCNF → 4NF → 5NF`

Each higher normal form introduces additional conditions for better database design.


