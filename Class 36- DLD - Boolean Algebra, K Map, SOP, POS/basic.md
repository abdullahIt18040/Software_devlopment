

# Product of Sum (POS) and Sum of Products (SOP) – DLD
<img width="956" height="549" alt="image" src="https://github.com/user-attachments/assets/2e7f06c0-b540-46ca-87a5-4d164afaaede" />

## 1. Sum of Products (SOP)

**Definition:** In SOP, multiple Product (AND) terms are combined using Sum (OR) operation.
<img width="647" height="372" alt="image" src="https://github.com/user-attachments/assets/545b059b-9c86-4ba2-9539-0513f30a7f71" />

- Product = AND (.)
- Sum = OR (+)
- SOP = AND → OR
- Based on Minterms (Σ).

**Example:**

\[
F(A,B)=AB+\bar{A}B
\]

Explanation:
- `AB` = Product term (AND).
- `A'B` = Product term (AND).
- Both terms are combined using OR (+).

**Logic Gate:** AND gates followed by an OR gate.

---

## 2. Product of Sums (POS)

**Definition:** In POS, multiple Sum (OR) terms are combined using Product (AND) operation.
<img width="498" height="335" alt="image" src="https://github.com/user-attachments/assets/c04c880b-48ba-4a53-9c0a-9c5fbc0b4018" />

- Sum = OR (+)
- Product = AND (.)
- POS = OR → AND
- Based on Maxterms (Π).

**Example:**

\[
F(A,B)=(A+B)(\bar{A}+B)
\]

Explanation:
- `(A+B)` = Sum term (OR).
- `(A'+B)` = Sum term (OR).
- Both terms are combined using AND (.).

**Logic Gate:** OR gates followed by an AND gate.

---

## 3. Difference Between SOP and POS

| Topics | SOP | POS |
|---|---|---|
| Full Form | Sum of Products | Product of Sums |
| First Operation | AND | OR |
| Second Operation | OR | AND |
| Gate Sequence | AND → OR | OR → AND |
| Boolean Terms | Product Terms | Sum Terms |
| Based On | Minterms | Maxterms |
| Symbol | Σ (Sigma) | Π (Pi) |

---
<img width="663" height="398" alt="image" src="https://github.com/user-attachments/assets/43153526-a425-4f49-b8f7-4a110b3e358d" />
<img width="657" height="411" alt="image" src="https://github.com/user-attachments/assets/51020b0a-0d25-4e07-97ef-1fe0d851317a" />
<img width="429" height="251" alt="image" src="https://github.com/user-attachments/assets/6ee0c217-6a2f-4dc3-94e3-bf3ff27970e4" />

## 4. Easy Tricks to Remember

**SOP:**
- First AND, then OR.
- Multiplication before Addition.
- Example: `AB + CD`

**POS:**
- First OR, then AND.
- Addition before Multiplication.
- Example: `(A+B)(C+D)`

---
সহজভাবে: Boolean expression-কে simplify করে সবচেয়ে কম AND ও OR operation দিয়ে প্রকাশ করাকে Minimal SOP Form বলে।
<img width="501" height="154" alt="image" src="https://github.com/user-attachments/assets/2fd843fa-a396-481a-b8b2-5d06adcd839c" />

<img width="869" height="490" alt="image" src="https://github.com/user-attachments/assets/6d04d5cf-bf71-446b-b7f0-160bed2d27b7" />
<img width="1013" height="454" alt="image" src="https://github.com/user-attachments/assets/fee7486f-784f-4dd9-a393-09f9021f504a" />
<img width="975" height="541" alt="image" src="https://github.com/user-attachments/assets/f456b6e3-3378-40b7-8877-75d1160f8c86" />

## SUM of PRODUCT(SOP) can be represent 3 wayas theses wayes.

<img width="999" height="231" alt="image" src="https://github.com/user-attachments/assets/a31e9cbf-2dba-451d-a422-ba0842303f59" />

## PRODUCT of sum (pos) can be represent 2 wayas theses wayes.

<img width="994" height="539" alt="image" src="https://github.com/user-attachments/assets/9b02513f-d9d6-4dce-b419-2355fe3c2d18" />


<img width="1028" height="467" alt="image" src="https://github.com/user-attachments/assets/e397dede-a221-46e8-aaa3-b21a3d3e28bf" />
For 2 variable left side 1 variable so 2^v = 2^1 =2 , 00,10, right side o 1 variable so 2^1 =2 00,01

<img width="1133" height="598" alt="image" src="https://github.com/user-attachments/assets/8b9dd348-251e-46d1-8fb2-a30da7ce74e6" />
For 4 variable left side 1 variable so 2^v = 2^1 =2 (0-1), 00,10, right side o 2 variable so 2^2 =4(0-3) 00,01,10,11
 SOP  e  A=1 and A^ bar = 0
<img width="843" height="602" alt="image" src="https://github.com/user-attachments/assets/1dff4308-b834-4c95-8e32-7ba21e1109f4" />

 <img width="1047" height="438" alt="image" src="https://github.com/user-attachments/assets/8c0f1c35-1f35-490a-974b-4184bd6e64a1" />

<img width="1176" height="575" alt="image" src="https://github.com/user-attachments/assets/45c2f163-92bf-4a1e-9e70-2184c0725db4" />
<img width="1056" height="396" alt="image" src="https://github.com/user-attachments/assets/e0c5e6b4-5253-48a0-a4ef-7eb94f80b59d" />
<img width="1037" height="461" alt="image" src="https://github.com/user-attachments/assets/75763d92-d53c-4157-b33f-76860dc6aa7f" />

## if 1 element contain only one group .then single element create group
## how many way can create group
<img width="822" height="297" alt="image" src="https://github.com/user-attachments/assets/5adde3ee-409d-4be7-a8b8-be3ca11f548f" />
<img width="922" height="218" alt="image" src="https://github.com/user-attachments/assets/400cf8a8-f942-4ad3-9319-1e1dc4d2f427" />


<img width="764" height="479" alt="image" src="https://github.com/user-attachments/assets/c053340c-ce44-43ad-9e2f-16bdc4beb005" />

<img width="902" height="390" alt="image" src="https://github.com/user-attachments/assets/bd0bf512-7f99-44c2-9076-b91ea8065166" />

<img width="875" height="459" alt="image" src="https://github.com/user-attachments/assets/eaeb3fa2-4e5a-492e-aab7-cab0bcb7e415" />
<img width="897" height="475" alt="image" src="https://github.com/user-attachments/assets/91dde2b1-3b37-47c3-8d56-094bf0c64193" />

common gula nibo
<img width="951" height="521" alt="image" src="https://github.com/user-attachments/assets/32eb1cc9-b6bb-4c47-9440-9b224003ef0a" />
<img width="903" height="485" alt="image" src="https://github.com/user-attachments/assets/5950bff3-c610-4bbf-824c-03cd4bcc23f9" />
<img width="597" height="315" alt="image" src="https://github.com/user-attachments/assets/bd7c8178-1525-48f7-a75d-8a9ea88256b8" />
<img width="786" height="496" alt="image" src="https://github.com/user-attachments/assets/369a1878-689c-4ca5-86db-ccb5ef38674a" />
<img width="955" height="532" alt="image" src="https://github.com/user-attachments/assets/158c1057-16db-47a6-936f-6029c14a05d1" />

When all box value 1 for 2,3,4,etc  variable  result is 1
<img width="569" height="320" alt="image" src="https://github.com/user-attachments/assets/67468d69-feb9-410a-bcdf-f08fc87aba99" />
##  solve it 
 <img width="776" height="388" alt="image" src="https://github.com/user-attachments/assets/9e2072af-aa0c-4e66-9a65-dda018f47b09" />

## NOW SOP then POS
## Sop
<img width="829" height="426" alt="image" src="https://github.com/user-attachments/assets/b5682d90-b51c-428a-9e40-e449a53400b3" />
<img width="843" height="602" alt="image" src="https://github.com/user-attachments/assets/ce6e7a8b-f4c3-4ec1-afdb-c3e961ba6e37" />

## POS: 
<img width="1051" height="533" alt="image" src="https://github.com/user-attachments/assets/881da4b0-14a8-4eb4-92b2-95ce9b4aaf9c" />

<img width="786" height="373" alt="image" src="https://github.com/user-attachments/assets/14b59e72-02aa-47bf-b42e-2a26d1c0340b" />
<img width="772" height="520" alt="image" src="https://github.com/user-attachments/assets/d5d30f1d-aba5-4a33-b69e-ca529b3dcc7e" />

## Q1 :Solve this equition using k-map
<img width="591" height="91" alt="image" src="https://github.com/user-attachments/assets/8213bd26-0a24-4661-b1e5-b77bb87c6e4f" />
<img width="795" height="334" alt="image" src="https://github.com/user-attachments/assets/e5340011-4b62-4949-9767-d5e4b5106bda" />
<img width="823" height="329" alt="image" src="https://github.com/user-attachments/assets/80a03c46-03a7-43ed-ac44-8948a7c8695b" />

<img width="726" height="253" alt="image" src="https://github.com/user-attachments/assets/0d046e09-3b1b-4055-8b62-7245923e5246" />

## Q2: Solve this
<img width="787" height="397" alt="image" src="https://github.com/user-attachments/assets/df10ca5d-191e-46ed-a8f9-dac071e5b819" />
<img width="1053" height="573" alt="image" src="https://github.com/user-attachments/assets/07f73b94-9bf0-40b7-8886-649bd97257ab" />

![Uploading image.png…]()

