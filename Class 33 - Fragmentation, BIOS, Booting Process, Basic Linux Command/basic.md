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

# BIOS and UEFI (Operating System)

## 1. What is BIOS?

**BIOS (Basic Input/Output System)** is firmware stored on the motherboard that initializes hardware components and starts the computer booting process.

**বাংলা:** BIOS হলো মাদারবোর্ডে থাকা Firmware, যা কম্পিউটার চালু হওয়ার সময় Hardware পরীক্ষা করে এবং Operating System চালু করতে সাহায্য করে।

### Functions of BIOS

1. **POST (Power-On Self-Test):** Checks hardware components such as RAM, CPU and keyboard.
2. **Hardware Initialization:** Initializes hardware devices.
3. **Boot Device Selection:** Finds a bootable device (HDD, SSD, USB).
4. **Bootloader Loading:** Starts the bootloader.
5. **BIOS Setup:** Allows users to configure hardware settings.

---

## 2. What is UEFI?

**UEFI (Unified Extensible Firmware Interface)** is a modern firmware interface that initializes hardware and manages the boot process before the Operating System starts.

**বাংলা:** UEFI হলো BIOS-এর আধুনিক বিকল্প Firmware Interface, যা দ্রুত Booting এবং উন্নত Hardware ও Security Support প্রদান করে।

### Functions of UEFI

1. Hardware Initialization.
2. Performs POST.
3. Supports GPT partitioning.
4. Supports Secure Boot.
5. Supports large storage devices.
6. Provides a graphical user interface (GUI) in many implementations.

---

## 3. Difference Between BIOS and UEFI

| Feature | BIOS | UEFI |
|---|---|---|
| Full Form | Basic Input/Output System | Unified Extensible Firmware Interface |
| Type | Traditional Firmware | Modern Firmware Interface |
| Boot Mode | Legacy Boot | UEFI Boot |
| Partition Style | MBR (commonly) | GPT (commonly) |
| Disk Support | Standard MBR limit around 2 TB | Supports very large disks |
| Partition Limit | 4 Primary Partitions (MBR) | Typically 128 in Windows |
| Boot Speed | Generally slower | Generally faster |
| Interface | Usually Text-based | GUI support |
| Mouse Support | Usually No | Often Yes |
| Security | No Secure Boot feature | Supports Secure Boot |
| Bootloader | Boot code from MBR | EFI application from ESP |

---

## 4. BIOS Booting Process

BIOS follows these steps to start the Operating System.
<img width="610" height="381" alt="image" src="https://github.com/user-attachments/assets/72b66a84-4dc5-4346-baf6-ff05c5d934f6" />

<img width="638" height="491" alt="image" src="https://github.com/user-attachments/assets/a4e9137b-6f21-490c-b94b-8c0b1e194de5" />


### Steps Explained

1. **Power ON:** Computer starts.
2. **BIOS Initialization:** Initializes hardware components.
3. **POST:** Checks whether hardware is working properly.
4. **Boot Device Selection:** Finds the bootable device.
5. **Bootloader:** Loads the OS bootloader.
6. **Operating System:** Starts the OS.

---

## 5. UEFI Booting Process

<img width="925" height="632" alt="image" src="https://github.com/user-attachments/assets/3aeb6d4b-6d9a-4081-ae25-ba026d796a59" />


### Steps Explained

1. **Power ON:** Computer starts.
2. **UEFI Initialization:** Initializes hardware.
3. **POST:** Checks hardware components.
4. **Boot Manager:** Selects the boot entry.
5. **EFI Bootloader:** Loads the bootloader from EFI System Partition (ESP).
6. **Operating System:** Starts the OS.

---

## 6. What is MBR?

**MBR (Master Boot Record)** is a  Disk Partitioning Schemes that define how a Hard Disk or SSD is divided into partitions and how information about those partitions is stored and managed.

<img width="878" height="210" alt="image" src="https://github.com/user-attachments/assets/2baefdfc-7206-4496-9ff8-23ce943b221f" />


### Features of MBR

- Supports a maximum of 4 primary partitions.
- Supports approximately 2 TB disk size with standard 512-byte sectors.
- Stores boot code and partition information.
- Commonly used with Legacy BIOS.
<img width="809" height="70" alt="image" src="https://github.com/user-attachments/assets/4dc4459d-6f38-49de-b909-33a7dd6c3167" />

---

<img width="902" height="449" alt="image" src="https://github.com/user-attachments/assets/691043d4-332c-4495-9a26-1d8e09966b70" />

## 7. What is GPT?

**GPT (GUID Partition Table)** is a modern partitioning scheme that a Hard Disk or SSD is divided into  many partitions and stores partition information in a more flexible and reliable way.

### Features of GPT

- Supports very large storage devices.
- Supports many partitions.
- Stores backup partition table information.
- Provides better partition table reliability.
- Commonly used with UEFI.

---
<img width="506" height="202" alt="image" src="https://github.com/user-attachments/assets/4553c72b-29d4-4d11-bc86-a6e0cf09101c" />

## 8. What is Secure Boot?

**Secure Boot** is a security feature of UEFI that verifies the digital signatures of boot components before allowing them to run.

**বাংলা:** Secure Boot নিশ্চিত করে যে কম্পিউটার চালু হওয়ার সময় অনুমোদিত ও বিশ্বস্ত Bootloader চালু হচ্ছে।

### Purpose

- Prevents unauthorized bootloaders.
- Protects against boot-level malware.
- Improves system security.

---

## 9. What is ESP?

**ESP (EFI System Partition)** is a special partition on a GPT disk that stores UEFI bootloaders and other boot-related files.

### Features

- Usually formatted with FAT32.
- Stores EFI bootloader files.
- Used by UEFI firmware during booting.

---

## 10. Important Exam Questions

| Question | Answer |
|---|---|
| Full form of BIOS? | Basic Input/Output System |
| Full form of UEFI? | Unified Extensible Firmware Interface |
| Modern replacement for BIOS? | UEFI |
| What is POST? | Power-On Self-Test |
| Which supports Secure Boot? | UEFI |
| Which commonly uses MBR? | Legacy BIOS |
| Which commonly uses GPT? | UEFI |
| What is ESP? | EFI System Partition |
| What is MBR? | Master Boot Record |
| What is GPT? | GUID Partition Table |
| Where is BIOS firmware stored? | Motherboard firmware storage |
| What is a bootloader? | Program that starts OS loading |

---

## 11. MCQ Practice

**Q1. What is the full form of BIOS?**

- A. Basic Input Output System
- B. Binary Input Output System
- C. Basic Internal Operating System
- D. Boot Input Operating System

**Answer: A. Basic Input Output System**

**Q2. Which firmware supports Secure Boot?**

- A. BIOS
- B. UEFI
- C. MBR
- D. POST

**Answer: B. UEFI**

**Q3. What does POST stand for?**

- A. Power Operating System Test
- B. Power-On Self-Test
- C. Program On System Test
- D. Primary Operating System Tool

**Answer: B. Power-On Self-Test**

**Q4. Which partition scheme is commonly used with UEFI?**

- A. MBR
- B. FAT16
- C. GPT
- D. NTFS

**Answer: C. GPT**

**Q5. Where is the EFI bootloader stored?**

- A. MBR
- B. EFI System Partition
- C. RAM
- D. CPU Cache

**Answer: B. EFI System Partition**

---

## 12. Quick Revision

```text
BIOS = Traditional Firmware
UEFI = Modern Firmware Interface
POST = Hardware Checking Process
MBR = Traditional Partitioning Scheme
GPT = Modern Partitioning Scheme
Secure Boot = UEFI Security Feature
ESP = EFI System Partition
Bootloader = Starts OS Loading
```

**Exam Tip:**

Remember these important relationships:

- Legacy BIOS → MBR (commonly)
- UEFI → GPT (commonly)
- UEFI → Secure Boot support
- UEFI → EFI System Partition (ESP)
- POST → Hardware checking process
