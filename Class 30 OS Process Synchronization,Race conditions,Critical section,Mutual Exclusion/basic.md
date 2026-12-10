# Types of Processes in Operating System (OS)

## 1. Definition of Process

A **Process** is a program that is currently executing in the computer.

**Example:** Running Google Chrome, Notepad, or Calculator.

বাংলা: Process হলো একটি Program-এর চলমান অবস্থা।

---

## 2. Types of Processes

Based on process interaction, processes are mainly classified into two types:

### 2.1 Independent Process

An **Independent Process**  does not share data or affect the execution of other processes.

**Characteristics:**
- Works independently.
- Does not share data with other processes.
- Does not affect other processes.
- Does not require Inter-Process Communication (IPC).

**Example:** Running Calculator and Notepad independently.

বাংলা: যে Process অন্য কোনো Process-এর উপর নির্ভরশীল নয় এবং অন্য Process-কে প্রভাবিত করে না, তাকে Independent Process বলে।

### 2.2 Cooperating Process

A **Cooperating Process**  can share data or communicate with other processes.

**Characteristics:**
- Can share data with other processes.
- Can communicate with other processes.
- May affect other processes.
- Uses Inter-Process Communication (IPC).

**Example:** Two processes sharing the same file or database.

বাংলা: যে Process অন্য Process-এর সাথে তথ্য আদান-প্রদান করে বা একে অপরকে প্রভাবিত করতে পারে, তাকে Cooperating Process বলে।

---

## 3. Difference Between Independent and Cooperating Processes

| Independent Process | Cooperating Process |
|---|---|
| Works independently. | Works with other processes. |
| Does not share data. | Can share data. |
| Does not affect other processes. | Can affect other processes. |
| IPC is not required. | IPC may be required. |

---
<img width="855" height="287" alt="image" src="https://github.com/user-attachments/assets/af4968d1-dd8d-4a52-98a1-158f99e78140" />

