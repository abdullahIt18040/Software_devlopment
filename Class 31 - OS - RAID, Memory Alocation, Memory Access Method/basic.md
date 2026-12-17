# Storage and File System Management (Operating System)

## 1. Storage Management

**Definition:** Storage Management is the process of storing, organizing, retrieving, and protecting data in computer storage devices.

**বাংলা:** কম্পিউটারের ডেটা সংরক্ষণ, সাজানো, খুঁজে বের করা এবং সুরক্ষিত রাখার প্রক্রিয়াকে Storage Management বলে।

### Types of Storage

| Type | Description | Examples |
|---|---|---|
| Primary Storage | Directly accessed by CPU | RAM, ROM, Cache |
| Secondary Storage | Long-term data storage | HDD, SSD, USB |
| Tertiary Storage | Backup and archival storage | Magnetic Tape, Optical Library |

---

## 2. File System

**Definition:** A File System is a method used by an operating system to organize, store, retrieve, and manage files on a storage device.

**বাংলা:** Storage Device-এ ফাইল সংরক্ষণ, সাজানো, নামকরণ এবং খুঁজে বের করার পদ্ধতিকে File System বলে।

### Common File Systems

| File System | Commonly Used In |
|---|---|
| FAT32 | USB Drives |
| NTFS | Windows |
| ext4 | Linux |
| APFS | macOS |
| exFAT | USB / External Drives |

### Functions of File System

1. File Creation – Creating new files.
2. File Deletion – Removing files.
3. File Reading – Reading stored data.
4. File Writing – Writing data into files.
5. File Protection – Protecting files from unauthorized access.
6. Directory Management – Organizing files and folders.
7. Disk Space Management – Managing available storage space.

---
<img width="982" height="379" alt="image" src="https://github.com/user-attachments/assets/993d285f-3f6d-4576-bcec-6042dacc6249" />
<img width="551" height="313" alt="image" src="https://github.com/user-attachments/assets/c4042f76-c3b7-4557-8f86-8d0bd7b01a72" />
<img width="832" height="571" alt="image" src="https://github.com/user-attachments/assets/6a543183-7e92-4b1a-91de-c1a53ff50ac2" />


## Example:
```
- Reading a text file line by line.
- Playing an audio or video file sequentially.
- Magnetic Tape.
```
<img width="1025" height="607" alt="image" src="https://github.com/user-attachments/assets/9d8ffde5-c821-4185-8889-511bfe9f9a7c" />
<img width="847" height="589" alt="image" src="https://github.com/user-attachments/assets/ed4d592b-7d8f-4264-b4c2-44cf84c7cf67" />

# Storage and File System Management (Operating System)

## 1. Storage Management

**Definition:** Storage Management is the process of storing, organizing, retrieving, and protecting data in computer storage devices.

**বাংলা:** কম্পিউটারের ডেটা সংরক্ষণ, সাজানো, খুঁজে বের করা এবং সুরক্ষিত রাখার প্রক্রিয়াকে Storage Management বলে।

### Types of Storage

| Type | Description | Examples |
|---|---|---|
| Primary Storage | Directly accessed by CPU | RAM, ROM, Cache |
| Secondary Storage | Long-term data storage | HDD, SSD, USB |
| Tertiary Storage | Backup and archival storage | Magnetic Tape, Optical Library |

---

## 2. File System

**Definition:** A File System is a method used by an operating system to organize, store, retrieve, and manage files on a storage device.

**বাংলা:** Storage Device-এ ফাইল সংরক্ষণ, সাজানো, নামকরণ এবং খুঁজে বের করার পদ্ধতিকে File System বলে।

### Common File Systems

| File System | Commonly Used In |
|---|---|
| FAT32 | USB Drives |
| NTFS | Windows |
| ext4 | Linux |
| APFS | macOS |
| exFAT | USB / External Drives |

### Functions of File System

1. File Creation – Creating new files.
2. File Deletion – Removing files.
3. File Reading – Reading stored data.
4. File Writing – Writing data into files.
5. File Protection – Protecting files from unauthorized access.
6. Directory Management – Organizing files and folders.
7. Disk Space Management – Managing available storage space.

---

## 3. File Allocation Methods

**Definition:** File Allocation determines how files are stored in disk blocks.

There are three major file allocation methods.

### 3.1 Contiguous Allocation
<img width="1067" height="689" alt="image" src="https://github.com/user-attachments/assets/061738d3-477e-4006-99b5-d345d6ff1e2b" />

- File occupies consecutive disk blocks.
- Provides fast sequential and direct access.
- Suffers from external fragmentation.
- File expansion can be difficult.

**বাংলা:** একটি ফাইলের সব Block পাশাপাশি সংরক্ষণ করা হয়।

**Advantages:**
- Fast access.
- Simple implementation.

**Disadvantages:**
- External fragmentation.
- Difficult file expansion.

### 3.2 Linked Allocation

- Each file block contains a pointer to the next block.
- Blocks can be stored anywhere on the disk.
- No external fragmentation.
- Random access is slow.
<img width="1253" height="641" alt="image" src="https://github.com/user-attachments/assets/0a734c21-b3f7-49f2-bbf7-71fc20cbe8ff" />
<img width="902" height="649" alt="image" src="https://github.com/user-attachments/assets/7cce8623-d058-4216-9f8b-2ba0990264b4" />

**বাংলা:** প্রতিটি Block-এর সাথে পরবর্তী Block-এর Address বা Pointer যুক্ত থাকে।

**Advantages:**
- No external fragmentation.
- Easy file growth.

**Disadvantages:**
- Slow random access.
- Extra space required for pointers.

### 3.3 Indexed Allocation
<img width="937" height="660" alt="image" src="https://github.com/user-attachments/assets/03bc4573-b088-4ea4-b7e2-944b938b9485" />

- Uses an index block to store addresses of file blocks.
- Supports direct access.
- No external fragmentation.
- Requires additional space for index blocks.

**বাংলা:** একটি Index Block-এ ফাইলের অন্যান্য Block-এর Address সংরক্ষিত থাকে।

**Advantages:**
- Supports direct access.
- No external fragmentation.

**Disadvantages:**
- Extra storage required for index blocks.

### Comparison of File Allocation Methods

| Feature | Contiguous | Linked | Indexed |
|---|---|---|---|
| Storage | Consecutive | Linked blocks | Index block |
| Direct Access | Yes | No (standard) | Yes |
| External Fragmentation | Yes | No | No |
| Extra Pointer/Index | No | Yes | Yes |
| File Expansion | Difficult | Easy | Easy |

---
# Fragmentation in Operating System (OS)

## 1. What is Fragmentation?

**Definition:** Fragmentation is a memory or storage management problem where available space is wasted or divided into small pieces, reducing storage or memory efficiency.

**বাংলা:** কম্পিউটারের Memory বা Disk-এর জায়গা এমনভাবে নষ্ট বা ছোট ছোট অংশে বিভক্ত হয়ে যাওয়াকে Fragmentation বলে।

### Types of Fragmentation

There are two major types:

1. Internal Fragmentation
2. External Fragmentation

---

## 2. Internal Fragmentation

**Definition:** Internal Fragmentation occurs when allocated memory is larger than the requested memory, leaving unused space inside the allocated block.

**বাংলা:** কোনো Process-কে প্রয়োজনের চেয়ে বেশি Memory বরাদ্দ দিলে বরাদ্দকৃত Memory-এর ভিতরে যে অতিরিক্ত জায়গা অব্যবহৃত থাকে, তাকে Internal Fragmentation বলে।

### Example

Suppose:

- Allocated Memory = 100 KB
- Required Memory = 70 KB
- Wasted Memory = 30 KB

**Calculation:**

```text
Internal Fragmentation = Allocated Memory - Required Memory

                       = 100 - 70

                       = 30 KB
```

**Causes:**
- Fixed-size memory allocation.
- Fixed partitioning.
- Fixed-size allocation units.

**How to reduce it?**
- Use smaller allocation units.
- Use variable-size allocation where appropriate.

**Remember:** Internal Fragmentation = Wasted space INSIDE an allocated block.

---

## 3. External Fragmentation

**Definition:** External Fragmentation occurs when free memory is divided into small non-contiguous blocks, making it impossible to allocate a large continuous memory block even when the total free memory is sufficient.

**বাংলা:** Memory-এর খালি জায়গাগুলো ছোট ছোট বিচ্ছিন্ন অংশে বিভক্ত থাকায় পর্যাপ্ত মোট জায়গা থাকা সত্ত্বেও বড় একটি Continuous Memory Block পাওয়া যায় না। একে External Fragmentation বলে।

### Example

Suppose free memory blocks are:

- Block 1 = 10 KB
- Block 2 = 20 KB
- Block 3 = 15 KB

**Total Free Memory:**

```text
10 + 20 + 15 = 45 KB
```

A process requests 40 KB of continuous memory.

But the largest available free block is only 20 KB.

Therefore, allocation is not possible.

**Causes:**
- Variable-size memory allocation.
- Repeated memory allocation and deallocation.
- Non-contiguous free memory blocks.

**How to reduce it?**
- Compaction.
- Paging.
- Suitable memory allocation techniques.

**Remember:** External Fragmentation = Free space scattered OUTSIDE allocated blocks.

---

## 4. Internal vs External Fragmentation

| Feature | Internal Fragmentation | External Fragmentation |
|---|---|---|
| Wasted Space | Inside allocated block | Scattered free spaces |
| Main Cause | Fixed-size allocation | Variable-size allocation |
| Memory | Allocated but unused | Free but non-contiguous |
| Example | 30 KB wasted inside 100 KB block | 45 KB free but scattered |
| Solution | Smaller allocation units | Compaction / Paging |

---

## 5. What is Compaction?

**Definition:** Compaction is a memory management technique that moves processes to combine scattered free spaces into one large contiguous block.

**বাংলা:** Memory-তে ছড়িয়ে থাকা ছোট ছোট খালি জায়গাগুলো একত্র করে একটি বড় খালি জায়গা তৈরি করার প্রক্রিয়াকে Compaction বলে।

**Main Purpose:**
- Reduce External Fragmentation.
- Combine scattered free memory blocks.
- Create a large contiguous free memory block.

**Important:** Compaction reduces External Fragmentation but requires moving processes in memory.

---

## 6. What is Defragmentation?

**Definition:** Defragmentation is the process of rearranging fragmented files on a disk to improve storage organization and access efficiency.

**বাংলা:** Disk-এ ছড়িয়ে থাকা ফাইলের অংশগুলো পুনরায় সাজিয়ে রাখার প্রক্রিয়াকে Defragmentation বলে।

### Compaction vs Defragmentation

| Compaction | Defragmentation |
|---|---|
| Memory management technique | Disk/file organization technique |
| Combines scattered free memory | Rearranges fragmented files |
| Reduces external fragmentation | Improves disk file organization |
| Used in memory management | Mainly useful for HDDs |

**Note:** Traditional HDDs benefit from defragmentation. SSDs generally should not be manually defragmented because they use flash memory and work differently.

---

## 7. Relationship Between Paging and Fragmentation

**Definition of Paging:** Paging is a memory management technique that divides logical memory into fixed-size pages and physical memory into fixed-size frames.

**Important Points:**

- Paging eliminates External Fragmentation in physical memory allocation.
- Paging may cause Internal Fragmentation.
- The last page of a process may not be completely filled.

**Example:**

```text
Page Size = 4 KB
Process Size = 10 KB

Required Pages = 3

Allocated Memory = 3 × 4 = 12 KB

Internal Fragmentation = 12 - 10

                       = 2 KB
```

---


## 4. Disk Scheduling Algorithms

**Definition:** Disk Scheduling determines the order in which disk I/O requests are processed.

### Important Algorithms

| Algorithm | Full Form / Concept |
|---|---|
| FCFS | First Come First Serve |
| SSTF | Shortest Seek Time First |
| SCAN | Elevator Algorithm |
| C-SCAN | Circular SCAN |
| LOOK | SCAN without going to the disk end unnecessarily |
| C-LOOK | Circular LOOK |

# Memory Allocation Methods in Operating System (OS)

## 1. What is Memory Allocation?

**Definition:** Memory Allocation is the process of assigning available main memory (RAM) to processes so that they can execute.

**বাংলা:** Operating System যখন কোনো Process চালানোর জন্য RAM-এর জায়গা বরাদ্দ করে, সেই প্রক্রিয়াকে Memory Allocation বলে।

### Types of Memory Allocation

There are two major types:

1. Contiguous Memory Allocation
2. Non-Contiguous Memory Allocation

---

## 2. Contiguous Memory Allocation

**Definition:** In Contiguous Memory Allocation, each process is allocated a single continuous block of memory.

**বাংলা:** একটি Process-কে RAM-এর পাশাপাশি থাকা একটি নির্দিষ্ট Memory Block বরাদ্দ করা হয়।

### Types of Contiguous Allocation

#### A. Fixed Partitioning

- Memory is divided into fixed-size partitions.
- Each partition can hold one process.
- May cause Internal Fragmentation.
- Number of processes is limited by the number of partitions.

**বাংলা:** RAM-কে আগে থেকেই নির্দিষ্ট আকারের কয়েকটি Partition-এ ভাগ করা হয়।

#### B. Variable (Dynamic) Partitioning

- Partitions are created according to process requirements.
- Reduces Internal Fragmentation.
- May cause External Fragmentation.

**বাংলা:** Process-এর প্রয়োজন অনুযায়ী Memory Partition তৈরি করা হয়।

---

## 3. Non-Contiguous Memory Allocation

**Definition:** In Non-Contiguous Memory Allocation, a process is divided into smaller parts, and these parts are stored in different locations of physical memory.

**বাংলা:** একটি Process-কে ছোট ছোট অংশে ভাগ করে RAM-এর বিভিন্ন জায়গায় সংরক্ষণ করা হয়।

### Types of Non-Contiguous Allocation

#### A. Paging

**Definition:** Paging is a memory management technique that divides logical memory into fixed-size pages and physical memory into fixed-size frames.

**বাংলা:** Process-এর Logical Memory-কে Page এবং Physical Memory-কে Frame-এ ভাগ করা হয়।

**Important Points:**
- Pages and frames have the same size.
- Pages can be stored in different frames.
- Eliminates External Fragmentation.
- May cause Internal Fragmentation.

#### B. Segmentation

**Definition:** Segmentation is a memory management technique that divides a process into variable-sized logical segments.

**বাংলা:** Process-কে তার কাজ অনুযায়ী বিভিন্ন Logical Segment-এ ভাগ করা হয়।

**Examples:**
- Code Segment
- Data Segment
- Stack Segment

**Important Points:**
- Segments have variable sizes.
- Reflects the logical structure of a program.
- May cause External Fragmentation.

---

## 4. Memory Allocation Algorithms

Memory Allocation Algorithms are used to select an appropriate free memory block for a process.

There are four major algorithms:

### A. First Fit

**Definition:** First Fit allocates the first available memory block that is large enough for the process.

**বাংলা:** শুরু থেকে খুঁজে প্রথম যে Memory Block যথেষ্ট বড় পাওয়া যায়, সেটি বরাদ্দ করা হয়।

**Advantages:**
- Simple and fast.
- Requires less searching in many cases.

**Disadvantages:**
- Can cause External Fragmentation.
- Small free blocks may accumulate near the beginning.

### B. Best Fit

**Definition:** Best Fit allocates the smallest available memory block that is large enough for the process.

**বাংলা:** Process-এর জন্য যথেষ্ট বড় Block-গুলোর মধ্যে সবচেয়ে ছোট Block নির্বাচন করা হয়।

**Advantages:**
- Minimizes leftover space for an individual allocation.

**Disadvantages:**
- May create many small unusable free blocks.
- Can require searching many blocks.

### C. Worst Fit

**Definition:** Worst Fit allocates the largest available memory block to the process.

**বাংলা:** সবচেয়ে বড় Available Memory Block-টি Process-কে বরাদ্দ করা হয়।

**Advantages:**
- Leaves a relatively large remaining block.

**Disadvantages:**
- May waste large memory blocks.
- Can lead to external fragmentation.

### D. Next Fit

**Definition:** Next Fit is similar to First Fit, but searching starts from the location of the previous allocation.

**বাংলা:** First Fit-এর মতো, তবে আগের Allocation যেখানে শেষ হয়েছিল, সেখান থেকে খোঁজা শুরু হয়।

**Advantages:**
- Does not always restart searching from the beginning.
- Can reduce repeated searching near the beginning.

**Disadvantages:**
- Can cause External Fragmentation.
- May skip suitable blocks before the current search position.

### Comparison of Allocation Algorithms

| Algorithm | Selection Method |
|---|---|
| First Fit | First sufficient block |
| Best Fit | Smallest sufficient block |
| Worst Fit | Largest available block |
| Next Fit | First sufficient block from previous search position |

---

## 5. Numerical Example of Memory Allocation

Suppose available memory blocks are:

```text
100 KB, 500 KB, 200 KB, 300 KB, 600 KB
```

A process requests:

```text
Process Size = 212 KB
```

### First Fit

Selects the first block that is large enough.

```text
100 KB → Not suitable
500 KB → Selected

Remaining = 500 - 212 = 288 KB
```

### Best Fit

Selects the smallest block that is large enough.

```text
Suitable blocks = 500 KB, 300 KB, 600 KB

Selected = 300 KB

Remaining = 300 - 212 = 88 KB
```

### Worst Fit

Selects the largest available block.

```text
Largest block = 600 KB

Remaining = 600 - 212 = 388 KB
```

### Next Fit

Selects the first suitable block starting from the previous allocation position.

**Note:** The result depends on the previous search position.

<img width="849" height="229" alt="image" src="https://github.com/user-attachments/assets/1a48bee6-d35e-4811-9f35-e6aa4a9bfe77" />
<img width="892" height="394" alt="image" src="https://github.com/user-attachments/assets/151aa8a7-365d-46cf-b692-41cf2c1575a9" />
<img width="743" height="197" alt="image" src="https://github.com/user-attachments/assets/cc8d7525-d187-4841-bfaa-cbfee4ad4150" />
<img width="877" height="396" alt="image" src="https://github.com/user-attachments/assets/a1c1c9fb-79a9-4259-a9be-128eaa01498f" />

<img width="512" height="287" alt="image" src="https://github.com/user-attachments/assets/ae992287-5385-4936-8a05-7c7d46db0a7e" />


## 6. RAID Levels

**Definition:** RAID combines multiple physical disks to improve performance, reliability, or both.

| RAID Level | Technique | Main Feature |
|---|---|---|
| RAID 0 | Striping | High performance, no redundancy |
| RAID 1 | Mirroring | Data duplication |
| RAID 5 | Striping with distributed parity | Fault tolerance |
| RAID 6 | Striping with dual distributed parity | Can tolerate two disk failures |
| RAID 10 | Mirroring + Striping | Performance and redundancy |

### Important Points

- RAID 0 → No fault tolerance.
- RAID 1 → Mirroring.
- RAID 5 → Can tolerate one disk failure.
- RAID 6 → Can tolerate two disk failures.
- RAID 10 → Combines RAID 1 and RAID 0.

---

## 7. Disk Space Management

The operating system manages free and allocated disk blocks.

### Common Free Space Management Techniques

1. **Bit Vector (Bitmap):** Uses bits to represent free and allocated blocks.
2. **Linked List:** Free blocks are linked together.
3. **Grouping:** Stores addresses of multiple free blocks together.
4. **Counting:** Stores the starting address and number of consecutive free blocks.

---

## 8. Important Exam Differences

### HDD vs SSD

| HDD | SSD |
|---|---|
| Uses magnetic disks | Uses flash memory |
| Mechanical moving parts | No moving parts |
| Slower | Faster |
| Generally cheaper per GB | Generally more expensive per GB |
| More sensitive to physical shock | More shock-resistant |

### File vs Directory

| File | Directory |
|---|---|
| Stores data | Organizes files and subdirectories |
| Has a filename | Contains directory entries |
| Example: notes.txt | Example: Documents/ |

### Formatting vs Partitioning

- Partitioning → Dividing a disk into logical sections.
- Formatting → Creating a file system on a partition or volume.

---

<img width="1048" height="372" alt="image" src="https://github.com/user-attachments/assets/74ce5e71-ad64-4835-a67a-0457706aed36" />

# RAID (Redundant Array of Independent Disks)

## 1. What is RAID?

**RAID (Redundant Array of Independent Disks)** is a storage technology that combines multiple physical hard disks or SSDs into one logical storage unit to improve performance, reliability, data availability, or a combination of these.

**বাংলা:** RAID হলো এমন একটি প্রযুক্তি, যেখানে একাধিক Hard Disk বা SSD একসাথে ব্যবহার করে ডেটা সংরক্ষণ করা হয়। এর মাধ্যমে Storage Performance, Reliability এবং Availability বাড়ানো যায়।

### Why do we use RAID?

1. **Performance:** Faster data read/write operations.
2. **Redundancy:** Stores additional data for recovery.
3. **Fault Tolerance:** Allows the system to continue working after certain disk failures.
4. **Availability:** Helps maintain access to stored data.

---
# Types of RAID

RAID implementation is mainly classified into two types:

## 1. Hardware RAID
- Uses a dedicated RAID controller or RAID card.
- RAID operations are managed by the hardware controller.
- Usually has higher hardware costs.
- Generally reduces RAID processing workload on the host CPU.
- Examples: Dell PERC, HPE Smart Array.

## 2. Software RAID
- Managed by the Operating System without a dedicated RAID controller.
- Uses the host CPU and system resources.
- Less expensive and flexible.
- Examples: Linux `mdadm`, Windows Storage Spaces.

## Hardware RAID vs Software RAID

| Feature | Hardware RAID | Software RAID |
|---|---|---|
| Management | RAID Controller | Operating System |
| Dedicated Controller | Required | Not required |
| Cost | Higher | Lower |
| CPU Usage | Usually lower host CPU usage | Uses host CPU |
| Example | Dell PERC | Linux mdadm |


## 2. RAID Levels

### 2.1 RAID 0 – Striping

- Data is divided into blocks and distributed across multiple disks.
- Provides high read/write performance.
- No redundancy or fault tolerance.
- If one disk fails, the entire array's data may become unavailable.

**বাংলা:** ডেটাকে কয়েকটি ভাগে ভাগ করে একাধিক Disk-এ সংরক্ষণ করা হয়।

**Key Point:** RAID 0 = Striping = Performance, No Fault Tolerance.

Example:

```text
Disk 1       Disk 2
-------      -------
Block A1     Block A2
Block B1     Block B2
Block C1     Block C2
```
<img width="937" height="667" alt="image" src="https://github.com/user-attachments/assets/6ea79d6d-051c-4e37-b319-dd521e2fef86" />

### 2.2 RAID 1 – Mirroring

- Stores identical copies of data on two or more disks.
- Provides data redundancy.
- Can tolerate one disk failure in a two-disk mirror.
- Usable capacity of a two-disk mirror is 50% of total capacity.

**বাংলা:** একই ডেটার হুবহু কপি একাধিক Disk-এ সংরক্ষণ করা হয়।
<img width="960" height="598" alt="image" src="https://github.com/user-attachments/assets/bfde040a-1ecb-443d-a0a7-a9942956eb60" />

**Key Point:** RAID 1 = Mirroring = Data Redundancy.

Example:

```text
Disk 1       Disk 2
-------      -------
Block A      Block A
Block B      Block B
Block C      Block C
```

### 2.3 RAID 5 – Striping with Distributed Parity

- Requires at least 3 disks.
- Uses distributed parity.
- Can tolerate one disk failure.
- Provides a balance between performance, storage efficiency, and reliability.

**বাংলা:** RAID 5-এ একাধিক Disk-এ Data Striping করা হয় এবং Parity Information বিভিন্ন Disk-এ ভাগ করে রাখা হয়।
<img width="656" height="748" alt="image" src="https://github.com/user-attachments/assets/1928e671-b713-493d-b0ae-3eeaff4a2173" />
<img width="970" height="535" alt="image" src="https://github.com/user-attachments/assets/cc116f0e-0ea0-4289-8bcc-4dc9212b496c" />
<img width="1249" height="662" alt="image" src="https://github.com/user-attachments/assets/2caffc92-c865-4c11-a002-a63a1b120844" />

**Key Point:** RAID 5 = Distributed Parity = One Disk Failure Tolerance.

### 2.4 RAID 6 – Striping with Double Parity

- Requires at least 4 disks.
- Uses double distributed parity.
- Can tolerate two disk failures simultaneously.
- Offers more fault tolerance than RAID 5.

**বাংলা:** RAID 6-এ Double Parity ব্যবহার করা হয়, তাই একই সময়ে দুটি Disk নষ্ট হলেও ডেটা পুনরুদ্ধার করা সম্ভব।
<img width="1187" height="680" alt="image" src="https://github.com/user-attachments/assets/3d68e7b9-7446-4e80-af30-e63947629641" />

**Key Point:** RAID 6 = Double Parity = Two Disk Failure Tolerance.

### 2.5 RAID 10 (RAID 1+0) – Mirroring + Striping

- Requires at least 4 disks.
- Combines RAID 1 (Mirroring) and RAID 0 (Striping).
- Provides high performance and redundancy.
- Usable capacity is approximately 50% of total disk capacity.
- Can tolerate multiple disk failures if they do not affect both disks in the same mirror pair.

**বাংলা:** RAID 10 হলো RAID 1 এবং RAID 0-এর সমন্বয়। এতে Mirroring এবং Striping উভয় সুবিধা পাওয়া যায়।
<img width="1048" height="685" alt="image" src="https://github.com/user-attachments/assets/d8714d6e-7d30-428b-a4e6-f9edd8ceb138" />

**Key Point:** RAID 10 = Mirroring + Striping = Performance + Redundancy.

---
<img width="1179" height="384" alt="image" src="https://github.com/user-attachments/assets/8d65b790-2150-41a3-873f-224441f51eaa" />
<img width="1266" height="667" alt="image" src="https://github.com/user-attachments/assets/37c34702-2ba9-4691-8d1f-10ae14808564" />
<img width="1220" height="584" alt="image" src="https://github.com/user-attachments/assets/f697f2d5-52dd-4776-b426-77695011c26e" />
<img width="1139" height="560" alt="image" src="https://github.com/user-attachments/assets/5932220e-eed7-4b5b-98a6-75ddce66bb86" />
<img width="1197" height="600" alt="image" src="https://github.com/user-attachments/assets/9f9ba98b-5eb6-482d-b4f6-96a704ad37bf" />
<img width="1187" height="592" alt="image" src="https://github.com/user-attachments/assets/58346e37-ddd2-4061-9b9e-006e3e4ca2c2" />
<img width="1238" height="522" alt="image" src="https://github.com/user-attachments/assets/f8f123dd-ad7c-42e6-947c-3939ca15a2fa" />

## 3. RAID Comparison Table

| RAID Level | Minimum Disks | Technique | Disk Failure Tolerance |
|---|---:|---|---:|
| RAID 0 | 2 | Striping | 0 |
| RAID 1 | 2 | Mirroring | 1 (two-disk mirror) |
| RAID 5 | 3 | Distributed Parity | 1 |
| RAID 6 | 4 | Double Parity | 2 |
| RAID 10 | 4 | Mirroring + Striping | Depends on failed disks |

---

## 4. RAID Storage Capacity Calculation

Assume each disk has 1 TB capacity.

| RAID Level | Number of Disks | Usable Capacity |
|---|---:|---:|
| RAID 0 | 2 | 2 TB |
| RAID 1 | 2 | 1 TB |
| RAID 5 | 3 | 2 TB |
| RAID 6 | 4 | 2 TB |
| RAID 10 | 4 | 2 TB |

**Important Formulas:**

- RAID 0: `N × S`
- RAID 1 (two disks): `S`
- RAID 5: `(N - 1) × S`
- RAID 6: `(N - 2) × S`
- RAID 10: `(N / 2) × S` (with an even number of equal-sized disks)

Where:
- `N` = Number of disks
- `S` = Capacity of the smallest disk

---

## 5. Important RAID Terminology

### Striping
Dividing data into blocks and distributing them across multiple disks.

**বাংলা:** ডেটাকে কয়েকটি ভাগে ভাগ করে বিভিন্ন Disk-এ রাখা।

### Mirroring
Keeping identical copies of data on multiple disks.

**বাংলা:** একই ডেটার একাধিক কপি রাখা।

### Parity
Additional calculated information used to reconstruct lost data after a disk failure.

**বাংলা:** Disk নষ্ট হলে হারানো ডেটা পুনরুদ্ধারের জন্য ব্যবহৃত অতিরিক্ত গণনাকৃত তথ্য।

### Redundancy
Keeping additional copies or information to protect against data loss.

**বাংলা:** ডেটা সুরক্ষার জন্য অতিরিক্ত কপি বা তথ্য রাখা।

### Fault Tolerance
The ability of a system to continue operating despite the failure of one or more components.

**বাংলা:** কোনো Component নষ্ট হলেও System চালু রাখার সক্ষমতা।

---

## 6. Important Differences

### RAID 0 vs RAID 1

| RAID 0 | RAID 1 |
|---|---|
| Uses Striping | Uses Mirroring |
| High performance | Data redundancy |
| No fault tolerance | Can tolerate one disk failure in a two-disk mirror |
| Uses full combined capacity | Uses approximately 50% capacity |

### RAID 5 vs RAID 6

| RAID 5 | RAID 6 |
|---|---|
| Minimum 3 disks | Minimum 4 disks |
| Single parity | Double parity |
| Tolerates 1 disk failure | Tolerates 2 disk failures |
| More usable capacity | Less usable capacity |

### RAID 10 vs RAID 5

| RAID 10 | RAID 5 |
|---|---|
| Mirroring + Striping | Striping + Parity |
| Minimum 4 disks | Minimum 3 disks |
| Approximately 50% capacity | Approximately (N-1) × S |
| Good write performance | Parity calculation adds write overhead |

---

## 7. Important IT Job Exam Questions (MCQ)

**Q1. Which RAID level provides high performance but no fault tolerance?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 6

**Answer: A. RAID 0**

Explanation: RAID 0 uses Striping without redundancy.

**Q2. Which RAID level uses Mirroring?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 6

**Answer: B. RAID 1**

**Q3. What is the minimum number of disks required for RAID 5?**

- A. 2
- B. 3
- C. 4
- D. 5

**Answer: B. 3**

**Q4. Which RAID level can tolerate two disk failures simultaneously?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 6

**Answer: D. RAID 6**

**Q5. Which RAID level combines Mirroring and Striping?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 10

**Answer: D. RAID 10**

**Q6. Which RAID level uses Distributed Parity?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 10

**Answer: C. RAID 5**

**Q7. What is the usable capacity of RAID 5 with four 1 TB disks?**

- A. 1 TB
- B. 2 TB
- C. 3 TB
- D. 4 TB

**Answer: C. 3 TB**

Explanation: `(N - 1) × S = (4 - 1) × 1 = 3 TB`.

**Q8. Which RAID level provides double parity?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 6

**Answer: D. RAID 6**

---

## 8. Quick Revision for IT Job Exams

| RAID | Remember |
|---|---|
| RAID 0 | Striping – Performance |
| RAID 1 | Mirroring – Redundancy |
| RAID 5 | Distributed Single Parity – 1 Disk Failure |
| RAID 6 | Double Parity – 2 Disk Failures |
| RAID 10 | Mirroring + Striping |

### Important Note

**RAID is NOT a replacement for Backup.**

RAID protects against certain disk failures, but it does not protect against accidental deletion, ransomware, or disasters.

**Exam Answer:** RAID improves storage performance and/or reliability by combining multiple physical disks into one logical storage unit.
