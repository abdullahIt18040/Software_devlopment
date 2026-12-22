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

## 9. What is Booting ?
# Booting Process in Operating System (OS)
**Booting** is the process of starting a computer and loading the Operating System (OS) into RAM from hard disk so that the computer becomes ready to use.

বাংলা: Booting হলো কম্পিউটার চালু করার পর Operating System-কে Storage Device (HDD/SSD) থেকে RAM-এ Load করার প্রক্রিয়া।

<img width="730" height="680" alt="image" src="https://github.com/user-attachments/assets/0a984574-32c1-4d61-ae65-9b3c7988f937" />


### Features

- Usually formatted with FAT32.
- Stores EFI bootloader files.
- Used by UEFI firmware during booting.

---






### Remember the Booting Sequence

**Power ON → BIOS/UEFI → POST → Boot Device → Bootloader → Kernel → OS Initialization → Login Screen**
### Full Flow of how to run OS 

<img width="939" height="829" alt="image" src="https://github.com/user-attachments/assets/149d6073-e22d-49b2-a523-d83c76132642" />


<img width="1079" height="539" alt="image" src="https://github.com/user-attachments/assets/a903b7f7-17b2-4638-8b08-d79e5336887f" />

# Booting Process – Job Exam Notes

## Q1. Arrange the following in the correct chronological order of a computer's boot process.

### Answer

**Correct Chronological Order:**

1. BIOS/UEFI POST
2. MBR/GPT Lookup
3. OS Kernel Load
4. Driver Initialization
5. User Login



## Q2. Describe the Booting Process in Windows System.

### Definition

Windows booting is the process of starting a computer and loading the Windows Operating System into memory (RAM).

### Steps of Windows Booting Process

**1. Power ON**
- The computer receives electrical power.
- CPU starts executing firmware instructions.

**2. BIOS/UEFI POST**
- Checks hardware components such as CPU, RAM and storage.
- Initializes essential hardware.

**3. Windows Boot Manager**
- Selects the Windows boot entry.
- Starts the Windows OS Loader.

**4. Windows OS Loader**
- Loads the Windows kernel (`ntoskrnl.exe`).
- Loads Hardware Abstraction Layer (HAL).
- Loads required boot-start drivers.

**5. Kernel Initialization**
- Initializes memory management.
- Initializes process management and system resources.

**6. Driver Initialization**
- Initializes necessary hardware drivers.
- Enables communication between OS and hardware.

**7. System Services**
- Starts essential Windows services.
- Starts background processes.

**8. User Login**
- Displays the Windows login screen.
- Allows the user to access the system.

### Flowchart

```text
Power ON
   |
   v
BIOS/UEFI POST
   |
   v
Windows Boot Manager
   |
   v
Windows OS Loader
   |
   v
Kernel Initialization
   |
   v
Driver Initialization
   |
   v
System Services
   |
   v
User Login
```


## Q3. Explain BIOS in Server. How does it affect Booting Configuration in Hardware Maintenance?

### Definition

BIOS (Basic Input/Output System) is firmware stored on the server motherboard that initializes hardware, performs POST and starts the Operating System booting process.

Modern servers commonly use UEFI firmware instead of traditional BIOS.

### Functions of BIOS in a Server

1. **POST:** Checks CPU, RAM and other hardware components.
2. **Hardware Initialization:** Initializes server hardware devices.
3. **Boot Device Selection:** Selects HDD, SSD, RAID or network boot device.
4. **Hardware Configuration:** Manages hardware-related settings.
5. **Boot Management:** Starts the Operating System bootloader.
6. **Security:** Supports firmware security features such as Secure Boot in UEFI.

### Effects on Booting Configuration During Hardware Maintenance (Hardware Maintenance-এর সময় Booting Configuration-এর ওপর BIOS/UEFI-এর প্রভাব )


- Ensures the correct boot device is selected after hardware replacement.


- Verifies RAID configuration after storage replacement.


-  ensure proper memory initialization.


- Configures Legacy BIOS or UEFI boot mode.


- Updates BIOS/UEFI firmware.


-  prevent unauthorized bootloaders.

### Practical Example

Suppose a bank server requires SSD replacement during hardware maintenance.

The administrator should:

1. Install the new SSD.
2. Check whether BIOS/UEFI detects the SSD.
3. Verify RAID or storage controller configuration.
4. Check the boot order.
5. Verify the correct UEFI or Legacy boot mode.
6. Start the server and verify that the Operating System loads successfully.

### Conclusion

BIOS/UEFI plays an important role in server hardware initialization, boot configuration, hardware compatibility and system reliability.

---
<img width="984" height="519" alt="image" src="https://github.com/user-attachments/assets/2ff03a78-fca5-43c2-8a4f-19abeb5a81b2" />

# Linux Commands – IT Job Exam Preparation

## 1. Basic Commands

| Command | Description |
|---|---|
| `pwd` | Display current working directory |
| `ls` | List files and directories |
| `ls -a` | Display hidden files |
| `cd` | Change directory |
| `mkdir` | Create a directory |
| `rmdir` | Remove an empty directory |
| `touch` | Create an empty file |
| `clear` | Clear terminal screen |
| `whoami` | Display current username |
| `history` | Display previously executed commands |

## 2. File Management Commands

| Command | Description |
|---|---|
| `cat file.txt` | Display file content |
| `cp a.txt b.txt` | Copy a file |
| `mv a.txt b.txt` | Move or rename a file |
| `rm file.txt` | Delete a file |
| `rm -r folder` | Delete a directory recursively |
| `head file.txt` | Display first 10 lines |
| `tail file.txt` | Display last 10 lines |
| `grep "word" file.txt` | Search text inside a file |
| `find / -name file.txt` | Search for a file |
| `wc file.txt` | Count lines, words and characters |

## 3. User and Permission Commands

| Command | Description |
|---|---|
| `who` | Display logged-in users |
| `id` | Display User ID and Group ID |
| `useradd username` | Create a new user |
| `passwd username` | Change user password |
| `chmod` | Change file permissions |
| `chown` | Change file ownership |
| `sudo` | Execute command with elevated privileges |
| `su` | Switch user |

### Linux File Permissions

| Permission | Symbol | Numeric Value |
|---|---|---|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute | `x` | 1 |

**Example:**

```bash
chmod 755 file.sh
```

- Owner = 7 (Read + Write + Execute)
- Group = 5 (Read + Execute)
- Others = 5 (Read + Execute)

## 4. Process Management Commands

| Command | Description |
|---|---|
| `ps` | Display running processes |
| `ps aux` | Display all running processes |
| `top` | Monitor running processes |
| `kill PID` | Terminate a process |
| `kill -9 PID` | Forcefully terminate a process |
| `jobs` | Display background jobs |

## 5. Networking Commands

| Command | Description |
|---|---|
| `ping` | Test network connectivity |
| `ip addr` | Display IP addresses |
| `ip route` | Display routing table |
| `ifconfig` | Display network interface information |
| `netstat` | Display network statistics and connections |
| `ss` | Display socket information |
| `traceroute` | Trace network path |
| `nslookup` | Query DNS information |
| `ssh` | Secure remote login |
| `scp` | Securely copy files between systems |
| `hostname` | Display system hostname |
| `curl` | Transfer data using URLs |

## 6. Disk and Memory Commands

| Command | Description |
|---|---|
| `df -h` | Display available disk space |
| `du -sh folder` | Display directory size |
| `free -h` | Display RAM usage |
| `lsblk` | Display block storage devices |
| `fdisk -l` | Display disk partition information |
| `mount` | Mount a filesystem |
| `umount` | Unmount a filesystem |

## 7. System Administration Commands

| Command | Description |
|---|---|
| `uname -a` | Display complete system information |
| `uname -r` | Display Linux kernel version |
| `uptime` | Display system running time |
| `reboot` | Restart the system |
| `shutdown` | Shut down the system |
| `systemctl` | Manage system services |
| `journalctl` | Display system logs |
| `dmesg` | Display kernel messages |
| `crontab -e` | Edit scheduled tasks |
| `man command` | Display command manual |

## 8. Compression and Archive Commands

| Command | Description |
|---|---|
| `tar -cvf file.tar folder/` | Create TAR archive |
| `tar -xvf file.tar` | Extract TAR archive |
| `gzip file.txt` | Compress a file |
| `gunzip file.txt.gz` | Decompress a GZIP file |

---

## 9. Most Important Exam Facts

| Question | Answer |
|---|---|
| Command to show current directory? | `pwd` |
| Command to list hidden files? | `ls -a` |
| Command to change permissions? | `chmod` |
| Command to change ownership? | `chown` |
| Command to display processes? | `ps` |
| Command to terminate a process? | `kill` |
| Command to check network connectivity? | `ping` |
| Command to check IP address? | `ip addr` |
| Command to check disk space? | `df -h` |
| Command to check RAM usage? | `free -h` |
| Command to check kernel version? | `uname -r` |
| Command for secure remote login? | `ssh` |
| Command to search text? | `grep` |
| Command to search files? | `find` |
| Command to display system logs? | `journalctl` |

## 10. Important Linux Directories

| Directory | Purpose |
|---|---|
| `/` | Root directory |
| `/home` | User home directories |
| `/root` | Root user's home directory |
| `/etc` | System configuration files |
| `/var` | Variable data and log files |
| `/bin` | Essential user commands |
| `/boot` | Boot-related files |
| `/dev` | Device files |
| `/tmp` | Temporary files |
| `/usr` | User applications and utilities |

**Exam Preparation Priority:** Basic Commands → File Management → Permissions → Process Management → Networking → Disk Management → System Administration.
<img width="441" height="271" alt="image" src="https://github.com/user-attachments/assets/dc83d0a2-80e3-47a2-8870-2e1abac93345" />
<img width="829" height="428" alt="image" src="https://github.com/user-attachments/assets/767ca7f9-8162-41b7-8d5b-d3263e969a4b" />
<img width="1144" height="415" alt="image" src="https://github.com/user-attachments/assets/71686481-0ec6-40c5-af1b-ea90c39948e9" />
<img width="1161" height="488" alt="image" src="https://github.com/user-attachments/assets/68dfa028-4ac9-4e59-a2ed-9d27b9ea8a4f" />
<img width="1029" height="532" alt="image" src="https://github.com/user-attachments/assets/8a62430d-17b6-41b3-8bf4-25dcfd8c2033" />
<img width="1205" height="508" alt="image" src="https://github.com/user-attachments/assets/26394edd-5d1d-43e0-846b-995300325f55" />
<img width="1105" height="564" alt="image" src="https://github.com/user-attachments/assets/b25c94fd-c89a-4258-8f1a-4bf4d5691ec3" />

<img width="1122" height="536" alt="image" src="https://github.com/user-attachments/assets/2c5ae45e-76a3-4ed7-a735-431ad1546675" />

<img width="1235" height="452" alt="image" src="https://github.com/user-attachments/assets/230cc5a3-037e-41a0-83ed-865490b2f3cc" />


