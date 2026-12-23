# Number System (Computer Fundamentals)

<img width="912" height="572" alt="image" src="https://github.com/user-attachments/assets/35aa49ca-484f-4401-a4c1-55909824a68e" />
<img width="454" height="208" alt="image" src="https://github.com/user-attachments/assets/622191cc-035d-4c37-af00-3221f22b740b" />

<img width="924" height="369" alt="image" src="https://github.com/user-attachments/assets/dc0c1a77-3041-4fdc-91b9-c27c4599f9e0" />
<img width="559" height="362" alt="image" src="https://github.com/user-attachments/assets/f390d236-d367-4a27-9855-103cb6fa1a54" />
<img width="476" height="389" alt="image" src="https://github.com/user-attachments/assets/ec2053b0-1932-41e7-a178-762f54a11a75" />

## 1. Definition

A Number System is a method of representing numbers using a set of digits and a base (Radix).


<img width="778" height="395" alt="image" src="https://github.com/user-attachments/assets/3a63388b-2a27-4e43-99db-6c3f384f0ed9" />
## দশমিকের (Decimal Point) পর প্রতিটি অঙ্ককে ঋণাত্মক ঘাত (-1 থেকে -n) দিয়ে গুণ করতে হয়।
<img width="824" height="479" alt="image" src="https://github.com/user-attachments/assets/78444c60-8f2a-46e7-8ab7-6815e4c10e8b" />
<img width="694" height="47" alt="image" src="https://github.com/user-attachments/assets/bda60e9d-8c03-49ed-bbcc-68bd6804c5dc" />
<img width="675" height="485" alt="image" src="https://github.com/user-attachments/assets/08175319-41c9-4dd0-b600-f58d8df64ea8" />


## 2. Types of Number System

| Number System | Base (Radix) | Digits |
|---|---:|---|
| Binary | 2 | 0, 1 |
| Octal | 8 | 0–7 |
| Decimal | 10 | 0–9 |
| Hexadecimal | 16 | 0–9, A–F |

### Hexadecimal Values

| Character | Decimal Value |
|---|---:|
| A | 10 |
| B | 11 |
| C | 12 |
| D | 13 |
| E | 14 |
| F | 15 |

## 3. Number System Conversion

### A. Binary to Decimal

**Example:** Convert `1010₂` into Decimal.

Formula:

```text
1010₂
= 1×2³ + 0×2² + 1×2¹ + 0×2⁰
= 8 + 0 + 2 + 0
= 10₁₀
```
<img width="1025" height="687" alt="image" src="https://github.com/user-attachments/assets/68bdb925-fcdf-41c2-9532-7a6ff3dc8e88" />
<img width="1006" height="691" alt="image" src="https://github.com/user-attachments/assets/bd1e94cb-c985-4c7b-b190-15ae4a0f655f" />
<img width="724" height="219" alt="image" src="https://github.com/user-attachments/assets/d653dc2e-b171-4c4f-a3bf-7cb120f0f47d" />

### B. Decimal to Binary

**Example:** Convert `10₁₀` into Binary.

Divide by 2 and collect remainders.

| Division | Quotient | Remainder |
|---|---:|---:|
| 10 ÷ 2 | 5 | 0 |
| 5 ÷ 2 | 2 | 1 |
| 2 ÷ 2 | 1 | 0 |
| 1 ÷ 2 | 0 | 1 |

Read remainders from bottom to top.

```text
10₁₀ = 1010₂
```

### C. Binary to Octal

- Make groups of 3 bits from right to left.
- Convert each group into an octal digit.

Example:

```text
101101₂
= 101 101
=   5   5

Answer: 55₈
```

### D. Binary to Hexadecimal

- Make groups of 4 bits from right to left.
- Convert each group into a hexadecimal digit.

Example:

```text
10101111₂
= 1010 1111
=    A    F

Answer: AF₁₆
```

### E. Octal to Binary

Each octal digit is represented by 3 binary bits.

Example:

```text
(57)₈

5 = 101
7 = 111

Answer: 101111₂
```
<img width="788" height="565" alt="image" src="https://github.com/user-attachments/assets/fb6bf24a-e818-4ac8-9752-20cfe419c2da" />

### F. Hexadecimal to Binary

Each hexadecimal digit is represented by 4 binary bits.

Example:

```text
(AF)₁₆

A = 1010
F = 1111

Answer: 10101111₂
```
<img width="792" height="437" alt="image" src="https://github.com/user-attachments/assets/a16e6c9c-8e56-47e7-839e-e50917682168" />
<img width="659" height="558" alt="image" src="https://github.com/user-attachments/assets/7cd02dc8-a791-4866-9a1f-f51c5c2eebb4" />

## 4. Important Conversion Table

| Decimal | Binary | Octal | Hexadecimal |
|---:|---:|---:|---:|
| 0 | 0000 | 0 | 0 |
| 1 | 0001 | 1 | 1 |
| 2 | 0010 | 2 | 2 |
| 3 | 0011 | 3 | 3 |
| 4 | 0100 | 4 | 4 |
| 5 | 0101 | 5 | 5 |
| 6 | 0110 | 6 | 6 |
| 7 | 0111 | 7 | 7 |
| 8 | 1000 | 10 | 8 |
| 9 | 1001 | 11 | 9 |
| 10 | 1010 | 12 | A |
| 11 | 1011 | 13 | B |
| 12 | 1100 | 14 | C |
| 13 | 1101 | 15 | D |
| 14 | 1110 | 16 | E |
| 15 | 1111 | 17 | F |

## 5. Important Formulas

### A. Number of Bits

For representing N distinct values:

```text
Bits = ceil(log₂ N)
```

Example:

```text
N = 256

Bits = log₂ 256
     = 8 bits
```

### B. Maximum Unsigned Value

For n bits:

```text
Maximum = 2ⁿ - 1
```

Example:

```text
8 bits = 2⁸ - 1
       = 255
```

### C. Number of Unsigned Values

```text
Total Values = 2ⁿ
```

Example:

```text
8 bits = 256 values (0 to 255)
```

### D. Signed Integer Range (Two's Complement)

```text
Minimum = -2ⁿ⁻¹

Maximum = 2ⁿ⁻¹ - 1
```

Example (8 bits):

```text
Range = -128 to +127
```

## 6. Important Rules for Conversion

| Conversion | Rule |
|---|---|
| Binary → Decimal | Multiply bits by powers of 2 |
| Decimal → Binary | Repeated division by 2 |
| Binary → Octal | Group 3 bits |
| Binary → Hexadecimal | Group 4 bits |
| Octal → Binary | Each digit = 3 bits |
| Hexadecimal → Binary | Each digit = 4 bits |

## 7. Important Exam Facts

- Binary base = 2.
- Octal base = 8.
- Decimal base = 10.
- Hexadecimal base = 16.
- 1 Nibble = 4 bits.
- 1 Byte = 8 bits.
- 1 Word = CPU-dependent size.
- 1 KiB = 1024 Bytes.
- 1 MiB = 1024 KiB.
- 1 GiB = 1024 MiB.
- Binary is used internally by computers.
- Hexadecimal is commonly used in memory addresses and color codes.

<img width="1029" height="616" alt="image" src="https://github.com/user-attachments/assets/82b79d7c-566a-4f4c-bf58-58d62d5693df" />
<img width="1007" height="619" alt="image" src="https://github.com/user-attachments/assets/9afcaf1f-15da-4e35-858e-e36a1736bfba" />
<img width="583" height="364" alt="image" src="https://github.com/user-attachments/assets/55c227d6-9730-499e-aae8-6c03886addad" />

