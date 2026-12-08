# Deadlock in Operating System (OS)

## 1. Definition of Deadlock

**Deadlock** is a situation in an operating system where two or more processes wait indefinitely for resources held by each other, so none of them can continue execution.

**বাংলা ব্যাখ্যা:** Deadlock হলো এমন একটি অবস্থা যেখানে দুই বা ততোধিক Process একে অপরের দখলে থাকা Resource পাওয়ার জন্য অনির্দিষ্টকাল অপেক্ষা করতে থাকে। ফলে কোনো Process-ই Execution সম্পন্ন করতে পারে না।

## 2. Real-Life Example

Suppose:

- Process P1 holds Resource R1 and requests Resource R2.
- Process P2 holds Resource R2 and requests Resource R1.

Now:
- P1 waits for R2, which is held by P2.
- P2 waits for R1, which is held by P1.

As a result, both processes wait forever.

This situation is called **Deadlock**.

## 3. Four Necessary Conditions of Deadlock

Deadlock occurs only when all four conditions hold simultaneously.

### 1. Mutual Exclusion

A resource can be used by only one process at a time.

**বাংলা:** একটি Resource একই সময়ে শুধুমাত্র একটি Process ব্যবহার করতে পারে।

### 2. Hold and Wait

A process holds one or more resources while waiting for additional resources held by other processes.

**বাংলা:** একটি Process নিজের দখলে Resource রেখে অন্য Resource পাওয়ার জন্য অপেক্ষা করে।

### 3. No Preemption

Resources cannot be forcibly taken away from a process. They must be released voluntarily.

**বাংলা:** কোনো Process-এর কাছ থেকে জোর করে Resource কেড়ে নেওয়া যায় না। Process নিজে Resource ছেড়ে দিতে হয়।

### 4. Circular Wait

A circular chain of processes exists where each process waits for a resource held by the next process.

**বাংলা:** একাধিক Process চক্রাকারে একে অপরের দখলে থাকা Resource-এর জন্য অপেক্ষা করে।

**Remember:** Mutual Exclusion + Hold and Wait + No Preemption + Circular Wait = Necessary Conditions of Deadlock.

## 4. Resource Allocation Graph (RAG)

A **Resource Allocation Graph (RAG)** is a directed graph used to represent the relationship between processes and resources in an operating system.

### Types of Edges

- **Request Edge (P → R):** A process requests a resource.
- **Assignment Edge (R → P):** A resource is allocated to a process.

### Example

Suppose:

- P1 holds R1 and requests R2.
- P2 holds R2 and requests R1.

This creates a circular wait:

`P1 → R2 → P2 → R1 → P1`

### Important Rules

- If every resource type has only one instance, a cycle indicates deadlock.
- If resource types have multiple instances, a cycle indicates the possibility of deadlock, but does not necessarily mean deadlock.

## 5. Methods for Handling Deadlock

There are four major methods of handling deadlock.

### 1. Deadlock Prevention

Deadlock Prevention ensures that at least one of the four necessary conditions of deadlock never occurs.

Examples:
- Prevent Hold and Wait.
- Allow Resource Preemption.
- Prevent Circular Wait by ordering resources.

### 2. Deadlock Avoidance

Deadlock Avoidance allocates resources carefully to ensure that the system never enters an unsafe state.

**Example:** Banker's Algorithm.

### 3. Deadlock Detection

Deadlock Detection allows deadlock to occur and then checks whether any processes are deadlocked.

### 4. Deadlock Recovery

Deadlock Recovery removes the deadlock after detection.

Methods:
- Process Termination.
- Resource Preemption.
- Rollback.

## 6. Deadlock Prevention vs Avoidance

| Deadlock Prevention | Deadlock Avoidance |
|---|---|
| Prevents at least one necessary condition. | Avoids unsafe resource allocation. |
| Restricts resource allocation. | Checks resource allocation before granting it. |
| Does not require maximum resource demand in every approach. | Usually requires advance knowledge of maximum resource requirements. |
| Example: Resource ordering. | Example: Banker's Algorithm. |

## 7. Banker's Algorithm

**Definition:** Banker's Algorithm is a deadlock avoidance algorithm that checks whether allocating resources will keep the system in a safe state.

**বাংলা:** কোনো Process-কে Resource দেওয়ার পর System নিরাপদ অবস্থায় থাকবে কি না, তা পরীক্ষা করে।

### Important Terms

| Term | Meaning |
|---|---|
| Available | Currently available resources. |
| Allocation | Resources already allocated to a process. |
| Maximum | Maximum resources required by a process. |
| Need | Remaining resources required by a process. |

### Formula

`Need = Maximum - Allocation`

### Example

Suppose a process has:

- Maximum = 10
- Allocation = 4

Then:

`Need = 10 - 4 = 6`

The process needs 6 more resources to complete its execution.

### Safe State

A system is in a **Safe State** if there exists at least one sequence in which all processes can complete their execution without causing deadlock.

### Unsafe State

A system is in an **Unsafe State** if no safe sequence can currently be guaranteed.

**Note:** An unsafe state does not necessarily mean that deadlock has already occurred.

## 8. Deadlock vs Starvation

| Deadlock | Starvation |
|---|---|
| Processes wait for resources held by each other. | A process waits indefinitely because it does not receive the required resources or CPU time. |
| Circular wait may occur. | Circular wait is not necessary. |
| Involved processes cannot proceed. | Other processes may continue execution. |
| Can be handled through deadlock recovery. | Can be reduced through fair scheduling and aging. |

## 9. Deadlock vs Livelock

| Deadlock | Livelock |
|---|---|
| Processes are blocked and cannot proceed. | Processes remain active but cannot make progress. |
| Processes wait for resources. | Processes continuously respond to each other. |
| No useful progress occurs. | No useful progress occurs despite activity. |

## 10. Important Job Exam Questions

1. What is Deadlock?
2. What are the four necessary conditions of Deadlock?
3. Explain Mutual Exclusion.
4. What is Hold and Wait?
5. What is No Preemption?
6. What is Circular Wait?
7. What is a Resource Allocation Graph?
8. What is Banker's Algorithm?
9. What is a Safe State and Unsafe State?
10. Differentiate between Deadlock Prevention and Avoidance.
11. Explain Deadlock Detection and Recovery.
12. Differentiate between Deadlock and Starvation.
13. Differentiate between Deadlock and Livelock.
14. What is a Safe Sequence?

## 11. Quick Revision

| Topic | Key Point |
|---|---|
| Deadlock | Processes wait indefinitely for each other's resources. |
| Necessary Conditions | 4 conditions |
| Mutual Exclusion | One process uses a resource at a time. |
| Hold and Wait | Holds one resource and waits for another. |
| No Preemption | Resource cannot be forcibly taken. |
| Circular Wait | Circular chain of waiting processes. |
| RAG | Represents process-resource relationships. |
| Prevention | Break at least one necessary condition. |
| Avoidance | Avoid unsafe states. |
| Detection | Detect existing deadlocks. |
| Recovery | Remove existing deadlocks. |
| Banker's Algorithm | Deadlock Avoidance |
| Safe State | At least one safe sequence exists. |

**Most Important for Job Exams:** Four Necessary Conditions, Banker's Algorithm, Resource Allocation Graph, Safe State, Prevention vs Avoidance, and Deadlock vs Starvation.
