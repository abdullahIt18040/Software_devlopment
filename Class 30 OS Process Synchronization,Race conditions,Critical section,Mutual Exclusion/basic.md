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

## 5. Process Synchronization Techniques

| Technique | Description |
|---|---|
| Mutex Lock | Allows only one process or thread to access a shared resource at a time. |
| Semaphore | Controls access to shared resources using a counter. |
| Monitor | A high-level synchronization mechanism. |
| Spinlock | Repeatedly checks a lock until it becomes available. |
| Peterson's Algorithm | A software solution for mutual exclusion between two processes. |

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



