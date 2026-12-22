# Fragmentation in Operating System (OS)

## 1. What is Fragmentation?

**Fragmentation** is a memory management problem where memory space is wasted or divided into small pieces during memory allocation and deallocation.

There are two main types of fragmentation:

1. Internal Fragmentation
2. External Fragmentation

---

## 2. Internal Fragmentation

### Definition

Internal Fragmentation occurs when a process is allocated more memory than it actually needs. The unused memory inside the allocated block is wasted.

**Example:**

- Partition Size = 100 KB
- Process Size = 70 KB
- Wasted Memory = 30 KB

```text
Allocated Memory = 100 KB

+----------------------+----------+
|      Used            |  Wasted  |
|      70 KB           |  30 KB   |
+----------------------+----------+
```

### Formula

```text
Internal Fragmentation =
Allocated Memory - Process Size

= 100 - 70
= 30 KB
```

**Key Points:**
- Memory is wasted inside the allocated block.
- Commonly occurs in Fixed Partitioning.
- Fixed-size memory allocation can cause internal fragmentation.

---

## 3. External Fragmentation

### Definition

External Fragmentation occurs when free memory is available but divided into small non-contiguous blocks. A process cannot be allocated memory because sufficient continuous memory is unavailable.

**Example:**

Suppose:
- Total Free Memory = 100 KB
- Process Requires = 60 KB
- Available Free Blocks = 20 KB + 15 KB + 25 KB + 40 KB

```text
Memory Layout:

+--------+--------+--------+--------+
| Used   | Free   | Used   | Free   |
|        | 20 KB  |        | 15 KB  |
+--------+--------+--------+--------+
| Free   | Used   | Free            |
| 25 KB  |        | 40 KB           |
+--------+--------+-----------------+
```

Total Free Memory = 100 KB

Largest Continuous Free Block = 40 KB

A process requires 60 KB, but the largest available continuous block is only 40 KB.

Therefore, the process cannot be allocated memory.

**Key Points:**
- Free memory is wasted between allocated blocks.
- Commonly occurs in Variable Partitioning.
- Total free memory may be sufficient, but continuous memory is unavailable.

---

## 4. Difference Between Internal and External Fragmentation

| Internal Fragmentation | External Fragmentation |
|---|---|
| Waste occurs inside allocated memory. | Free memory is divided into small blocks. |
| Allocated memory is larger than required. | Sufficient total free memory may exist, but continuous space is unavailable. |
| Common in Fixed Partitioning. | Common in Variable Partitioning. |
| Compaction cannot solve it. | Compaction can solve it. |
| Example: 100 KB allocated, 70 KB used. | Example: 100 KB free in scattered blocks. |

---

## 5. Techniques to Reduce Fragmentation

| Technique | Purpose |
|---|---|
| Paging | Eliminates external fragmentation in physical memory allocation. |
| Compaction | Combines scattered free memory blocks into one large block. |
| Smaller Partitions | Can reduce internal fragmentation. |
| Segmentation | Divides memory into logical segments but may cause external fragmentation. |

### Compaction

Compaction is a memory management technique that combines scattered free memory spaces into one large continuous free block.

**Before Compaction:**

```text
+--------+--------+--------+--------+
| Used   | Free   | Used   | Free   |
|        | 20 KB  |        | 30 KB  |
+--------+--------+--------+--------+
```

**After Compaction:**

```text
+----------------+------------------+
| Used Processes | Free Memory 50KB |
+----------------+------------------+
```

---

