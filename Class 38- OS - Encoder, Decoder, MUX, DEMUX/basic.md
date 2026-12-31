# Encoder and Decoder

## 1. Encoder

An Encoder is a combinational logic circuit that converts 2^n input lines into n output lines.
<img width="786" height="658" alt="image" src="https://github.com/user-attachments/assets/c316ab37-843b-4311-adf6-5296bb3a9806" />
<img width="944" height="503" alt="image" src="https://github.com/user-attachments/assets/ed277cce-0845-489f-8f6a-f62588b23b64" />

<img width="884" height="498" alt="image" src="https://github.com/user-attachments/assets/90a1b3b3-2d7a-444e-bcde-139f5717c097" />
<img width="988" height="491" alt="image" src="https://github.com/user-attachments/assets/36c4021d-9b9c-4e65-9b8d-9bb053a06b91" />


### Formula

```text
Input  = 2^n
Output = n
```

### Example: 4-to-2 Encoder

- Input: D0, D1, D2, D3
- Output: A1, A0

### Truth Table

| D3 | D2 | D1 | D0 | A1 | A0 |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |

### Boolean Expressions

```text
A1 = D2 + D3
A0 = D1 + D3
```

## 2. Decoder

A Decoder is a combinational logic circuit that converts n input lines into 2^n output lines.
<img width="933" height="545" alt="image" src="https://github.com/user-attachments/assets/3b4421a1-42e6-46c3-bb1d-ff42615b5b46" />
<img width="938" height="563" alt="image" src="https://github.com/user-attachments/assets/c38ad3db-d46a-4c07-a042-91f3f41e4b51" />


### Formula

```text
Input  = n
Output = 2^n
```

### Example: 2-to-4 Decoder

- Input: A1, A0
- Output: Y0, Y1, Y2, Y3

### Truth Table

| A1 | A0 | Y0 | Y1 | Y2 | Y3 |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

### Boolean Expressions

```text
Y0 = A1'A0'
Y1 = A1'A0
Y2 = A1A0'
Y3 = A1A0
```

## 3. Encoder vs Decoder

| Encoder | Decoder |
|---|---|
| More inputs | Fewer inputs |
| Fewer outputs | More outputs |
| Converts input into binary code | Converts binary code into output |
| 4-to-2 | 2-to-4 |
| Keyboard encoding | Memory address decoding |

## 4. Applications

### Encoder
- Keyboard
- Digital Keypad
- Priority Interrupt System

### Decoder
- Memory Address Decoding
- 7-Segment Display
- Instruction Decoding

## 5. Important Points

- Encoder and Decoder are combinational circuits.
- Encoder reduces the number of output lines.
- Decoder increases the number of output lines.
- Priority Encoder handles multiple active inputs.
- Decoder activates a specific output based on binary input.

**Remember: Encoder = Many to Few. Decoder = Few to Many.**
