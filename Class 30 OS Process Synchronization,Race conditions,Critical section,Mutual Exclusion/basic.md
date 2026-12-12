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

# Process Synchronization in Operating System (OS)

## 1. Definition of Process Synchronization

**Process Synchronization** is a technique used by an operating system to coordinate multiple processes so they can safely access shared resources without causing data inconsistency.

**বাংলা অর্থ:** একাধিক Process যখন একই Shared Resource ব্যবহার করে, তখন সঠিকভাবে কাজ সম্পন্ন করার জন্য তাদের Execution নিয়ন্ত্রণ করার পদ্ধতিকে Process Synchronization বলে।

**Example:** Two processes trying to update the same bank account balance.

## 2. Why is Process Synchronization Needed?

1. To prevent Race Conditions.
2. To maintain data consistency.
3. To control access to shared resources.
4. To avoid incorrect results.
5. To ensure proper execution of processes.

## 3. Critical Section

A **Critical Section** is a part of a program where a process accesses or modifies shared resources.

**বাংলা অর্থ:** Program-এর যে অংশে কোনো Process Shared Resource ব্যবহার বা পরিবর্তন করে, তাকে Critical Section বলে।

### Structure of a Process

A process generally consists of four sections:

```text
+----------------------+
|     Entry Section    |
+----------------------+
           |
           v
+----------------------+
|   Critical Section   |
+----------------------+
           |
           v
+----------------------+
|      Exit Section    |
+----------------------+
           |
           v
+----------------------+
|   Remainder Section  |
+----------------------+
```

| Section | Description |
|---|---|
| Entry Section | Requests permission to enter the Critical Section. |
| Critical Section | Accesses or modifies shared resources. |
| Exit Section | Releases the shared resource. |
| Remainder Section | Performs other operations. |

# Critical Section and Synchronization in Java

## 1. What is Critical Section?

A **Critical Section** is a part of a program where a thread accesses or modifies shared resources.

**বাংলা:** Program-এর যে অংশে একাধিক Thread Shared Resource ব্যবহার বা পরিবর্তন করে, সেই অংশকে Critical Section বলে।

**Example:** Multiple threads updating the same bank account balance.

## 2. Practical Example: Bank Account

Suppose:

```java
int balance = 10000;
```

Two threads access the same account:

- Thread 1: Withdraw ৳2,000.
- Thread 2: Deposit ৳3,000.

**Expected Balance:**

```text
Initial Balance = 10000
Withdraw        =  2000
Deposit         =  3000
-----------------------
Final Balance   = 11000
```

## 3. Without Synchronization (Race Condition)

```java
class BankAccount {
    int balance = 10000;

    public void withdraw(int amount) {

        int currentBalance = balance;

        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }

        balance = currentBalance - amount;
    }

    public void deposit(int amount) {

        int currentBalance = balance;

        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }

        balance = currentBalance + amount;
    }
}

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        BankAccount account = new BankAccount();

        Thread t1 = new Thread(() -> account.withdraw(2000));
        Thread t2 = new Thread(() -> account.deposit(3000));

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Final Balance: " + account.balance);
    }
}
```

**Possible Output:**

```text
Final Balance: 8000
```

Or

```text
Final Balance: 13000
```

**Expected Output:**

```text
Final Balance: 11000
```

### Why does this happen?

Both threads can read the same initial balance before either thread updates it.

This causes a **Race Condition**.

## 4. With Synchronization (Solution)

We can use the Java `synchronized` keyword to prevent Race Conditions.

```java
class BankAccount {

    int balance = 10000;

    // Critical Section
    public void withdraw(int amount) {

        synchronized (this) {

            int currentBalance = balance;

            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            }

            balance = currentBalance - amount;
        }
    }

    // Critical Section
    public void deposit(int amount) {

        synchronized (this) {

            int currentBalance = balance;

            balance = currentBalance + amount;
        }
    }
}

public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        BankAccount account = new BankAccount();

        Thread t1 = new Thread(() -> account.withdraw(2000));
        Thread t2 = new Thread(() -> account.deposit(3000));

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Final Balance: " + account.balance);
    }
}
```

**Output:**

```text
Final Balance: 11000
```

## 5. How Does synchronized Work?

```java
synchronized (this) {

    // Critical Section

    int currentBalance = balance;

    balance = currentBalance - amount;
}
```

- `synchronized`: Provides mutual exclusion.
- `this`: Uses the current object as a lock.
- Critical Section: Contains shared resource operations.
- Only one thread at a time can execute a synchronized block using the same lock object.

**বাংলা:** একটি Thread synchronized block-এর ভিতরে থাকলে একই Lock ব্যবহারকারী অন্য Thread-কে অপেক্ষা করতে হয়।

## 6. Important Concept: Read → Modify → Write

The complete operation must be inside the synchronized block.

```java
synchronized (this) {

    // 1. Read
    int currentBalance = balance;

    // 2. Modify
    currentBalance = currentBalance - amount;

    // 3. Write
    balance = currentBalance;
}
```

**Important:** If reading happens outside the synchronized block, a Race Condition can still occur.

## 7. synchronized Method vs synchronized Block

### Synchronized Method

```java
public synchronized void withdraw(int amount) {
    balance = balance - amount;
}
```

### Synchronized Block

```java
public void withdraw(int amount) {

    synchronized (this) {
        balance = balance - amount;
    }
}
```

| Synchronized Method | Synchronized Block |
|---|---|
| Locks the entire method. | Locks only the specified block. |
| Simple to implement. | Provides more control. |
| Uses the current object's monitor for an instance method. | Can use a specified lock object. |





## 4. Requirements of Critical Section Problem
<img width="1049" height="218" alt="image" src="https://github.com/user-attachments/assets/86afc5e9-c42f-4725-8e40-adc70b5c9063" />

There are three important requirements:

### 4.1 Mutual Exclusion

Only one process can execute inside the Critical Section at a time.

**বাংলা:** একই সময়ে শুধুমাত্র একটি Process Critical Section-এ প্রবেশ করতে পারবে।

### 4.2 Progress

If the Critical Section is empty, the next waiting process must be allowed to enter without unnecessary delay.
**বাংলা:** Critical Section খালি থাকলে পরবর্তী কোন Process প্রবেশ করবে, সেই সিদ্ধান্ত অযথা দেরি করা যাবে না।

### 4.3 Bounded Waiting

A process should not wait forever to enter the Critical Section.

**বাংলা:** কোনো Process যেন Critical Section-এ প্রবেশ করার জন্য অনির্দিষ্টকাল অপেক্ষা না করে।
<img width="1351" height="713" alt="image" src="https://github.com/user-attachments/assets/25ae5f17-f2ad-4b53-b8db-b2f74a1b7416" />
# Solutions to Process Synchronization Problems (OS)

## 1. Introduction

Process Synchronization is used to control access to shared resources when multiple processes execute concurrently.

একাধিক Process যখন একই Shared Resource ব্যবহার করতে চায়, তখন Race Condition এড়ানোর জন্য Operating System কী কী পদ্ধতি ব্যবহার করে।

**Solutions to Process Synchronization Problems** are techniques used to prevent Race Conditions and maintain data consistency.

There are three main approaches:

1. Disabling Interrupts
2. Lock
3. OS-Based Solutions

---

## 2. Disabling Interrupts

**Definition:** Disabling Interrupts means temporarily stopping interrupts so that the current process can execute a critical operation without interruption.

**বাংলা:** Critical Section-এর কাজ সম্পন্ন করার জন্য সাময়িকভাবে Interrupt বন্ধ রাখাকে Disabling Interrupts বলে।

### Working Process

1. Disable interrupts.
2. Execute the Critical Section.
3. Enable interrupts again.

**Limitations:**
- Mainly used in kernel-level operations.
-  suitable for only single processor  0r  single core .
- Not sufficient for synchronization in multiprocessor systems.

---

## 3. Lock

A **Lock** is a synchronization mechanism that controls access to shared resources.

Lock is divided into two types:

- Software-Based Locks
- Hardware-Based Locks

### 3.1 Software-Based Locks

Software-Based Locks use algorithms and shared variables to control access to the Critical Section.

There are four important techniques:

#### A. Lock Variable

A shared variable is used to indicate whether a resource is available or locked.

```java
int lock = 0;
```

- `lock = 0` → Resource is available.
- `lock = 1` → Resource is locked.

**বাংলা:** একটি Shared Variable ব্যবহার করে Resource ব্যবহার করা যাবে কি না তা নিয়ন্ত্রণ করা হয়।

**Limitation:** A simple lock variable does not guarantee mutual exclusion because checking and updating the variable are not atomic.

#### B. Turn Variable / Strict Alternation

Strict Alternation uses a shared `turn` variable to decide which process can enter the Critical Section.

**Example:**

```text
turn = 0

P0 → Enter Critical Section
P1 → Wait

turn = 1

P1 → Enter Critical Section
P0 → Wait
```

**বাংলা:** Turn Variable নির্ধারণ করে কোন Process Critical Section-এ প্রবেশ করবে।

**Limitation:** It violates the Progress requirement because a process may have to wait for its turn even when the other process does not want to enter.
<img width="715" height="588" alt="image" src="https://github.com/user-attachments/assets/bf77b183-14a2-4a33-8062-9b20df047759" />

#### C. Peterson's Algorithm

Peterson's Algorithm is a software-based solution for achieving mutual exclusion between two processes.

It uses two shared variables:

1. `flag[]` → Indicates whether a process wants to enter the Critical Section.
2. `turn` → Indicates whose turn it is to enter.

**Example:**

```text
P0 wants to enter
P1 wants to enter

flag[0] = true
flag[1] = true

turn decides who enters first.
**bank_IT_tutorial: time-53**
```
**EXPLAIN IT bank_IT_tutorial: time53**

<img width="924" height="441" alt="image" src="https://github.com/user-attachments/assets/502c21ce-3ee9-4e31-b684-d85cf8c682e3" />

**বাংলা:** দুটি Process একই সময়ে Critical Section-এ প্রবেশ করতে চাইলে Peterson's Algorithm তাদের মধ্যে সমন্বয় করে।

**Important:** It satisfies Mutual Exclusion, Progress, and Bounded Waiting under its assumptions.

#### D. Dekker's Algorithm(Never come exam)


---

### 3.2 Hardware-Based Locks

Hardware-Based Locks use special atomic CPU instructions to implement synchronization.



## 4. OS-Based Solutions in Process Synchronization

Operating Systems provide synchronization mechanisms to control access to shared resources.

Three important techniques are:

### A. Semaphore

A Semaphore is a synchronization tool used to control access to shared resources.

**Types of Semaphore:**

1. Binary Semaphore
2. Counting Semaphore

**Important Operations:**

- `wait()` → Requests or acquires a resource.
- `signal()` → Releases a resource.

**Example:Farhan Hossan tutorial**
<img width="1231" height="684" alt="image" src="https://github.com/user-attachments/assets/d18a88d8-cd49-40cc-990e-b8b70c2ae449" />

Suppose a system has three printers.

```text
Semaphore = 3

P1 → Uses Printer 1
P2 → Uses Printer 2
P3 → Uses Printer 3

Semaphore = 0

P4 → Must wait
```

**বাংলা:** Semaphore একটি Counter ব্যবহার করে Shared Resource-এর Access নিয়ন্ত্রণ করে।
<img width="805" height="365" alt="image" src="https://github.com/user-attachments/assets/8f794648-a907-4657-a995-35d3fa79368d" />
<img width="458" height="258" alt="image" src="https://github.com/user-attachments/assets/93ddfa38-e0ff-45fa-a17f-134c1ceeff4d" />
<img width="770" height="465" alt="image" src="https://github.com/user-attachments/assets/33b7c15a-bd08-46b7-93c7-aa807db95bd2" />

### B. Sleep and Wakeup

Sleep and Wakeup is a process synchronization mechanism.

- `sleep()` → Blocks a process when the required resource is unavailable.
- `wakeup()` → Wakes up a waiting process when the resource becomes available.

**Example:**

```text
P1 is using a resource.

P2 requests the same resource.
P2 goes to sleep.

P1 releases the resource.
P2 wakes up.
```

**বাংলা:**
- Sleep → Process-কে অপেক্ষায় পাঠানো।
- Wakeup → অপেক্ষারত Process-কে জাগিয়ে তোলা।
  ### producer consumer can occure deadlock(loss wake up signal)
  <img width="931" height="484" alt="image" src="https://github.com/user-attachments/assets/2509fa3e-9bd5-4c3c-933f-688cecb6bb58" />
  <img width="621" height="312" alt="image" src="https://github.com/user-attachments/assets/26ed7fe6-56e8-4ab2-892a-a62cfe7cddfc" />

  <img width="542" height="420" alt="image" src="https://github.com/user-attachments/assets/2ca751f9-cfaf-47b2-8687-e8ccab21f4b2" />
<img width="812" height="128" alt="image" src="https://github.com/user-attachments/assets/e4ab7f67-6287-4ba4-a962-a539ac475816" />
# Producer-Consumer Problem in Operating Systems

**Important for:** Bank IT Officer, Assistant Programmer, Programmer, ICT/MIS Officer  
**Question:** AP Bank 2026

## 1. What is the Producer-Consumer Problem?

<img width="550" height="139" alt="image" src="https://github.com/user-attachments/assets/4d45251f-d2e4-4016-8861-df2c06887066" />


**বাংলা ব্যাখ্যা:**

Producer নতুন Data তৈরি করে Shared Buffer-এ রাখে এবং Consumer সেই Buffer থেকে Data নিয়ে ব্যবহার করে।

## 2. What are the Main Synchronization Issues?
<img width="631" height="392" alt="image" src="https://github.com/user-attachments/assets/193d8363-1217-4477-8b9e-41acb9b66323" />
<img width="620" height="426" alt="image" src="https://github.com/user-attachments/assets/80af1b23-7909-467f-b1fd-69a2be93a94f" />

##  Solution Synchronization Issues Using Semaphores
<img width="732" height="52" alt="image" src="https://github.com/user-attachments/assets/90db2d20-8298-48fe-98d1-49e6b50f371c" />

Three semaphores are used to solve the Producer-Consumer problem.

| Semaphore | Initial Value | Purpose |
|---|---:|---|
| `mutex` | 1 | Ensures Mutual Exclusion |
| `empty` | N | Counts empty buffer slots |
| `full` | 0 | Counts filled buffer slots |

**Here, N represents the total capacity of the buffer.**

**বাংলা ব্যাখ্যা:**

- `mutex = 1` → Buffer ব্যবহারের অনুমতি।
- `empty = N` → শুরুতে সব Buffer Slot খালি।
- `full = 0` → শুরুতে Buffer-এ কোনো Item নেই।

##  Producer Process

```c
while (true) {
    produce_item();

    wait(empty);
    wait(mutex);

    add_item_to_buffer();

    signal(mutex);
    signal(full);
}
```

**বাংলা ব্যাখ্যা:**

1. `while (true)` → Producer বারবার কাজ করবে।
2. `produce_item()` → নতুন Item তৈরি করবে।
3. `wait(empty)` → Buffer-এ খালি জায়গা না থাকলে অপেক্ষা করবে।
4. `wait(mutex)` → Buffer ব্যবহারের অনুমতি নেবে।
5. `add_item_to_buffer()` → Buffer-এ Item যোগ করবে।
6. `signal(mutex)` → Buffer ব্যবহারের অনুমতি ছেড়ে দেবে।
7. `signal(full)` → Filled Slot-এর সংখ্যা বাড়াবে।

##  Consumer Process

```c
while (true) {
    wait(full);
    wait(mutex);

    remove_item_from_buffer();

    signal(mutex);
    signal(empty);

    consume_item();
}
```

**বাংলা ব্যাখ্যা:**

1. `while (true)` → Consumer বারবার কাজ করবে।
2. `wait(full)` → Buffer খালি থাকলে অপেক্ষা করবে।
3. `wait(mutex)` → Buffer ব্যবহারের অনুমতি নেবে।
4. `remove_item_from_buffer()` → Buffer থেকে Item সরিয়ে নেবে।
5. `signal(mutex)` → Buffer ব্যবহারের অনুমতি ছেড়ে দেবে।
6. `signal(empty)` → Empty Slot-এর সংখ্যা বাড়াবে।
7. `consume_item()` → Item ব্যবহার করবে।

## 6. Difference Between Producer and Consumer

| Producer | Consumer |
|---|---|
| Produces data | Consumes data |
| Adds items to buffer | Removes items from buffer |
| Uses `wait(empty)` | Uses `wait(full)` |
| Uses `signal(full)` | Uses `signal(empty)` |
| Waits if buffer is full | Waits if buffer is empty |

## 7. Example: Buffer Capacity = 8

Suppose the buffer capacity is 8.

Initial values:

```text
mutex = 1
empty = 8
full  = 0
```

After Producer adds one item:

```text
empty = 7
full  = 1
```

After Consumer removes one item:

```text
empty = 8
full  = 0
```

**Important Formula:**

\[
empty + full = N
\]

For N = 8:

\[
empty + full = 8
\]

## 8. Advantages of Using Semaphores

1. Prevents Race Conditions.
2. Ensures Mutual Exclusion.
3. Prevents Buffer Overflow.
4. Prevents Buffer Underflow.
5. Maintains proper synchronization between processes.

## 9. Exam-Ready Short Answer

**Question: What specific synchronization issue must be solved in the Producer-Consumer problem?**

**Answer:**

The main synchronization issue is to ensure proper coordination between Producer and Consumer using Mutual Exclusion and Process Synchronization.

The system must ensure that:

1. Producer waits when the buffer is full.
2. Consumer waits when the buffer is empty.
3. Only one process accesses the shared buffer at a time.
4. Race Condition, Buffer Overflow, and Buffer Underflow are prevented.

**Solution:** Semaphores (`mutex`, `empty`, and `full`) are used to ensure proper synchronization.

<img width="905" height="510" alt="image" src="https://github.com/user-attachments/assets/09a0ac60-126c-4401-916c-d9f7af4c3da2" />

<img width="731" height="327" alt="image" src="https://github.com/user-attachments/assets/da4d8376-ab68-491c-b25a-c6903d4cb60c" />
What is the main Philosopher problem?
## Explain in class 30 BANK IT Last e
এই সমস্যার প্রধান সমস্যা হলো Deadlock এবং Starvation।
<img width="638" height="476" alt="image" src="https://github.com/user-attachments/assets/b7b1b215-8627-4887-9297-bfcea55386e8" />

### C. Monitor

A Monitor is a high-level synchronization mechanism that controls access to shared data.

It combines:
- Shared Data
- Methods
- Synchronization Control

**Java Example:**

```java
class BankAccount {

    private int balance = 10000;

    public synchronized void withdraw(int amount) {
        balance = balance - amount;
    }
}
```

**বাংলা:** Monitor Shared Data এবং সেই Data Access করার Methods একসাথে নিয়ন্ত্রণ করে।

---

## 5. Complete Classification

```text
Solutions to Process Synchronization Problems
|
|-- 1. Disabling Interrupts
|
|-- 2. Lock
|     |
|     |-- A. Software-Based Locks
|     |     |
|     |     |-- Lock Variable
|     |     |-- Turn Variable / Strict Alternation
|     |     |-- Peterson's Algorithm
|     |     |-- Dekker's Algorithm
|     |
|     |-- B. Hardware-Based Locks
|           |
|           |-- Test-and-Set
|           |-- Swap
|           |-- CAS (Compare-and-Swap)
|
|-- 3. OS-Based Solutions
      |
      |-- Semaphore
      |-- Sleep and Wakeup
      |-- Monitor
```

---

## 6. Difference Between Software-Based and Hardware-Based Locks

| Software-Based Locks | Hardware-Based Locks |
|---|---|
| Use software algorithms. | Use CPU instructions. |
| Use shared variables and flags. | Use atomic hardware operations. |
| Example: Peterson's Algorithm. | Example: Test-and-Set. |
| Example: Dekker's Algorithm. | Example: Compare-and-Swap. |



## 6. Types of Semaphore

A Semaphore is a synchronization tool used to control access to shared resources.

### 6.1 Binary Semaphore

- Its value is either 0 or 1.
- Used for mutual exclusion.
- Controls access to a single resource at a time.

**Example:**

```text
Semaphore = 1

Process P1 enters
Semaphore = 0

Process P2 must wait
```

### 6.2 Counting Semaphore

- Its value can be greater than 1.
- Controls access to multiple instances of a resource.
- Useful when several identical resources are available.

**Example:**

Suppose there are 3 printers.

```text
Semaphore = 3

P1 → Gets Printer 1
P2 → Gets Printer 2
P3 → Gets Printer 3

Semaphore = 0

P4 → Must wait
```

When a printer is released, another process can use it.

## 7. Semaphore Operations

There are two important semaphore operations:

### 7.1 wait()

- Decreases the semaphore value.
- If the resource is unavailable, the process may be blocked.

### 7.2 signal()

- Increases the semaphore value.
- Releases a resource and may wake up a waiting process.

**Pseudocode:**

```text
wait(S) {
    S = S - 1;
}

signal(S) {
    S = S + 1;
}
```

**Note:** Real semaphore operations must be atomic.

## 8. Difference Between Binary and Counting Semaphore

| Binary Semaphore | Counting Semaphore |
|---|---|
| Value is 0 or 1. | Value can be 0 or greater. |
| Controls access to one resource at a time. | Controls multiple resource instances. |
| Used for mutual exclusion. | Used for resource management. |
| Example: Single printer. | Example: Three printers. |

## 9. Process Synchronization vs Race Condition

| Process Synchronization | Race Condition |
|---|---|
| A technique to coordinate processes. | An undesirable situation. |
| Maintains data consistency. | Can cause data inconsistency. |
| Controls access to shared resources. | Occurs due to improper concurrent access. |
| Helps prevent race conditions. | Can be prevented using synchronization. |



