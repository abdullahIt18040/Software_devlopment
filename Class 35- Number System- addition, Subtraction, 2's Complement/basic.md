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

**Exam Tip:** Always remember that carry depends on the base of the number system, not on base 10 alone.
