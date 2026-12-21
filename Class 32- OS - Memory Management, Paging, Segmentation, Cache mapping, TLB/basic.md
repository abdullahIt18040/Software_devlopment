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




