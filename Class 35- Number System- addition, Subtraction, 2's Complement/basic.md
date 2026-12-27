# Addition of Different Number Systems

## 1. Introduction

Number System Addition is the process of adding numbers according to their respective base (Radix).

There are four common number systems:

| Number System | Base | Digits |
|---|---:|---|
| Binary | 2 | 0, 1 |
| Octal | 8 | 0–7 |
| Decimal | 10 | 0–9 |
| Hexadecimal | 16 | 0–9, A–F |

## 2. General Rules of Addition

- Align digits according to their positions.
- Add digits from right to left.
- If the sum is equal to or greater than the base, generate a carry.
- Divide the sum by the base.
- Write the remainder and carry the quotient.
- For fractional numbers, align the decimal points before addition.

### General Formula

```text
Sum = Quotient × Base + Remainder
```

## 3. Binary Addition (Base 2)

### Basic Rules

| Addition | Result |
|---|---|
| 0 + 0 | 0 |
| 0 + 1 | 1 |
| 1 + 0 | 1 |
| 1 + 1 | 10 (Carry 1) |
| 1 + 1 + 1 | 11 (Carry 1) |

### Example 1: Integer Addition

```text
     1011
   + 1101
   -------
    11000
```

**Answer:** `(11000)₂`

### Example 2: Fractional Addition

```text
      101.10
    + 010.01
    --------
      111.11
```

**Answer:** `(111.11)₂`

Explanation:

- Align the binary points.
- Add fractional bits from right to left.
- 0 + 1 = 1
- 1 + 0 = 1
- 1 + 0 = 1

---

## 4. Octal Addition (Base 8)

Octal digits range from 0 to 7.

### Important Rules

```text
7 + 1 = 10₈
7 + 7 = 16₈
```

### Example 1: Integer Addition

```text
      57
    + 26
    ----
     105
```

Explanation:

- 7 + 6 = 13 decimal = 15₈
- Write 5, carry 1.
- 5 + 2 + 1 = 8 decimal = 10₈
- Write 0, carry 1.

**Answer:** `(105)₈`

### Example 2: Fractional Addition

```text
      12.4
    +  5.6
    ------
      20.2
```

Explanation:

- Fractional part: 4 + 6 = 10 decimal = 12₈.
- Write 2 and carry 1.
- Integer part: 2 + 5 + 1 = 8 decimal = 10₈.
- Write 0 and carry 1 to the next position.

**Answer:** `(20.2)₈`

---

## 5. Decimal Addition (Base 10)

Decimal digits range from 0 to 9.

### Example 1: Integer Addition

```text
      257
    + 186
    -----
      443
```

**Answer:** `(443)₁₀`

### Example 2: Fractional Addition

```text
       25.375
     + 12.625
     --------
       38.000
```

**Answer:** `(38.000)₁₀ = (38)₁₀`

Rule: Always align decimal points before adding.

---

## 6. Hexadecimal Addition (Base 16)

Hexadecimal digits range from 0 to 9 and A to F.

### Hexadecimal Values

| Hexadecimal | Decimal |
|---|---:|
| A | 10 |
| B | 11 |
| C | 12 |
| D | 13 |
| E | 14 |
| F | 15 |

### Important Rules

```text
A + 1 = B
E + 1 = F
F + 1 = 10₁₆
A + A = 14₁₆
```

### Example 1: Integer Addition

```text
       2A
     + 1F
     ----
       49
```

Explanation:

- A + F = 10 + 15 = 25 decimal = 19₁₆.
- Write 9 and carry 1.
- 2 + 1 + 1 = 4.

**Answer:** `(49)₁₆`

### Example 2: Fractional Addition

```text
       2A.F
     + 1B.8
     ------
       46.7
```

Explanation:

- Fractional part: F + 8 = 15 + 8 = 23 decimal = 17₁₆.
- Write 7 and carry 1.
- Integer right column: A + B + 1 = 10 + 11 + 1 = 22 decimal = 16₁₆.
- Write 6 and carry 1.
- Left column: 2 + 1 + 1 = 4.

**Answer:** `(46.7)₁₆`

---

## 7. Fractional Addition: Important Rules

| Number System | Fractional Base |
|---|---|
| Binary | 2 |
| Octal | 8 |
| Decimal | 10 |
| Hexadecimal | 16 |

### Rules

1. Align the radix (decimal) points.
2. Add fractional digits from right to left.
3. Generate carry according to the base.
4. Add integer digits from right to left.
5. Keep the radix point in the same aligned position.

**Remember:**
- Binary point = Binary radix point.
- Octal point = Octal radix point.
- Decimal point = Decimal radix point.
- Hexadecimal point = Hexadecimal radix point.

## 8. Quick Comparison of Carry Rules

| Number System | Base | Example |
|---|---:|---|
| Binary | 2 | 1 + 1 = 10 |
| Octal | 8 | 7 + 1 = 10 |
| Decimal | 10 | 9 + 1 = 10 |
| Hexadecimal | 16 | F + 1 = 10 |

## 9. Important Exam Questions

| Question | Answer |
|---|---|
| (101)₂ + (11)₂ | (1000)₂ |
| (7)₈ + (1)₈ | (10)₈ |
| (25)₁₀ + (15)₁₀ | (40)₁₀ |
| (F)₁₆ + (1)₁₆ | (10)₁₆ |
| (0.1)₂ + (0.1)₂ | (0.10)₂ |
| (0.4)₈ + (0.4)₈ | (1.0)₈ |
| (0.5)₁₀ + (0.5)₁₀ | (1.0)₁₀ |
| (0.8)₁₆ + (0.8)₁₆ | (1.0)₁₆ |

## 10. Exam Preparation Checklist

- [ ] Binary Integer Addition
- [ ] Binary Fractional Addition
- [ ] Octal Integer Addition
- [ ] Octal Fractional Addition
- [ ] Decimal Integer Addition
- [ ] Decimal Fractional Addition
- [ ] Hexadecimal Integer Addition
- [ ] Hexadecimal Fractional Addition
- [ ] 
# Subtraction of Different Number Systems (With Fractions)
(a-b)= R 
**Exam Tip:** FOR Subbstration  when 1st number (a)  is greater then 2 nd number(b) then add  the base of the number 1st number , carry 1.carry add left  side next 2nd (b) number
 <img width="1249" height="455" alt="image" src="https://github.com/user-attachments/assets/1647ee66-86bc-472b-8701-e4d89d66f143" />

# Register (Short Note)
Register is a small, high-speed  memory location inside the CPU used to temporarily store data, instructions, and addresses during processing.

<img width="808" height="431" alt="image" src="https://github.com/user-attachments/assets/a620e123-3899-4b07-b280-5e114ce1ab81" />

# 1's Complement and 2's Complement

## 1. 1's Complement

**Definition:** 1's Complement is obtained by changing every `0` to `1` and every `1` to `0`.

**Rule:**
- 0 → 1
- 1 → 0

**Example:** Find 1's Complement of `0101`.

```text
Original:       0101
1's Complement: 1010
```

Result = `1010`

## 2. 2's Complement

**Definition:** 2's Complement is obtained by adding `1` to the 1's Complement.

**Formula:**

```text

2's Complement = 1's Complement + 1

```

**Example:** Find 2's Complement of `0101`.

```text
Original:       0101
1's Complement: 1010
Add 1:          0001
                ----
2's Complement: 1011
```

Result = `1011`

Here, `1011` represents -5 in 4-bit signed 2's Complement.

## 3. Difference Between 1's and 2's Complement

| Feature | 1's Complement | 2's Complement |
|---|---|---|
| Method | Flip all bits | Flip all bits + 1 |
| Positive 5 | 0101 | 0101 |
| Negative 5 | 1010 | 1011 |
| Zero representation | Two (+0 and -0) | One (0) |
| Usage | Older representation | Commonly used in modern computers |

## 4. Binary Representation (4-bit)

| Decimal | 1's Complement | 2's Complement |
|---|---|---|
| +5 | 0101 | 0101 |
| -5 | 1010 | 1011 |
| +3 | 0011 | 0011 |
| -3 | 1100 | 1101 |

## FOR 8 bit register 

<img width="909" height="324" alt="image" src="https://github.com/user-attachments/assets/f09e5d26-f3a9-4645-8022-96ab71845e19" />

<img width="955" height="587" alt="image" src="https://github.com/user-attachments/assets/3c9f015f-d7ec-4e16-b99b-15e21f8c847a" />

<img width="1009" height="438" alt="image" src="https://github.com/user-attachments/assets/a378261d-678f-4d53-b539-de8a544d71dc" />

<img width="951" height="377" alt="image" src="https://github.com/user-attachments/assets/8f0c0911-e44c-40f1-9786-a778b23c4d95" />

<img width="992" height="482" alt="image" src="https://github.com/user-attachments/assets/ac6a47ad-10d7-46db-901a-95c4261760b1" />
<img width="816" height="463" alt="image" src="https://github.com/user-attachments/assets/4a6caabd-0d2e-41e6-a7fd-38af3a33a88e" />
<img width="813" height="628" alt="image" src="https://github.com/user-attachments/assets/c30d9509-3688-485a-8f4e-c5177a431eb2" />
<img width="693" height="365" alt="image" src="https://github.com/user-attachments/assets/9cb9214a-e1dc-44f9-a236-f9a1f98367d8" />
<img width="922" height="395" alt="image" src="https://github.com/user-attachments/assets/c67db069-0cc0-447d-812d-bf9861b05774" />

## 1. Introduction

Subtraction is the process of finding the difference between two numbers.

There are four major number systems:

1. Binary (Base 2)
2. Octal (Base 8)
3. Decimal (Base 10)
4. Hexadecimal (Base 16)

## 2. Basic Subtraction Rules

| Number System | Base | Borrow Value |
|---|---:|---:|
| Binary | 2 | 2 |
| Octal | 8 | 8 |
| Decimal | 10 | 10 |
| Hexadecimal | 16 | 16 |

**Important Rules:**

- Binary: Borrow = 2
- Octal: Borrow = 8
- Decimal: Borrow = 10
- Hexadecimal: Borrow = 16

For fractional subtraction, always align the radix points before subtraction.

---

## 3. Binary Subtraction (Base 2)

Binary uses only two digits: `0` and `1`.

### Basic Rules

| Operation | Result |
|---|---|
| 0 - 0 | 0 |
| 1 - 0 | 1 |
| 1 - 1 | 0 |
| 0 - 1 | 1 (Borrow 1) |

### Example 1: Binary Integer Subtraction

```text
     1101
   - 0101
   -------
     1000
```

Result:

`(1101)₂ - (0101)₂ = (1000)₂`

### Example 2: Binary Fractional Subtraction

```text
      101.10
    - 010.01
    --------
       011.01
```

Result:

`(101.10)₂ - (010.01)₂ = (11.01)₂`

Explanation:

- Fractional part: `.10 - .01 = .01`
- Integer part: `101 - 010 = 011`

### Example 3: Binary Fractional Subtraction with Borrow

```text
      100.00
    - 000.01
    --------
       011.11
```

Result:

`(100.00)₂ - (000.01)₂ = (11.11)₂`

---

## 4. Octal Subtraction (Base 8)

Octal uses digits from `0` to `7`.

### Important Rule

When borrowing, add 8 to the current digit.

### Example 1: Octal Integer Subtraction

```text
      57
    - 26
    ----
      31
```

Result:

`(57)₈ - (26)₈ = (31)₈`

### Example 2: Octal Fractional Subtraction

```text
      25.6
    - 12.4
    ------
      13.2
```

Result:

`(25.6)₈ - (12.4)₈ = (13.2)₈`

### Example 3: Octal Fractional Subtraction with Borrow

```text
      20.3
    - 07.5
    ------
      10.6
```

Result:

`(20.3)₈ - (07.5)₈ = (10.6)₈`

Explanation:

- Fractional part: 3 - 5 requires borrowing.
- Borrow 1 from the integer part: 3 + 8 = 11.
- 11 - 5 = 6.
- Integer part becomes 17₈.
- 17₈ - 7₈ = 10₈.

---

## 5. Decimal Subtraction (Base 10)

Decimal uses digits from `0` to `9`.

### Important Rule

When borrowing, add 10 to the current digit.

### Example 1: Decimal Integer Subtraction

```text
       257
     - 186
     -----
        71
```

Result:

`(257)₁₀ - (186)₁₀ = (71)₁₀`

### Example 2: Decimal Fractional Subtraction

```text
       25.75
     - 12.50
     -------
       13.25
```

Result:

`(25.75)₁₀ - (12.50)₁₀ = (13.25)₁₀`

### Example 3: Decimal Fractional Subtraction with Borrow

```text
       20.30
     - 07.50
     -------
       12.80
```

Result:

`(20.30)₁₀ - (07.50)₁₀ = (12.80)₁₀`

Explanation:

- 0 - 0 = 0 (hundredths).
- 3 - 5 requires borrowing.
- Borrow 1 from 20: 3 + 10 = 13.
- 13 - 5 = 8.
- Integer part: 19 - 7 = 12.

---

## 6. Hexadecimal Subtraction (Base 16)

Hexadecimal uses digits from `0` to `9` and `A` to `F`.

### Hexadecimal Conversion Table

| Hexadecimal | Decimal |
|---|---:|
| A | 10 |
| B | 11 |
| C | 12 |
| D | 13 |
| E | 14 |
| F | 15 |

### Important Rule

When borrowing, add 16 to the current digit.

### Example 1: Hexadecimal Integer Subtraction

```text
       2A
     - 1F
     ----
       0B
```

Result:

`(2A)₁₆ - (1F)₁₆ = (0B)₁₆`

### Example 2: Hexadecimal Fractional Subtraction

```text
       2A.F
     - 1B.8
     ------
        F.7
```

Result:

`(2A.F)₁₆ - (1B.8)₁₆ = (F.7)₁₆`

Explanation:

- F (15) - 8 = 7.
- A (10) - B (11) requires borrowing.
- Borrow 1 from 2: A + 16 = 26.
- 26 - 11 = 15 = F.
- 1 - 1 = 0.

### Example 3: Hexadecimal Fractional Subtraction with Borrow

```text
       20.3
     - 07.8
     ------
       18.B
```

Result:

`(20.3)₁₆ - (07.8)₁₆ = (18.B)₁₆`

Explanation:

- 3 - 8 requires borrowing.
- Borrow 1 from the integer part: 3 + 16 = 19.
- 19 - 8 = 11 = B.
- Integer part becomes 1F₁₆.
- 1F₁₆ - 07₁₆ = 18₁₆.

---


