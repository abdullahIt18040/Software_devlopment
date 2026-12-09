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

<img width="795" height="496" alt="image" src="https://github.com/user-attachments/assets/d048fdb7-e0c1-4ce5-8c29-28c43f842112" />


## 4. Resource Allocation Graph (RAG)

A **Resource Allocation Graph (RAG)** is a directed graph used to represent the relationship between processes and resources in an operating system.

### Types of Edges

- **Request Edge (P → R):** A process requests a resource.
- **Assignment Edge (R → P):** A resource is allocated to a process.

### Example
<img width="840" height="490" alt="image" src="https://github.com/user-attachments/assets/0199cf62-2146-4a82-86d7-17ec71d1ccbd" />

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
<img width="850" height="214" alt="image" src="https://github.com/user-attachments/assets/3db0c532-3042-439c-9592-ba27b49e05cb" />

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

# Safe State and Unsafe State in Operating System (OS)

## 1. Safe State

**Definition:** A system is in a Safe State if there exists at least one sequence in which all processes can complete their execution without causing deadlock.

**বাংলা ব্যাখ্যা:** কোনো System-এ যদি এমন একটি Process Execution Sequence থাকে, যার মাধ্যমে সব Process নিরাপদে তাদের কাজ শেষ করতে পারে, তাহলে তাকে Safe State বলে।

### Example

Suppose there are three processes: P1, P2 and P3.

A possible safe sequence is:

`P2 → P1 → P3`

This means all processes can complete their execution in this order.

**Key Point:** At least one Safe Sequence must exist for a system to be in a Safe State.

<img width="956" height="338" alt="image" src="https://github.com/user-attachments/assets/39cbabf3-cb1c-4ded-8fd3-e1c9f8c79789" />
---

## 2. Unsafe State

**Definition:** A system is in an Unsafe State if no safe sequence exists for completing all processes.

**বাংলা ব্যাখ্যা:** কোনো System-এ যদি সব Process নিরাপদে Execution শেষ করতে পারবে এমন কোনো Sequence না থাকে, তাহলে তাকে Unsafe State বলে।

**Important:** Unsafe State does not necessarily mean that deadlock has already occurred. It means the system cannot guarantee that all processes will complete without deadlock.
<img width="1024" height="395" alt="image" src="https://github.com/user-attachments/assets/d086c90e-6680-44ab-a3c1-3800b70e9a47" />
---

## 3. Difference Between Safe State and Unsafe State

| Safe State | Unsafe State |
|---|---|
| At least one safe sequence exists. | No safe sequence exists. |
| All processes can complete in a safe sequence. | Completion of all processes cannot be guaranteed. |
| Deadlock can be avoided. | Deadlock may occur. |
| It is a desirable state. | It is a risky state. |
| Banker's Algorithm identifies safe states. | Banker's Algorithm identifies unsafe states. |

---

## 4. Relationship Between Safe, Unsafe and Deadlock

- Every Deadlock State is an Unsafe State.
- Every Unsafe State is not necessarily a Deadlock State.
- A Safe State is never a Deadlock State.

**Remember:**

`Safe State → No Deadlock`

`Unsafe State → Possible Deadlock`

`Deadlock State → Always Unsafe`

---

<img width="984" height="607" alt="image" src="https://github.com/user-attachments/assets/28c54783-611c-4651-9468-3a50e62be332" />

<img width="698" height="542" alt="image" src="https://github.com/user-attachments/assets/95794d7a-00cd-4c35-bc02-633f88ed464f" />
<img width="594" height="198" alt="image" src="https://github.com/user-attachments/assets/7812e002-2169-4c16-bb82-75ac55b741ef" />
<img width="866" height="531" alt="image" src="https://github.com/user-attachments/assets/ac4c8a92-8309-4a90-8e42-faed3c64566c" />
## Resources can be forcibly taken away from a process.
<img width="740" height="536" alt="image" src="https://github.com/user-attachments/assets/f32b7d12-5c79-41a8-a896-2f5515ec6592" />
<img width="630" height="305" alt="image" src="https://github.com/user-attachments/assets/0be9b7d3-e54b-421d-aa0e-8c19fb923dbf" />

<img width="948" height="625" alt="image" src="https://github.com/user-attachments/assets/98238487-5f4f-48b6-a29d-ebe7b306de79" />

## 7. Banker's Algorithm

**Definition:** Banker's Algorithm is a deadlock avoidance algorithm that checks whether allocating resources will keep the system in a safe state.

**বাংলা:** কোনো Process-কে Resource দেওয়ার পর System নিরাপদ অবস্থায় থাকবে কি না, তা পরীক্ষা করে।
<img width="1044" height="617" alt="image" src="https://github.com/user-attachments/assets/04787c50-eeab-44ce-8059-067f08794b8e" />

<img width="1114" height="720" alt="image" src="https://github.com/user-attachments/assets/d95ee682-543a-4750-b779-c9c2c1930832" />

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
<img width="865" height="646" alt="image" src="https://github.com/user-attachments/assets/18200174-264b-4d26-8f9a-264611a2efbe" />
<img width="614" height="133" alt="image" src="https://github.com/user-attachments/assets/0c0885f3-26ef-4342-9c46-0b9c627cd22f" />
<img width="496" height="160" alt="image" src="https://github.com/user-attachments/assets/779ec99c-6bc0-4853-a0c6-d76e72270091" />
<img width="852" height="623" alt="image" src="https://github.com/user-attachments/assets/ceb17328-527e-493d-a4ff-aede9e252e13" />
<img width="689" height="149" alt="image" src="https://github.com/user-attachments/assets/a59e734d-2c00-411e-994f-c432e02da5c6" />
<img width="640" height="486" alt="image" src="https://github.com/user-attachments/assets/607edddb-5846-4d1e-83c9-aee7eee3a61d" />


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
