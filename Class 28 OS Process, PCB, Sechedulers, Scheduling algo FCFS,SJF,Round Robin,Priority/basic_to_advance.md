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

## 6. Important Exam Points

| Question | Answer |
|---|---|
| PCB stands for? | Process Control Block |
| Who maintains PCB? | Operating System |
| Is PCB a data structure? | Yes |
| Does every process have a PCB? | Yes |
| What does PID identify? | A process |
| Which component stores the next instruction address? | Program Counter |
| Which component stores CPU register values? | CPU Registers |
| PCB is used in which operation? | Context Switching |

## 7. Key Points to Remember

- PCB = Information about a Process.
- PCB is maintained by the Operating System.
- Every process has its own PCB.
- PCB helps in process management.
- PCB is essential for context switching.
- Program Counter stores the address of the next instruction.

**Exam Tip:** PCB is a data structure used by the Operating System to manage and control processes.
