# ALU (Arithmetic Logic Unit)

## 1. Definition
ALU stands for **Arithmetic Logic Unit**.

ALU is an important component of the CPU that performs arithmetic and logical operations on binary data.
<img width="718" height="161" alt="image" src="https://github.com/user-attachments/assets/73aa16ce-24aa-4d1b-94be-4596718a86ce" />
<img width="360" height="117" alt="image" src="https://github.com/user-attachments/assets/f5e2788e-e94c-4b6d-b3a7-792a0d142650" />

## 2. Main Functions of ALU
<img width="573" height="641" alt="image" src="https://github.com/user-attachments/assets/46426a83-3090-48f1-9bb8-63924acb8eeb" />

## 3. Main Components of ALU

| Component | Function |
|---|---|
| Arithmetic Circuit | Performs mathematical operations |
| Logic Circuit | Performs logical operations |
| Multiplexer (MUX) | Selects the  input or output |
| Registers | Hold input data and results |
| Status Flags | Indicate the result status |

## 4. Working Process of ALU

1. ALU receives binary data from registers.
2. Control Unit (CU) sends the operation control signal.
3. ALU performs the selected arithmetic or logical operation.
4. The result is stored in a register.
5. Status flags are updated when necessary.

## 5. Binary Arithmetic Example

Suppose:

```text
A = 0101 (5)
B = 0011 (3)
```

### Addition

```text
   0101
 + 0011
 -------
   1000
```

Result = 8

### Subtraction

```text
   0101
 - 0011
 -------
   0010
```

Result = 2

## 6. ALU Status Flags

| Flag | Description |
|---|---|
| Zero Flag (ZF) | Set when the result is zero |
| Carry Flag (CF) | Indicates carry or borrow condition |
| Sign Flag (SF) | Indicates a negative result in signed operations |
| Overflow Flag (OF) | Indicates signed arithmetic overflow |

**Example:**

```text
5 - 5 = 0

Zero Flag = 1
```

## 7. ALU vs CU

| ALU | CU |
|---|---|
| Arithmetic Logic Unit | Control Unit |
| Performs calculations | Controls CPU operations |
| Executes ADD, SUB, AND, OR | Decodes instructions |
| Processes data | Generates control signals |



```text
ALU = Performs calculations
CU  = Controls operations
Register = Stores temporary data
MUX = Selects input/output
```

**ALU = Arithmetic Operations + Logical Operations**

# Logic Gates – Digital Logic Design
<img width="727" height="151" alt="image" src="https://github.com/user-attachments/assets/fa2f2b42-7b70-404f-aefd-c38eb2bcc610" />

## 1. Definition

A Logic Gate is a basic building block of Digital Electronics that performs logical operations on one or more binary inputs (0 or 1) and produces a single binary output (0 or 1).

Logic Gates are used in CPU, ALU, Memory and Digital Circuits.

## 2. Types of Logic Gates
<img width="730" height="433" alt="image" src="https://github.com/user-attachments/assets/847f9709-52df-4838-a436-9f5a22ea58d5" />

when we divided universal gate we get 2 gate, when we divided spacel gate we get 3 gate,
There are 7 basic logic gates:

1. AND Gate
2. OR Gate
3. NOT Gate
4. NAND Gate
5. NOR Gate
6. XOR Gate
7. XNOR Gate

## 3. Boolean Expression

| Logic Gate | Boolean Expression |
|---|---|
| AND | Y = A · B |
| OR | Y = A + B |
| NOT | Y = A' |
| NAND | Y = (A · B)' |
| NOR | Y = (A + B)' |
| XOR | Y = A ⊕ B |
| XNOR | Y = (A ⊕ B)' |
<img width="368" height="724" alt="image" src="https://github.com/user-attachments/assets/0541bcb6-a654-424f-b473-172cd1b6261b" />

## 4. Truth Table

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

### NOT Gate Truth Table

| A | NOT A |
|---|---|
| 0 | 1 |
| 1 | 0 |

## 5. Explanation of Each Logic Gate

### 5.1 AND Gate
- Output is 1 only when all inputs are 1.
- Boolean Expression: Y = A · B

### 5.2 OR Gate
- Output is 1 when at least one input is 1.
- Boolean Expression: Y = A + B

### 5.3 NOT Gate
- Produces the opposite of the input.
- Boolean Expression: Y = A'

### 5.4 NAND Gate
- Opposite of AND Gate.
- Output is 0 only when all inputs are 1.
- Boolean Expression: Y = (A · B)'

### 5.5 NOR Gate
- Opposite of OR Gate.
- Output is 1 only when all inputs are 0.
- Boolean Expression: Y = (A + B)'

### 5.6 XOR Gate
- Output is 1 when the inputs are different.
- Boolean Expression: Y = A ⊕ B

### 5.7 XNOR Gate
- Output is 1 when the inputs are the same.
- Boolean Expression: Y = (A ⊕ B)'
<img width="764" height="419" alt="image" src="https://github.com/user-attachments/assets/abf4c369-2d5c-481e-b427-4962567ffd62" />

## 6. Universal Gates

NAND and NOR are called Universal Gates.

**Reason:** Any basic logic gate or digital logic circuit can be implemented using only NAND gates or only NOR gates.

<img width="708" height="457" alt="image" src="https://github.com/user-attachments/assets/9d68e84f-340a-4921-9f60-fac110f61921" />

### NAND Gate Implementation

| Required Gate | NAND Implementation |
|---|---|
| NOT | A NAND A |
| AND | (A NAND B) NAND (A NAND B) |
| OR | (A NAND A) NAND (B NAND B) |

### NOR Gate Implementation

| Required Gate | NOR Implementation |
|---|---|
| NOT | A NOR A |
| OR | (A NOR B) NOR (A NOR B) |
| AND | (A NOR A) NOR (B NOR B) |

## 7. Important Laws of Logic Gates

### Identity Laws
- A + 0 = A
- A · 1 = A

### Null Laws
- A + 1 = 1
- A · 0 = 0

### Idempotent Laws
- A + A = A
- A · A = A

### Complement Laws
- A + A' = 1
- A · A' = 0

### Double Complement Law
- (A')' = A

### De Morgan's Laws we used it when we transfer from to another gate such as AND to OR ,OR to NOR vise versa
- (A · B)' = A' + B'
- (A + B)' = A' · B'

## 8. XOR and XNOR Difference

| XOR | XNOR |
|---|---|
| Different inputs → 1 | Same inputs → 1 |
| Same inputs → 0 | Different inputs → 0 |
| Used in adders | Used in equality comparators |

## 8. NAND and NOR are called Universal Gates.


<img width="1143" height="663" alt="image" src="https://github.com/user-attachments/assets/c82bd20a-fb73-44fa-87a7-1b9cec2abc54" />
<img width="991" height="664" alt="image" src="https://github.com/user-attachments/assets/1f7311ec-db6e-4067-9196-50f962840d87" />

<img width="1157" height="664" alt="image" src="https://github.com/user-attachments/assets/33a55c7b-03e6-432b-9f2c-6afb829edbef" />
<img width="1126" height="565" alt="image" src="https://github.com/user-attachments/assets/ec305895-bbfd-4a9b-9764-8f7f94194ec2" />
<img width="1126" height="565" alt="image" src="https://github.com/user-attachments/assets/2f651d15-5593-471c-a634-367ce82a31a6" />
<img width="1050" height="430" alt="image" src="https://github.com/user-attachments/assets/d22adab9-1054-4f1b-9068-fc5d2fd4a5af" />

<img width="1252" height="699" alt="image" src="https://github.com/user-attachments/assets/f41f7ec2-62ae-48a0-8494-ba74e601ad10" />
<img width="923" height="483" alt="image" src="https://github.com/user-attachments/assets/2f7209df-adb4-4e83-aa35-67aa6359e68c" />
<img width="535" height="729" alt="image" src="https://github.com/user-attachments/assets/7bf708fe-7703-44a9-b148-c2c4ad51b327" />
<img width="1042" height="600" alt="image" src="https://github.com/user-attachments/assets/ed0f49fc-7045-4b78-9c3e-3c4a026cefbc" />
<img width="1111" height="236" alt="image" src="https://github.com/user-attachments/assets/13cb5923-d4f1-46b7-b457-a50ffb4ce5e6" />
<img width="786" height="285" alt="image" src="https://github.com/user-attachments/assets/e8a10746-91b8-47f2-9bed-4fee09abdaae" />
<img width="962" height="592" alt="image" src="https://github.com/user-attachments/assets/d7715e91-517d-42c7-bc9c-0d016d7d0199" />


## 9. Applications of Logic Gates

- CPU and ALU
- Half Adder and Full Adder
- Multiplexer and Demultiplexer
- Encoder and Decoder
- Registers and Flip-Flops
- Digital Counters
- Memory Circuits



**Logic Gates are the fundamental building blocks of Digital Electronics.**
