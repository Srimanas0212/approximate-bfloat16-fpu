## Theory

This section covers the fundamental building blocks of the design, starting from basic CMOS logic gates up to the arithmetic units built from them.

### 1. Basic Logic Gates

All gates below were designed at the transistor level using CMOS logic (PMOS pull-up network + NMOS pull-down network).

#### AND Gate

| A | B | Y = A·B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

#### OR Gate

| A | B | Y = A+B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

#### NAND Gate

| A | B | Y = (A·B)' |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

#### NOR Gate

| A | B | Y = (A+B)' |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

#### XOR Gate

| A | B | Y = A⊕B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

---

### 2. Half Adder

A Half Adder adds two single-bit binary numbers and produces a **Sum** and a **Carry**.

**Equations:**
- Sum = A ⊕ B
- Carry = A · B

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

---

### 3. Full Adder

A Full Adder adds three single-bit inputs which are two operand bits (A, B) and a carry-in (Cin) producing a **Sum** and a **Carry-out (Cout)**. It is typically built using two Half Adders and an OR gate.

**Equations:**
- Sum = A ⊕ B ⊕ Cin
- Cout = (A · B) + (Cin · (A ⊕ B))

| A | B | Cin | Sum | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

---

### 4. Ripple Carry Adder (Exponent Path)

An N-bit Ripple Carry Adder is built by chaining N Full Adders (with the LSB stage as a Half Adder, since there is no incoming carry), where the Carry-out of each stage feeds into the Carry-in of the next.

For this design, an **8-bit Ripple Carry Adder** (1 Half Adder + 7 Full Adders) is used to add the two 8-bit exponents, producing a 9-bit result (8-bit sum + carry-out).

**General Formula (N-bit):**
- Sum[i] = A[i] ⊕ B[i] ⊕ Cin[i]
- Cout[i] = (A[i] · B[i]) + (Cin[i] · (A[i] ⊕ B[i]))
- Cin[i+1] = Cout[i]

---

### 5. Array Multiplier (Mantissa Path)

An Array Multiplier computes the product of two binary numbers using an array of AND gates (to generate partial products) followed by a network of Half Adders and Full Adders (to sum the partial products with appropriate bit-shifting).

**General Formula (M×N multiplier):**

For two binary numbers A (M bits) and B (N bits):

- Partial Product: PP[i][j] = A[i] · B[j]
- Product: P = A × B, where P has up to (M + N) bits

Each partial product row is shifted left by its bit position and summed using Half Adders (for the first row/edge cases) and Full Adders (for internal bit summation with carry propagation), analogous to the manual long-multiplication process.

For this design, a **7×7 Array Multiplier** is used to multiply the two 7-bit mantissas, producing a 14-bit product using the same custom Half Adder and Full Adder cells designed for the exponent path.

---
