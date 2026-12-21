<img width="905" height="453" alt="image" src="https://github.com/user-attachments/assets/3f484feb-648a-4e74-a36e-001417f628b1" />

<img width="925" height="451" alt="image" src="https://github.com/user-attachments/assets/5a44cbec-0e47-4ba2-baaa-a4f001db4f9d" />

```
dff
```
## Fixed Partitioning causes Internal Fragmentation.

<img width="740" height="665" alt="image" src="https://github.com/user-attachments/assets/95b15d8f-01dc-4e84-8e88-33b1b61123b9" />
# Variable Partitioning (Dynamic Partitioning) in Operating System

## 1. Definition

Variable Partitioning is a memory management technique in which main memory (RAM) is divided into multiple  partitions according to the memory requirements of processes.

**বাংলা:** Process-এর প্রয়োজন অনুযায়ী RAM-এ বিভিন্ন সাইজের Partition তৈরি করা হয়। আগে থেকে Partition-এর Size নির্দিষ্ট থাকে না।

<img width="644" height="523" alt="image" src="https://github.com/user-attachments/assets/47b5f22f-dd6b-48f3-a4d3-982068940db6" />

## 2. Working Process

1. A process requests memory.
2. The OS searches for a suitable free memory block.
3. The OS allocates the required memory.
4. When the process finishes, its memory is released.
5. The released memory becomes available for other processes.


<img width="723" height="574" alt="image" src="https://github.com/user-attachments/assets/87979968-b01c-42d8-a06b-3a22fb29c138" />

<img width="732" height="552" alt="image" src="https://github.com/user-attachments/assets/c48d4b50-1b24-440f-9842-aca92632dea9" />

<img width="697" height="662" alt="image" src="https://github.com/user-attachments/assets/e72dd8a7-5b72-4374-84be-50de1ef3fac8" />
<img width="727" height="730" alt="image" src="https://github.com/user-attachments/assets/4f049e35-883b-4c3c-9903-3d3e72b45d89" />
<img width="670" height="365" alt="image" src="https://github.com/user-attachments/assets/0056e7c6-c27c-4017-b4e9-2c7e51c7cc77" />
<img width="725" height="490" alt="image" src="https://github.com/user-attachments/assets/56bdc82f-3cea-4f99-8acc-a6474fb888d9" />
<img width="663" height="660" alt="image" src="https://github.com/user-attachments/assets/457b36b6-33f1-4cf4-ba83-5dc3a88b11af" />
<img width="930" height="481" alt="image" src="https://github.com/user-attachments/assets/0fc0c43e-dde5-4e7d-a6b7-8c383c351d5e" />

<img width="931" height="493" alt="image" src="https://github.com/user-attachments/assets/a1210d63-1a58-4e56-8a5c-50aa3e2c947d" />
# Paging in Operating System (OS)

## 1. Definition

Paging is a **non-contiguous memory management technique** in which a process is divided into fixed-size blocks called **Pages**, and physical memory (RAM) is divided into equal-size blocks called **Frames**.

### বাংলা:
Paging হলো এমন একটি Memory Management Technique, যেখানে একটি Process-কে সমান আকারের ছোট ছোট অংশে ভাগ করা হয়, যেগুলোকে Page বলে। অন্যদিকে, RAM-কে একই আকারের অংশে ভাগ করা হয়, যেগুলোকে Frame বলে।

## 2. Important Terminology

| Term | Definition |
|---|---|
| Page | Fixed-size block of Virtual Memory |
| Frame | Fixed-size block of Physical Memory (RAM) |
| Page Table | Maps Pages to Frames |
| Page Number | Identifies a Page |
| Frame Number | Identifies a Frame |
| Page Offset | Specifies the location within a Page |

**Important:** Page Size = Frame Size.

## 3. How Paging Works

1. A process is divided into fixed-size Pages.
2. Physical memory (RAM) is divided into equal-size Frames.
3. Pages are loaded into available Frames.
4. Pages can be stored in non-contiguous locations in RAM.
5. The Operating System maintains a Page Table.
6. The Page Table maps Page Numbers to Frame Numbers.

### Example

Suppose:
- Process Size = 16 KB
- Page Size = 4 KB
- Frame Size = 4 KB

Number of Pages:

Number of Pages = Process Size / Page Size

= 16 / 4 = 4 Pages

### Page Table Example

| Page Number | Frame Number |
|---|---|
| 0 | 2 |
| 1 | 6 |
| 2 | 0 |
| 3 | 4 |

Here, Pages are stored in different physical Frames.

## 4. Logical Address and Physical Address

A Logical Address consists of two parts:

1. Page Number (p)
2. Page Offset (d)

**Logical Address = Page Number + Page Offset**

The Page Table maps the Page Number to a Frame Number.

**Physical Address = Frame Number + Page Offset**

## 5. Fragmentation in Paging

Paging eliminates External Fragmentation but may cause Internal Fragmentation.

### Internal Fragmentation

Unused memory inside the allocated Page.

Example:
- Process Size = 10 KB
- Page Size = 4 KB
- Required Pages = 3
- Allocated Memory = 12 KB
- Internal Fragmentation = 2 KB

### External Fragmentation

Paging eliminates External Fragmentation because Pages can be allocated to non-contiguous Frames.

## 6. Advantages of Paging

1. Eliminates External Fragmentation.
2. Supports Non-contiguous Memory Allocation.
3. Improves Memory Utilization.
4. Supports Virtual Memory.
5. No need for a large contiguous free memory block.

## 7. Disadvantages of Paging

1. Internal Fragmentation may occur.
2. Page Table requires additional memory.
3. Address translation creates overhead.
4. Page Faults may reduce system performance.

## 8. Paging vs Segmentation

| Feature | Paging | Segmentation |
|---|---|---|
| Division | Fixed-size | Variable-size |
| Unit | Page | Segment |
| Physical memory unit | Frame | Segment allocation |
| Fragmentation | Internal | External |
| Basis | Memory management | Logical structure |

## 9. Important Formulas

**Number of Pages:**

Ceiling(Process Size / Page Size)

**Allocated Memory:**

Number of Pages × Page Size

**Internal Fragmentation:**

Allocated Memory − Process Size
<img width="739" height="767" alt="image" src="https://github.com/user-attachments/assets/6d70f0d9-a3c3-4196-a7dd-81832e8fa525" />
<img width="677" height="751" alt="image" src="https://github.com/user-attachments/assets/853a1084-792e-4f70-bc8a-48289481c34e" />

## Logical address is process addresss it generated by cpu.
```
logical address is 4000kb it means process address or size is 4000kb
```
## physical address is RAM addresss it generated by RAM .
```
physical address is 4000kb it means RAM address or size is 4000kb.

```
<img width="583" height="191" alt="image" src="https://github.com/user-attachments/assets/59ea83da-d9df-4ebe-92be-97cd70cc906b" />
<img width="942" height="509" alt="image" src="https://github.com/user-attachments/assets/0354a426-04d1-415c-9134-aaad4c1700a7" />

## 10. Important IT Job Exam Questions

1. Which memory management technique divides a process into fixed-size blocks?
   - Answer: Paging.

2. What is a fixed-size block of virtual memory called?
   - Answer: Page.

3. What is a fixed-size block of physical memory called?
   - Answer: Frame.

4. Which data structure maps pages to frames?
   - Answer: Page Table.

5. Does Paging cause External Fragmentation?
   - Answer: No.

6. Which fragmentation may occur in Paging?
   - Answer: Internal Fragmentation.

7. Are Page Size and Frame Size equal?
   - Answer: Yes.

8. Which memory allocation technique supports non-contiguous allocation?
   - Answer: Paging.

## 11. Key Points to Remember

- Paging = Non-contiguous Memory Allocation.
- Process → Pages.
- RAM → Frames.
- Page Size = Frame Size.
- Page Table → Maps Pages to Frames.
- Paging eliminates External Fragmentation.
- Paging may cause Internal Fragmentation.
- Paging supports Virtual Memory.
<img width="1098" height="646" alt="image" src="https://github.com/user-attachments/assets/6d02ed22-360b-44a4-804f-1aad9dc8a549" />
<img width="1361" height="721" alt="image" src="https://github.com/user-attachments/assets/4b39a8b7-e60e-4813-8b89-5bae295f99a1" />
<img width="924" height="174" alt="image" src="https://github.com/user-attachments/assets/640caf04-3111-4f7b-96f9-e603b8e1b2d7" />
# Paging in Operating System – Address Space Calculation

## 1. Address Space

Address Space means the total number of memory locations that can be addressed.

**Formula:**

\[
Address\ Space = 2^n
\]

Here, `n` = Number of address bits.

### Example 1: Physical Address Space

Given:
- Physical Address = 12 bits

Calculation:

\[
2^{12}=4096\ words
\]

\[
=4K\ words
\]

**Answer: Physical Address Space = 4K words**

### Example 2: Logical Address Space

Given:
- Logical Address = 13 bits

Calculation:

\[
2^{13}=8192\ words
\]

\[
=8K\ words
\]

**Answer: Logical Address Space = 8K words**

> Note: 1K = 1024 words.

---

## 2. Page Size and Frame Size

Given:

- Page Size = 1K words
- Frame Size = 1K words

\[
1K=1024=2^{10}
\]

Therefore:

- Page Size = 1024 words
- Frame Size = 1024 words
- Offset Bits = 10 bits

**Important:** Page Size and Frame Size are always equal in Paging.

---

## 3. Number of Pages

Number of Pages means the total number of pages in Logical Memory.

**Formula:**

<img width="640" height="290" alt="image" src="https://github.com/user-attachments/assets/2d92fd59-6541-43b7-9d94-f5f438035649" />


**Answer: Total Pages = 8**

### Page Number Bits

\[
Page\ Number\ Bits=\log_2(8)=3
\]

---

## 4. Number of Frames

Number of Frames means the total number of frames in Physical Memory.

**Formula:**
<img width="705" height="271" alt="image" src="https://github.com/user-attachments/assets/9f65f19b-fc89-4823-b69f-1c4c6b220269" />


**Answer: Total Frames = 4**

### Frame Number Bits

\[
Frame\ Number\ Bits=\log_2(4)=2
\]

---

## 5. Logical Address Structure

Given:
- Logical Address = 13 bits
- Page Number = 3 bits
- Page Offset = 10 bits

\[
13=3+10
\]

| Page Number | Page Offset |
|---|---|
| 3 bits | 10 bits |

**Logical Address = Page Number + Offset**

---

## 6. Physical Address Structure

Given:
- Physical Address = 12 bits
- Frame Number = 2 bits
- Frame Offset = 10 bits

\[
12=2+10
\]

| Frame Number | Offset |
|---|---|
| 2 bits | 10 bits |

**Physical Address = Frame Number + Offset**

---

<img width="761" height="579" alt="image" src="https://github.com/user-attachments/assets/c0170180-4712-4444-a656-403831ed1899" />

<img width="477" height="386" alt="image" src="https://github.com/user-attachments/assets/041bc07d-221a-46f6-9149-f2d0e83f6a95" />

<img width="836" height="321" alt="image" src="https://github.com/user-attachments/assets/3feacdf3-198d-4a27-835d-3880fff26f32" />
<img width="815" height="425" alt="image" src="https://github.com/user-attachments/assets/21e4f495-5a13-41c2-ba34-46c29cd8bd41" />

<img width="700" height="438" alt="image" src="https://github.com/user-attachments/assets/9aa9b754-9bab-49cb-8b79-4be849f65fa5" />
<img width="736" height="486" alt="image" src="https://github.com/user-attachments/assets/0cb745ab-b6cc-40e5-9202-70604df44e59" />
<img width="668" height="452" alt="image" src="https://github.com/user-attachments/assets/1d4f833e-dd1c-4436-a60c-17a2180cf382" />
<img width="735" height="572" alt="image" src="https://github.com/user-attachments/assets/a37a6e0c-cd5d-4d95-a0c8-8fcba43b082a" />
<img width="727" height="261" alt="image" src="https://github.com/user-attachments/assets/aff56d65-8502-4aa8-b777-fec093f2d68c" />

<img width="676" height="391" alt="image" src="https://github.com/user-attachments/assets/5d4ffa9f-249d-4284-91b8-fb6147343599" />

<img width="1171" height="321" alt="image" src="https://github.com/user-attachments/assets/8876285f-39a5-44a7-9c5e-cc8966e83a3d" />
<img width="945" height="472" alt="image" src="https://github.com/user-attachments/assets/2fff20ec-ba9e-4259-a000-1b47d034103d" />
# Segmentation in Operating System (OS)

## 1. What is Segmentation?

Segmentation is a memory management technique in which a process is divided into different variable-sized logical parts called **segments**.

বাংলায়: একটি Process-কে তার Logical Structure অনুযায়ী বিভিন্ন ছোট ছোট অংশে ভাগ করাকে Segmentation বলে।

<img width="842" height="434" alt="image" src="https://github.com/user-attachments/assets/a9c73449-4d29-4a53-bf45-fa7304c0d8f8" />

## 2. Types of Segments

A process can be divided into the following segments:

1. **Code Segment:** Stores program instructions.
2. **Data Segment:** Stores global and static variables.
3. **Stack Segment:** Stores local variables and function calls.
4. **Heap Segment:** Stores dynamically allocated memory.

## 3. How Segmentation Works

Each segment has two important components:

- **Base:** Starting physical memory address of a segment.
- **Limit:** Size or length of a segment.

### Example: Segment Table

| Segment | Base | Limit |
|---|---:|---:|
| Code | 1000 | 400 |
| Data | 2000 | 300 |
| Stack | 3000 | 500 |

Suppose:

- Segment Number = 1
- Offset = 100

**Physical Address = Base + Offset**

= 2000 + 100

= **2100**

Condition: Offset must be smaller than the Limit.

If Offset >= Limit, a segmentation fault (addressing error) occurs.

## 4. Advantages of Segmentation

1. Supports logical division of programs.
2. Provides memory protection.
3. Allows sharing of code and data.
4. Segments can grow independently.

## 5. Disadvantages of Segmentation

1. Causes External Fragmentation.
2. Memory allocation is complex.
3. May require memory compaction.

## 6. Segmentation vs Paging

| Paging | Segmentation |
|---|---|
| Divides process into fixed-size pages. | Divides process into variable-size segments. |
| Page size is fixed. | Segment size is variable. |
| Based on fixed-size memory blocks. | Based on logical program structure. |
| Causes Internal Fragmentation. | Causes External Fragmentation. |
| Uses Page Table. | Uses Segment Table. |

<img width="846" height="418" alt="image" src="https://github.com/user-attachments/assets/08fa67d5-d6c1-484b-a6cd-12e4ae655a77" />

<img width="997" height="624" alt="image" src="https://github.com/user-attachments/assets/615aee32-5772-4cc1-a8c0-625ba8494dee" />
<img width="777" height="237" alt="image" src="https://github.com/user-attachments/assets/324433d8-9ee3-4840-9e56-9f3b4e7a963a" />

<img width="822" height="550" alt="image" src="https://github.com/user-attachments/assets/42fba7b2-24fe-4d1a-bda1-9d08037a5bcf" />
<img width="755" height="362" alt="image" src="https://github.com/user-attachments/assets/2bec5346-8044-4875-b68b-92f165602410" />


# Translation Lookaside Buffer (TLB) in Operating System

## 1. What is TLB?
<img width="852" height="472" alt="image" src="https://github.com/user-attachments/assets/12372d9d-4cfd-4024-8e0d-57c2df7b993c" />

**Translation Lookaside Buffer (TLB)** is a small, high-speed cache memory inside the Memory Management Unit (MMU) that stores recently used Page Table Entries (PTEs).

**বাংলায়:** TLB হলো একটি ছোট ও দ্রুতগতির memory, যেখানে সম্প্রতি ব্যবহৃত Page Number এবং Frame Number সংরক্ষণ করা হয়। এটি বারবার Page Table access করার প্রয়োজন কমায়।

## 2. Why is TLB Used?

In paging, the CPU generates a logical address (virtual address), which needs to be translated into a physical address.

Without TLB:
- CPU generates a logical address.
- Accesses the Page Table in main memory.
- Gets the corresponding Frame Number.
- Accesses the actual data in main memory.

This requires two memory accesses (assuming a single-level page table).

**With TLB:** Recently used page table entries are stored in TLB, reducing address translation time.

## 3. How Does TLB Work?
<img width="533" height="348" alt="image" src="https://github.com/user-attachments/assets/548215ca-d32f-40a7-bd06-54ed67b497d4" />

There are two situations:

### A. TLB Hit
- CPU searches for the Page Number in TLB.
- If found, TLB returns the corresponding Frame Number.
- The physical address is generated.
- Main memory is accessed to retrieve the data.

### B. TLB Miss
- CPU searches for the Page Number in TLB.
- If not found, the MMU accesses the Page Table in main memory.
- The corresponding Frame Number is retrieved.
- The TLB may be updated with the new entry.
- Main memory is accessed to retrieve the data.

## 4. TLB Hit vs TLB Miss

| TLB Hit | TLB Miss |
|---|---|
| Page Number found in TLB | Page Number not found in TLB |
| Faster address translation | Slower address translation |
| No Page Table access required | Page Table access required |
| Less memory access time | More memory access time |

**Note:** TLB Miss does not necessarily mean Page Fault. If the page is present in RAM, the Page Table can provide its frame number.

## 5. TLB Effective Access Time (EAT)

### Formula

EAT = h × (T + M) + (1 - h) × (T + 2M)

Where:

- h = TLB Hit Ratio
- T = TLB Access Time
- M = Main Memory Access Time

### Example

Given:
- TLB Access Time = 10 ns
- Memory Access Time = 100 ns
- TLB Hit Ratio = 80% = 0.8

Calculation:

EAT = 0.8 × (10 + 100) + 0.2 × (10 + 200)

EAT = 0.8 × 110 + 0.2 × 210

EAT = 88 + 42

**EAT = 130 ns**
<img width="997" height="632" alt="image" src="https://github.com/user-attachments/assets/ebeb7904-0d5f-41ba-8731-b1586c1e20fd" />

<img width="526" height="366" alt="image" src="https://github.com/user-attachments/assets/ca439932-6928-4614-8caa-a16feb57fe59" />
<img width="852" height="472" alt="image" src="https://github.com/user-attachments/assets/9136b193-04fc-4fde-a2b1-8d1a5be08923" />
<img width="880" height="669" alt="image" src="https://github.com/user-attachments/assets/acb28813-27e9-4894-baab-f4c3f0e80a7f" />
<img width="664" height="527" alt="image" src="https://github.com/user-attachments/assets/84f56f22-c2ae-4e4a-9a22-b8ee0296686f" />
<img width="752" height="572" alt="image" src="https://github.com/user-attachments/assets/b937e0d0-ec07-414d-8b11-22482b01e8db" />

<img width="820" height="366" alt="image" src="https://github.com/user-attachments/assets/6e175319-11d3-4374-9e7c-6454e44fa9b8" />

<img width="782" height="681" alt="image" src="https://github.com/user-attachments/assets/32c38fe1-a218-4c69-9b1e-fd78c4507769" />

## 6. Important Terms

| Term | Meaning |
|---|---|
| TLB | Translation Lookaside Buffer |
| MMU | Memory Management Unit |
| TLB Hit | Page Number found in TLB |
| TLB Miss | Page Number not found in TLB |
| Hit Ratio | Percentage of successful TLB searches |
| EAT | Effective Access Time |
| PTE | Page Table Entry |

## 7. Advantages of TLB

1. Reduces address translation time.
2. Reduces frequent Page Table accesses.
3. Improves memory access performance.
4. Makes virtual memory translation faster.

## 8. TLB vs Page Table

| TLB | Page Table |
|---|---|
| Small and fast cache | Data structure in memory |
| Stores recently used entries | Stores page-to-frame mappings |
| Usually implemented using associative memory | Usually stored in main memory |
| Faster access | Comparatively slower access |

## 9. Important MCQ for IT Job Exams

**Q1. What is the main purpose of TLB?**

Answer: To reduce virtual-to-physical address translation time.

**Q2. TLB is associated with which component?**

Answer: MMU (Memory Management Unit).

**Q3. What happens during a TLB Hit?**

Answer: The required Page Number is found in TLB.

**Q4. What happens during a TLB Miss?**

Answer: The MMU accesses the Page Table to find the corresponding Frame Number.

**Q5. Does TLB Miss always cause a Page Fault?**

Answer: No. TLB Miss and Page Fault are different conditions.

<img width="881" height="460" alt="image" src="https://github.com/user-attachments/assets/b5dd35dd-6def-4923-b50c-ac034cf4b73b" />

# Cache Memory in Operating System

## 1. What is Cache Memory?

**Cache Memory** is a small, high-speed memory located inside or close to the CPU that stores frequently used data and instructions to reduce memory access time.

**বাংলা:** Cache Memory হলো CPU-এর কাছাকাছি থাকা ছোট ও দ্রুতগতির Memory, যেখানে বারবার ব্যবহৃত Data ও Instructions সংরক্ষণ করা হয়।

## 2. Why is Cache Memory Used?

- CPU is much faster than RAM.
- Cache reduces the speed gap between CPU and RAM.
- It reduces average memory access time.
- It improves overall system performance.

**Main Purpose:** To provide frequently used data to the CPU quickly.

## 3. How Does Cache Memory Work?

There are two situations:

### A. Cache Hit
- CPU searches for data in Cache.
- Requested data is found in Cache.
- CPU gets data quickly.
- RAM access is not required for that request.

### B. Cache Miss
- CPU searches for data in Cache.
- Requested data is not found.
- Data is retrieved from a lower memory level, usually RAM.
- The data may be copied into Cache for future use.

## 4. Types of Cache Memory

Modern CPUs generally have three levels of cache.

### L1 Cache (Level 1)
- Closest to the CPU core.
- Smallest capacity.
- Fastest cache memory.
- Usually dedicated to each CPU core.

### L2 Cache (Level 2)
- Larger than L1 Cache.
- Slower than L1 Cache.
- Usually dedicated to a CPU core.

### L3 Cache (Level 3)
- Larger than L2 Cache.
- Slower than L1 and L2 Cache.
- Often shared among multiple CPU cores.

### Comparison of L1, L2 and L3
<img width="571" height="238" alt="image" src="https://github.com/user-attachments/assets/3ebbea06-b4d7-4596-bb4b-c2ab3b552d83" />

| Feature | L1 | L2 | L3 |
|---|---|---|---|
| Speed | Fastest | Medium | Slowest |
| Size | Smallest | Medium | Largest |
| Location | CPU Core | On/near Core | Often Shared |
| Capacity | Lowest | Medium | Highest |

**Remember:** L1 > L2 > L3 in speed.

## 5. Cache Hit vs Cache Miss

| Cache Hit | Cache Miss |
|---|---|
| Data found in Cache | Data not found in Cache |
| Faster access | Slower access |
| No RAM access needed for that request | Lower memory level must be accessed |

## 6. Cache Hit Ratio and Miss Ratio

### Cache Hit Ratio

The percentage of memory requests successfully found in Cache.

Formula:

Hit Ratio = Cache Hits / Total Requests

### Cache Miss Ratio

The percentage of memory requests not found in Cache.

Formula:

Miss Ratio = 1 - Hit Ratio

### Example

Given:
- Total Requests = 100
- Cache Hits = 80
- Cache Misses = 20

Hit Ratio:

= 80 / 100

= 0.8 = 80%

Miss Ratio:

= 1 - 0.8

= 0.2 = 20%

## 7. Effective Access Time (EAT)

### Formula
<img width="669" height="329" alt="image" src="https://github.com/user-attachments/assets/329b05b3-1b72-44a8-8ad7-315e6652694b" />

EAT = h × C + (1 - h) × (C + M)

Where:
- h = Cache Hit Ratio
- C = Cache Access Time
- M = Main Memory Access Time

### Example

Given:
- Cache Access Time = 5 ns
- Main Memory Access Time = 100 ns
- Cache Hit Ratio = 80% = 0.8

Calculation:

EAT = 0.8 × 5 + (1 - 0.8) × (5 + 100)

= 0.8 × 5 + 0.2 × 105

= 4 + 21

**EAT = 25 ns**

Note: This formula assumes sequential cache lookup followed by one RAM access on a cache miss.
<img width="835" height="335" alt="image" src="https://github.com/user-attachments/assets/d79286dd-fd04-4cdb-b88a-734280c97437" />
<img width="866" height="527" alt="image" src="https://github.com/user-attachments/assets/5949ff62-1025-431e-ac74-8ade65916c7d" />
<img width="973" height="722" alt="image" src="https://github.com/user-attachments/assets/e61377b4-71df-46e0-a92d-da32abe4b090" />
<img width="686" height="500" alt="image" src="https://github.com/user-attachments/assets/1fe9672e-3103-4407-9b8d-d13fd2668d1e" />
<img width="652" height="499" alt="image" src="https://github.com/user-attachments/assets/af625c7d-da91-4fa2-b7c0-d77d29aab02f" />
<img width="888" height="613" alt="image" src="https://github.com/user-attachments/assets/9ec897f2-545f-4986-b96f-dd8b5d97a521" />


## 8. Cache Memory vs RAM

| Cache Memory | RAM |
|---|---|
| Very high speed | Comparatively slower |
| Small capacity | Larger capacity |
| More expensive per bit | Cheaper per bit |
| Stores frequently used data | Stores currently running programs and data |
| Generally uses SRAM | Generally uses DRAM |

## 9. Types of Locality of Reference

Locality of Reference means a program tends to access the same or nearby memory locations repeatedly.

### A. Temporal Locality

Recently accessed data is likely to be accessed again.

Example: A loop variable used repeatedly.

### B. Spatial Locality

Nearby memory locations are likely to be accessed soon.

Example: Accessing consecutive elements of an array.

### C. Sequential Locality

Instructions or data are accessed in sequence.

Example: Executing instructions one after another.

## 10. Important Cache Concepts

| Term | Meaning |
|---|---|
| Cache Hit | Requested data found in Cache |
| Cache Miss | Requested data not found in Cache |
| Hit Ratio | Percentage of successful Cache searches |
| Miss Ratio | Percentage of unsuccessful Cache searches |
| Cache Line | Fixed-size block of data transferred between memory and cache |
| Cache Coherence | Maintaining data consistency across multiple CPU caches |
| Locality of Reference | Tendency to access the same or nearby memory locations |

## 11. Cache Mapping Techniques

Cache mapping determines where a block of main memory can be placed in Cache.

### A. Direct Mapping
Each main memory block maps to exactly one specific cache line.

### B. Fully Associative Mapping
A main memory block can be placed in any cache line.

### C. Set-Associative Mapping
A main memory block maps to a particular set but can occupy any line within that set.

## 12. Advantages of Cache Memory

1. Reduces memory access time.
2. Improves CPU performance.
3. Reduces frequent RAM accesses.
4. Provides faster access to frequently used data.
5. Helps reduce the CPU-RAM speed gap.

## 13. Important MCQ for IT Job Exams

**Q1. Which cache level is the fastest?**

Answer: L1 Cache.

**Q2. Which technology is generally used in CPU Cache?**

Answer: SRAM (Static Random Access Memory).

**Q3. What is the main purpose of Cache Memory?**

Answer: To reduce average memory access time.

**Q4. What is Cache Hit?**

Answer: When requested data is found in Cache Memory.

**Q5. What is Cache Miss?**

Answer: When requested data is not found in Cache Memory.

**Q6. What is Temporal Locality?**

Answer: Recently accessed data is likely to be accessed again.

**Q7. What is Spatial Locality?**

Answer: Nearby memory locations are likely to be accessed soon.

**Q8. Which is generally larger: L1 or L3 Cache?**

Answer: L3 Cache.

**Q9. Which RAM technology is generally used for Cache?**

Answer: SRAM.

**Q10. What is Cache Coherence?**

Answer: Maintaining consistent data across multiple caches.

# Cache Mapping Techniques in Operating System

## 1. What is Cache Mapping?

**Cache Mapping** is a technique that determines how blocks of data from Main Memory (RAM) are placed into Cache Memory.

**বাংলা:** Main Memory-এর কোন Data Block Cache Memory-এর কোথায় সংরক্ষণ হবে, তা নির্ধারণ করার পদ্ধতিকে Cache Mapping বলে।
<img width="821" height="455" alt="image" src="https://github.com/user-attachments/assets/f66b360a-84ab-40ba-94fd-64ac8e93ca71" />

**Main Purpose:**
- Efficiently utilize Cache Memory.
- Reduce Cache Misses.
- Improve memory access performance.

## 2. Types of Cache Mapping Techniques

There are three main Cache Mapping Techniques:

1. Direct Mapping
2. Fully Associative Mapping
3. Set-Associative Mapping

---

## 3. Direct Mapping

 modulus kore line ber korbo . block number mod total line in cache 
 
<img width="874" height="446" alt="image" src="https://github.com/user-attachments/assets/cd04a93b-2fc4-45b4-9e22-d3b0b8e7fb08" />


**Definition:** In Direct Mapping, each block of Main Memory can be placed in only one specific Cache Line.

**বাংলা:** Main Memory-এর প্রতিটি Block Cache-এর নির্দিষ্ট একটি Line-এ সংরক্ষিত হয়।

### Formula

Cache Line = Block Number MOD Number of Cache Lines

### Example

Suppose:
- Main Memory Blocks = 16
- Cache Lines = 4
- Main Memory Blocks % Total cache line  = palce in cache line

  
| Memory Block | Cache Line |
|---|---|
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 0 |
| 5 | 1 |
| 6 | 2 |
| 7 | 3 |
| 8 | 0 |

Calculation:

Block 4 MOD 4 = 0

Therefore, Block 4 will be placed in Cache Line 0.

### Advantages
- Simple implementation.
- Low hardware cost.
- Fast searching.

### Disadvantages
- More conflict misses.
- Multiple blocks may compete for the same Cache Line.
- Less flexible.

---

## 4. Fully Associative Mapping

**Definition:** In Fully Associative Mapping, any Main Memory Block can be placed in any Cache Line.

**বাংলা:** Main Memory-এর যেকোনো Block Cache Memory-এর যেকোনো Line-এ সংরক্ষণ করা যায়।

<img width="881" height="420" alt="image" src="https://github.com/user-attachments/assets/0a7fc923-42d3-4725-8ab8-5fbd5e1999bc" />

### Example

Suppose Cache has 4 Lines.

| Memory Block | Possible Cache Line |
|---|---|
| Block 0 | 0, 1, 2, or 3 |
| Block 1 | 0, 1, 2, or 3 |
| Block 2 | 0, 1, 2, or 3 |
| Block 3 | 0, 1, 2, or 3 |

### Advantages
- Flexible placement.
- Fewer conflict misses.
- Better Cache utilization.

### Disadvantages
- Expensive hardware.
- Complex searching.
- Requires comparing tags across cache lines.

---

## 5. Set-Associative Mapping

**Definition:** Set-Associative Mapping is a combination of Direct Mapping and Fully Associative Mapping.

**বাংলা:** Cache Memory-কে কয়েকটি Set-এ ভাগ করা হয়। Main Memory-এর প্রতিটি Block নির্দিষ্ট একটি Set-এ যাবে, কিন্তু সেই Set-এর যেকোনো Cache Line-এ থাকতে পারবে।
<img width="869" height="462" alt="image" src="https://github.com/user-attachments/assets/787e165d-1c9f-425f-91b4-f867fbfd2555" />

### Formula

Set Number = Block Number MOD Number of Sets

### Example

Suppose:
- Total Cache Lines = 4
- Number of Sets = 2
- Each Set contains 2 Cache Lines (2-way Set Associative).

| Set | Cache Lines |
|---|---|
| Set 0 | Line 0, Line 1 |
| Set 1 | Line 2, Line 3 |

Calculation:
 blocked MOD  total set
Block 4 MOD 2 = 0

Therefore, Block 4 can be placed in either Line 0 or Line 1 (Set 0).

### Advantages
- More flexible than Direct Mapping.
- Fewer conflict misses.
- Less expensive than Fully Associative Mapping.

### Disadvantages
- More complex than Direct Mapping.
- Requires multiple tag comparisons within a set.

---

## 6. Comparison of Three Cache Mapping Techniques

| Feature | Direct | Fully Associative | Set-Associative |
|---|---|---|---|
| Placement | One fixed line | Any line | Any line in a fixed set |
| Flexibility | Low | Highest | Medium |
| Hardware Cost | Low | High | Medium |
| Searching | Simple | Complex | Medium |
| Conflict Miss | More likely | Least likely | Moderate |
| Complexity | Low | High | Medium |

---

## 7. Important Cache Mapping Terms

| Term | Meaning |
|---|---|
| Cache Block | Block of data transferred from Main Memory |
| Cache Line | Storage location in Cache |
| Tag | Identifies which memory block is stored |
| Index | Identifies a Cache Line or Set |
| Offset | Identifies a byte or word within a block |
| Conflict Miss | Occurs when multiple memory blocks compete for the same cache location |

---

## 8. Important Formulas

### Direct Mapping

Cache Line = Block Number MOD Number of Cache Lines

### Set-Associative Mapping

Set Number = Block Number MOD Number of Sets

### Fully Associative Mapping

Any memory block can be placed in any available Cache Line.

---

## 9. Important MCQ for IT Job Exams

**Q1. How many main Cache Mapping Techniques are there?**

Answer: Three.

**Q2. Which mapping allows a block to be placed in any Cache Line?**

Answer: Fully Associative Mapping.

**Q3. Which mapping technique is the simplest?**

Answer: Direct Mapping.

**Q4. Which mapping is a combination of Direct and Fully Associative Mapping?**

Answer: Set-Associative Mapping.

**Q5. Which mapping generally has the highest hardware complexity?**

Answer: Fully Associative Mapping.

**Q6. In Direct Mapping, where can a memory block be placed?**

Answer: In only one specific Cache Line.

**Q7. What is Conflict Miss?**

Answer: A Cache Miss that occurs when multiple memory blocks compete for the same cache location.

**Q8. Which mapping technique provides the highest placement flexibility?**

Answer: Fully Associative Mapping.

---

## 10. Important Points to Remember

- Direct Mapping → One fixed Cache Line.
- Fully Associative → Any Cache Line.
- Set-Associative → Any Line within a specific Set.
- Direct Mapping → Simple and inexpensive.
- Fully Associative → Most flexible, higher hardware complexity.
- Set-Associative → Combination of Direct and Fully Associative.
- Direct Mapping Formula → Block Number MOD Cache Lines.
- Set-Associative Formula → Block Number MOD Number of Sets.

