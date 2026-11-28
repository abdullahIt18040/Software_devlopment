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



