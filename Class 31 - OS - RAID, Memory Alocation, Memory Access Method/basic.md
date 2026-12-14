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

### Explanation

**1. FCFS (First Come First Serve)**
- Requests are served in arrival order.
- Simple but may cause high seek time.

**2. SSTF (Shortest Seek Time First)**
- Selects the request closest to the current head position.
- Reduces average seek time.
- May cause starvation.

**3. SCAN (Elevator Algorithm)**
- Disk head moves in one direction, serving requests.
- Then reverses direction.

**4. C-SCAN (Circular SCAN)**
- Services requests in one direction only.
- After reaching the end, returns to the beginning.

**5. LOOK**
- Similar to SCAN.
- Reverses direction at the last pending request instead of going to the physical disk end.

**6. C-LOOK**
- Similar to C-SCAN.
- Jumps from the last pending request to the first pending request.

---

## 5. Important Storage Concepts

| Concept | Definition |
|---|---|
| Fragmentation | Data or free space becomes divided into scattered parts. |
| Defragmentation | Rearranging fragmented data on a disk. |
| Sector | Smallest physical addressable unit on a traditional HDD. |
| Block | Unit of data allocation by a file system. |
| Cluster | Group of sectors used as an allocation unit. |
| RAID | Redundant Array of Independent Disks. |
| Partition | Logical division of a physical storage device. |
| Mounting | Making a file system accessible to the OS. |
| Journaling | Recording file system changes in a journal before applying them. |
| Swap Space | Disk space used as an extension of RAM. |

### Types of Fragmentation

**1. Internal Fragmentation**
- Wasted space inside an allocated memory or storage block.

**2. External Fragmentation**
- Free space exists in small scattered areas.

**Remember:**
- Contiguous allocation → External fragmentation.
- Fixed-size allocation → May cause internal fragmentation.

---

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


