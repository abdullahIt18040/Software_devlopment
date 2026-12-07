## A process is a program that is currently being executed or is ready to be executed by the CPU.

<img width="753" height="443" alt="image" src="https://github.com/user-attachments/assets/97cb61f9-6ee2-4003-ba0c-c3997c13cdc6" />


<img width="904" height="235" alt="image" src="https://github.com/user-attachments/assets/577887b7-7aac-4002-8211-71594ed1a0b4" />
<img width="702" height="367" alt="image" src="https://github.com/user-attachments/assets/9df3119f-0807-4c6c-b40e-d1b8444857fa" />
<img width="684" height="243" alt="image" src="https://github.com/user-attachments/assets/d3654ef3-2520-4248-98c2-8ba5cd039bd7" />

<img width="458" height="96" alt="image" src="https://github.com/user-attachments/assets/815a374b-52db-41be-81dd-cbea59c53668" />

<img width="864" height="442" alt="image" src="https://github.com/user-attachments/assets/9ed172be-39d3-47be-839f-77d77b038f3a" />
# Process Control Block (PCB)

## 1. Definition

A **Process Control Block (PCB)** is a data structure maintained by the Operating System (OS) to store important information about a process.

**বাংলা ব্যাখ্যা:**

PCB হলো Operating System-এর একটি Data Structure, যেখানে প্রতিটি Process-এর গুরুত্বপূর্ণ তথ্য সংরক্ষণ করা হয়। OS এই তথ্য ব্যবহার করে Process পরিচালনা ও নিয়ন্ত্রণ করে।

## 2. Why is PCB Needed?

PCB helps the Operating System to:

- Identify each process.
- Track the current state of a process.
- Manage CPU scheduling.
- Save and restore process information.
- Manage memory and I/O operations.
- Perform context switching.

## 3. Components of PCB

| Component | Description |
|---|---|
| **Process ID (PID)** | Unique identification number of a process. |
| **Process State** | Current state of the process (New, Ready, Running, Waiting, Terminated). |
| **Program Counter** | Stores the address of the next instruction to execute. |
| **CPU Registers** | Stores the current values of CPU registers. |
| **CPU Scheduling Information** | Stores process priority and scheduling information. |
| **Memory Management Information** | Stores information about memory allocation and management. |
| **I/O Status Information** | Stores information about allocated I/O devices and open files. |
| **Accounting Information** | Stores CPU usage and other resource usage information. |

## Diagram of PCB
<img width="286" height="316" alt="image" src="https://github.com/user-attachments/assets/204242cf-985b-4ec8-8204-66439a764519" />

## 4. How Does PCB Work?
The OS maintains a separate PCB for each process. 
Suppose three processes are running:

- P1 = Chrome
- P2 = MS Word
- P3 = VLC Media Player

The Operating System maintains a separate PCB for each process.

When the CPU switches from P1 to P2:

1. OS saves P1's current execution information in PCB1.
2. OS loads P2's saved execution information from PCB2.
3. CPU resumes the execution of P2.

This process is called **Context Switching**.

## 5. Relationship Between PCB and Context Switching

**Context Switching:** Context switching is the process of saving the current state of a running process and loading the saved state of another process.

**বাংলা:** একটি Process-এর বর্তমান অবস্থা সংরক্ষণ করে অন্য Process-এর সংরক্ষিত অবস্থা Load করে CPU-তে চালানোর প্রক্রিয়াকে Context Switching বলে।

PCB plays an important role in context switching because it stores the process information needed to save and restore execution.


# Process Table in Operating System (OS)

## 1. Definition

A **Process Table** is a data structure maintained by the Operating System (OS) to keep track of all processes in the system.

**বাংলা ব্যাখ্যা:**

Process Table হলো Operating System-এর একটি Table, যেখানে System-এর বিভিন্ন Process-এর তথ্য সংরক্ষণ করা হয়।

## 2. Functions of Process Table

- Keeps track of all processes.
- Identifies processes using Process ID (PID).
- Tracks the current state of each process.
- Helps in CPU scheduling.
- Maintains references to Process Control Blocks (PCB).
- Helps the OS manage processes.

## 3. Structure of Process Table

A Process Table contains multiple entries. Each entry generally references the PCB of a process.

<img width="990" height="606" alt="image" src="https://github.com/user-attachments/assets/37507d88-dc29-49d0-b0b5-4efbb27a29c7" />

### Example

| PID | Process Name | Process State | PCB |
|---|---|---|---|
| 101 | Chrome | Running | PCB1 |
| 102 | MS Word | Ready | PCB2 |
| 103 | VLC | Waiting | PCB3 |
| 104 | Notepad | Ready | PCB4 |

*This is a simplified example.*

## 4. Relationship Between Process Table and PCB

- **Process Table:** Maintains entries for multiple processes.
- **PCB:** Stores detailed information about an individual process.

**বাংলা:**
- Process Table = সব Process-এর তালিকা।
- PCB = একটি নির্দিষ্ট Process-এর বিস্তারিত তথ্য।
<img width="674" height="427" alt="image" src="https://github.com/user-attachments/assets/40fc765a-bcd2-4d8e-b0d9-b51b79a3c300" />

<img width="733" height="351" alt="image" src="https://github.com/user-attachments/assets/9208a5b8-502b-4b39-97cd-cd3e2954ba88" />
<img width="1061" height="488" alt="image" src="https://github.com/user-attachments/assets/4068ad38-0721-452e-a076-979b5d15fb4c" />

suspened  wait : suppose when wait state can maximum 100 pc input but come 102 process for input then some input come main memory (RAM) to secoundary memory like hard disk(). it call suspened  wait state.
REeady suspened :suppose when wait ready state can maximum 100 process   but come 102 process  come then some process  come main memory (RAM) to secoundary memory like hard disk(). it call Reay suspeined state..
<img width="639" height="286" alt="image" src="https://github.com/user-attachments/assets/660b83d7-7041-42c3-b0ed-c5005c3848f2" />
# Process Scheduler in Operating System (OS)

## 1. Definition

A **Process Scheduler** is a component of the Operating System that selects processes from scheduling queues and decides which process should be executed next.

**বাংলা:** Process Scheduler হলো OS-এর একটি অংশ, যা নির্ধারণ করে কোন Process কখন CPU পাবে।

## 2. Types of Process Schedulers
<img width="861" height="441" alt="image" src="https://github.com/user-attachments/assets/08108270-7054-4c24-93be-b9084f0966ee" />

### 1. Long-Term Scheduler (Job Scheduler)
<img width="901" height="473" alt="image" src="https://github.com/user-attachments/assets/e1633e18-a7d2-4372-8794-57dbe503a7c6" />

**Definition:** Selects processes from the job pool and loads them into main memory (Ready Queue).

**বাংলা:** Job Pool থেকে Process নির্বাচন করে RAM-এ Load করে Ready Queue-তে পাঠায়।

- Controls the degree of multiprogramming.
- Executes less frequently.
- Also called Job Scheduler.

### 2. Short-Term Scheduler (CPU Scheduler)
<img width="772" height="416" alt="image" src="https://github.com/user-attachments/assets/e571dd38-58b8-448c-9e27-f567ac19a7cf" />

**Definition:** Selects a process from the Ready Queue and allocates the CPU to it.

**বাংলা:** Ready Queue থেকে Process নির্বাচন করে CPU বরাদ্দ করে।

- Executes very frequently.
- Must be very fast.
- Also called CPU Scheduler.

### 3. Medium-Term Scheduler (Swapper)

<img width="787" height="419" alt="image" src="https://github.com/user-attachments/assets/c65b083d-8e48-4334-88ae-925ab67e64b4" />

**Definition:** Temporarily removes processes from main memory and later brings them back into memory.

**বাংলা:** Process-কে সাময়িকভাবে RAM থেকে Secondary Storage-এ সরিয়ে রাখে এবং পরে আবার RAM-এ ফিরিয়ে আনে।

- Performs swapping.
- Helps manage memory.
- Reduces the degree of multiprogramming temporarily.

## 3. Comparison of Process Schedulers

| Feature | Long-Term | Short-Term | Medium-Term |
|---|---|---|---|
| Also called | Job Scheduler | CPU Scheduler | Swapper |
| Main function | Selects jobs | Allocates CPU | Swaps processes |
| From | Job Pool | Ready Queue | Main Memory |
| To | Ready Queue | CPU | Secondary Storage |
| Frequency | Less frequent | Very frequent | Occasionally |
# type of process 

# CPU-Bound and I/O-Bound Process in Operating System (OS)

## 1. CPU-Bound Process

**Definition:** A CPU-Bound Process is a process that spends most of its time performing calculations and processing data using the CPU.

**বাংলা ব্যাখ্যা:** যে Process অধিকাংশ সময় CPU ব্যবহার করে Calculation বা Processing করে, তাকে CPU-Bound Process বলে।

**Examples:**
- Mathematical calculations
- Video rendering
- Scientific simulations
- Image processing
- Data encryption

**Key Point:**
- Requires more CPU processing time.
- Performs more calculations.
- Spends less time waiting for I/O.
- CPU is the main bottleneck.

## 2. I/O-Bound Process

**Definition:** An I/O-Bound Process is a process that spends most of its time performing or waiting for Input/Output (I/O) operations.

**বাংলা ব্যাখ্যা:** যে Process অধিকাংশ সময় Input/Output Operation সম্পন্ন করার জন্য অপেক্ষা করে, তাকে I/O-Bound Process বলে।

**Examples:**
- Reading files
- Writing files
- Database queries
- Network communication
- Downloading files

**Key Point:**
- Requires more I/O operations.
- Spends more time waiting for I/O.
- Performs less CPU computation.
- I/O is the main bottleneck.

## 3. Difference Between CPU-Bound and I/O-Bound Process

| CPU-Bound Process | I/O-Bound Process |
|---|---|
| Requires more CPU time. | Requires more I/O time. |
| Performs more calculations. | Performs more I/O operations. |
| Less time waiting for I/O. | More time waiting for I/O. |
| CPU is the main bottleneck. | I/O is the main bottleneck. |
| Example: Video rendering. | Example: File reading. |

## 4. Real-Life Examples

**CPU-Bound:** Video rendering requires continuous CPU calculations to process video frames.

**I/O-Bound:** File reading requires data to be retrieved from storage, so the process may spend more time waiting for I/O.


# CPU Scheduling Algorithms in Operating System (OS)
<img width="872" height="398" alt="image" src="https://github.com/user-attachments/assets/ed1c107f-439d-4f25-9811-46d97572a7d2" />

## 1. Definition

**CPU Scheduling** is the process of selecting a process from the Ready Queue and allocating the CPU to it for execution.

**বাংলা:** Ready Queue থেকে একটি Process নির্বাচন করে CPU বরাদ্দ করার প্রক্রিয়াকে CPU Scheduling বলে।

## 2. CPU Scheduling Algorithms
<img width="872" height="398" alt="image" src="https://github.com/user-attachments/assets/fc5094d6-e016-4329-b667-449d82363f70" />

CPU Scheduling Algorithms are mainly divided into two categories:

### A. Preemptive Scheduling

**Definition:** In Preemptive Scheduling, the Operating System can take the CPU away from a running process and allocate it to another process.

**বাংলা:** চলমান Process-এর কাছ থেকে CPU নিয়ে অন্য Process-কে দেওয়া যায়।

**Examples:**
- Round Robin (RR)
- Shortest Remaining Time First (SRTF)
- Preemptive Priority Scheduling

### B. Non-Preemptive Scheduling

**Definition:** In Non-Preemptive Scheduling, once a process gets the CPU, it continues execution until it finishes or enters the waiting state.

**বাংলা:** Process CPU পাওয়ার পর কাজ শেষ না হওয়া বা Waiting State-এ যাওয়া পর্যন্ত CPU ছেড়ে দেয় না।

**Examples:**
- First Come First Serve (FCFS)
- Shortest Job First (SJF)
- Non-Preemptive Priority Scheduling

## 3. Types of CPU Scheduling Algorithms
<img width="643" height="425" alt="image" src="https://github.com/user-attachments/assets/35424ce5-efb0-4d31-ae02-8ac95f59b5a0" />

# Important CPU Scheduling Terms

## 1. Introduction

CPU Scheduling uses different terms to calculate how efficiently the CPU executes processes.

The most important scheduling terms are:

1. Arrival Time (AT)
2. Burst Time (BT)
3. Completion Time (CT)
4. Turnaround Time (TAT)
5. Waiting Time (WT)
6. Response Time (RT)
7. Time Quantum

---

## 2. Example: Three Processes

Suppose three processes arrive in the Ready Queue.

| Process | Arrival Time (AT) | Burst Time (BT) |
| ------- | ----------------: | --------------: |
| P1      | 0 ms              | 5 ms            |
| P2      | 1 ms              | 3 ms            |
| P3      | 2 ms              | 2 ms            |

**Scheduling Algorithm:** FCFS (First Come, First Served)

## 3. Gantt Chart

```text
|    P1    |   P2   |  P3  |
0          5        8      10
```

**Execution order:**

- P1 executes from 0 to 5 ms.
- P2 executes from 5 to 8 ms.
- P3 executes from 8 to 10 ms.

---

## 4. Important Scheduling Terms

### 1. Arrival Time (AT)

**Definition:** The time when a process arrives in the Ready Queue.

**Example:**

- P1 arrives at 0 ms.
- P2 arrives at 1 ms.
- P3 arrives at 2 ms.

**বাংলা:** একটি Process কখন CPU পাওয়ার জন্য Ready Queue-তে আসে, সেটিই Arrival Time।

### 2. Burst Time (BT)

**Definition:** The total CPU time required by a process to complete its execution.

**Example:**

- P1 requires 5 ms.
- P2 requires 3 ms.
- P3 requires 2 ms.

**বাংলা:** একটি Process-এর কাজ সম্পন্ন করতে CPU যতটুকু সময় প্রয়োজন, সেটিই Burst Time।

### 3. Completion Time (CT)

**Definition:** The time when a process completes its execution.

**Example:**

- P1 completes at 5 ms → CT = 5
- P2 completes at 8 ms → CT = 8
- P3 completes at 10 ms → CT = 10

**বাংলা:** একটি Process-এর execution সম্পূর্ণ হওয়ার সময়কে Completion Time বলে।

### 4. Turnaround Time (TAT)

**Definition:** The total time between a process's arrival and completion.

**Formula:**

```text
TAT = CT - AT
```

**Example for P2:**

```text
CT = 8
AT = 1

TAT = 8 - 1
    = 7 ms
```

**বাংলা:** একটি Process Ready Queue-তে আসা থেকে execution সম্পন্ন হওয়া পর্যন্ত মোট সময়কে Turnaround Time বলে।

### 5. Waiting Time (WT)

**Definition:** The total time a process spends waiting in the Ready Queue.

**Formula:**

```text
WT = TAT - BT
```

**Example for P2:**

```text
TAT = 7
BT  = 3

WT = 7 - 3
   = 4 ms
```

**বাংলা:** একটি Process CPU পাওয়ার জন্য Ready Queue-তে যত সময় অপেক্ষা করে, সেটিই Waiting Time।

### 6. Response Time (RT)

**Definition:** The time between a process's arrival and the first time it gets the CPU.

**Formula:**

```text
RT = First CPU Start Time - AT
```

**Example for P2:**

```text
First CPU Start Time = 5
AT = 1

RT = 5 - 1
   = 4 ms
```
<img width="960" height="596" alt="image" src="https://github.com/user-attachments/assets/815feada-d89f-4363-b503-e4a636b0f3a8" />
<img width="741" height="568" alt="image" src="https://github.com/user-attachments/assets/664d3864-6098-45f5-bdb8-9b17f6349bc4" />
<img width="1081" height="272" alt="image" src="https://github.com/user-attachments/assets/311b3b7d-e563-4021-929c-6dd98a39cc72" />


**বাংলা:** একটি Process Ready Queue-তে আসার পর প্রথমবার CPU পেতে যত সময় অপেক্ষা করে, সেটিই Response Time।

### 7. Time Quantum

**Definition:** A fixed amount of CPU time allocated to a process in Round Robin Scheduling.

**Example:**

Suppose Time Quantum = 2 ms.

- P1 gets CPU for 2 ms.
- P2 gets CPU for 2 ms.
- P3 gets CPU for 2 ms (if it still needs CPU time).

**বাংলা:** Round Robin Scheduling-এ প্রতিটি Process-কে CPU ব্যবহারের জন্য নির্দিষ্ট যে সময় দেওয়া হয়, সেটিই Time Quantum।

---

## 5. Final Calculation Table

Using the FCFS scheduling algorithm:

| Process | AT | BT | CT | TAT = CT − AT | WT = TAT − BT | RT |
| ------- | -: | -: | -: | ------------: | ------------: | -: |
| P1      | 0  | 5  | 5  | 5             | 0             | 0  |
| P2      | 1  | 3  | 8  | 7             | 4             | 4  |
| P3      | 2  | 2  | 10 | 8             | 6             | 6  |

---

## 6. Important Formulas for Exams

| Term | Formula |
| ---- | ------- |
| Turnaround Time (TAT) | CT - AT |
| Waiting Time (WT) | TAT - BT |
| Response Time (RT) | First CPU Start Time - AT |

### 7. Important Differences

| Term | Meaning |
| ---- | ------- |
| AT | When a process enters the Ready Queue. |
| BT | Total CPU time required by a process. |
| CT | When a process finishes execution. |
| TAT | Total time from arrival to completion. |
| WT | Total time spent waiting in the Ready Queue. |
| RT | Time from arrival until the first CPU allocation. |
| Time Quantum | Fixed CPU time allocated in Round Robin. |

### 8. Exam Tips

- **TAT** measures the total time spent in the system after arrival.
- **WT** measures the time spent waiting in the Ready Queue.
- **RT** measures the time until the first CPU allocation.
- In non-preemptive FCFS scheduling, WT and RT are equal.
- In preemptive scheduling, WT and RT may be different.
- Time Quantum is mainly used in Round Robin Scheduling.

**Remember:** All scheduling time values are generally measured in milliseconds (ms).

### 1. First Come First Serve (FCFS)

**Definition:** Processes are executed in the order they arrive in the Ready Queue.


- Type: Non-Preemptive
- Based on: Arrival Time
- Disadvantage: Convoy Effect.
<img width="839" height="365" alt="image" src="https://github.com/user-attachments/assets/a1f602b0-8495-4165-acd6-0b94747f0353" />
<img width="659" height="264" alt="image" src="https://github.com/user-attachments/assets/eaca7d20-9df8-4183-af07-0a3aeafe6829" />
<img width="882" height="437" alt="image" src="https://github.com/user-attachments/assets/f4b7e384-d11d-405f-92a4-dcb6fc6e8f85" />
<img width="1382" height="631" alt="image" src="https://github.com/user-attachments/assets/8fa5fe6a-db4c-445e-bbac-441f0adbb3e2" />


### 2. Shortest Job First (SJF)

**Definition:** The process with the shortest CPU Burst Time is selected first.

- Type: Non-Preemptive (Basic SJF).
- Based on: Shortest Burst Time.
- Advantage: Minimum average waiting time under ideal conditions.
<img width="1304" height="598" alt="image" src="https://github.com/user-attachments/assets/6ca9b069-e68c-4c1e-8fa9-56c62b03d8f7" />
<img width="1296" height="598" alt="image" src="https://github.com/user-attachments/assets/f8b22de3-df32-4e8f-9695-2616d5077ccb" />
<img width="1308" height="530" alt="image" src="https://github.com/user-attachments/assets/2921b324-e287-4f80-8995-9e4c51a91c69" />
<img width="939" height="654" alt="image" src="https://github.com/user-attachments/assets/51c0e643-7c72-4012-92d7-07caf5860a22" />

### 4. Priority Scheduling

**Definition:** The process with the highest priority is selected first.

- Type: Non-Preemptive.
- Disadvantage: Starvation.
  
<img width="791" height="372" alt="image" src="https://github.com/user-attachments/assets/c44935ae-b9d4-445c-a3d5-f13d6d70d04e" />
<img width="836" height="745" alt="image" src="https://github.com/user-attachments/assets/ae87adc7-4bbb-4ee5-a433-a944a769e32e" />


### 4. Priority Scheduling

**Definition:** The process with the highest priority is selected first.

- Type: Preemptive
- Disadvantage: Starvation.
- Solution: Aging.
<img width="837" height="388" alt="image" src="https://github.com/user-attachments/assets/9809163c-bfdf-4b71-ad18-f7dcf48b873b" />
<img width="832" height="412" alt="image" src="https://github.com/user-attachments/assets/44180c81-bc9c-4596-bac5-588db096e825" />
<img width="919" height="741" alt="image" src="https://github.com/user-attachments/assets/787982c7-e9a3-4a66-967f-e413662812f6" />

### 5. Round Robin (RR)

**Definition:** Each process gets a fixed amount of CPU time called Time Quantum in a circular order.

- Type: Preemptive.
- Uses Time Quantum.
- Commonly used in Time-Sharing Systems.
<img width="800" height="332" alt="image" src="https://github.com/user-attachments/assets/9389f36d-6820-42ca-96a6-a8ed6363360f" />
<img width="825" height="368" alt="image" src="https://github.com/user-attachments/assets/82158344-a300-4a6c-b64f-62cf59befcb6" />
<img width="871" height="417" alt="image" src="https://github.com/user-attachments/assets/1f4407be-670c-46da-a84c-7ad909e3ba74" />
<img width="536" height="619" alt="image" src="https://github.com/user-attachments/assets/cce1c05b-51e1-455a-9880-8ee164581b91" />


###  Shortest Remaining First 
<img width="840" height="400" alt="image" src="https://github.com/user-attachments/assets/c9f59214-b651-4df7-8df7-85287943a6a7" />
<img width="587" height="519" alt="image" src="https://github.com/user-attachments/assets/c5eaf20d-cd2a-4e37-a00f-00196ced5818" />

### Longest remaining time first 
<img width="850" height="436" alt="image" src="https://github.com/user-attachments/assets/aa100897-fdf5-4fcb-9478-714af9636189" />

### 6. Multilevel Queue Scheduling

**Definition:** The Ready Queue is divided into multiple separate queues based on process types.

- Each queue may use a different scheduling algorithm.
- Processes are permanently assigned to a queue in the basic model.

### 7. Multilevel Feedback Queue Scheduling

**Definition:** Processes can move between different priority queues based on their execution behavior.

- Processes can move between queues.
- Uses multiple priority levels.
- Helps reduce starvation through appropriate feedback and aging policies.

## 4. Comparison of CPU Scheduling Algorithms

| Algorithm | Scheduling Type | Main Concept |
|---|---|---|
| FCFS | Non-Preemptive | Arrival Time |
| SJF | Non-Preemptive | Shortest Burst Time |
| SRTF | Preemptive | Shortest Remaining Time |
| Priority | Both | Highest Priority |
| Round Robin | Preemptive | Time Quantum |
| Multilevel Queue | Both possible | Multiple Queues |
| Multilevel Feedback Queue | Both possible | Queue Movement |

## 5. Important Scheduling Terms

| Term | Meaning |
|---|---|
| Arrival Time (AT) | Time when a process arrives in the Ready Queue. |
| Burst Time (BT) | CPU time required by a process. |
| Completion Time (CT) | Time when a process completes execution. |
| Turnaround Time (TAT) | Total time from arrival to completion. |
| Waiting Time (WT) | Total time spent waiting in the Ready Queue. |
| Response Time (RT) | Time from arrival until the process first gets CPU. |
| Time Quantum | Fixed CPU time allocated in Round Robin. |

## 6. Important Formulas

**Turnaround Time:**

TAT = CT - AT

**Waiting Time:**

WT = TAT - BT

**Response Time:**

RT = First CPU Start Time - AT

## 7. Important Exam Points

1. FCFS → First Come, First Served.
2. SJF → Shortest Burst Time.
3. SRTF → Shortest Remaining Time.
4. Priority Scheduling → Highest Priority.
5. Round Robin → Time Quantum.
6. FCFS → Convoy Effect.
7. Priority Scheduling → Starvation.
8. Aging → Helps prevent starvation.
9. Round Robin → Time-Sharing System.
10. SRTF → Preemptive version of SJF.
11. SJF → Minimum average waiting time under ideal conditions.

## 8. Most Important Topics for IT Job Exams

- FCFS – Gantt Chart and Waiting Time.
- SJF vs SRTF.
- Preemptive vs Non-Preemptive.
- Round Robin – Time Quantum.
- Priority Scheduling – Starvation and Aging.
- Turnaround Time and Waiting Time calculations.

**Remember:**

- FCFS → Arrival Time.
- SJF → Shortest Burst Time.
- SRTF → Shortest Remaining Time.
- Priority → Highest Priority.
- Round Robin → Time Quantum.
