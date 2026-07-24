## Simulation & Verification

To verify the correctness of each functional block (Sign, Exponent, Mantissa) at the schematic level in Cadence Virtuoso, the following test vectors were applied.

### Test Inputs

| Field | Operand 1 | Operand 2 |
|---|---|---|
| **Sign (S)** | S1 = 0 | S2 = 1 |
| **Exponent (E)** | E1 = 01111111 | E2 = 10000000 |
| **Mantissa (M)** | M1 = 1000000 | M2 = 0100000 |

### Expected Outputs

| Field | Computation | Expected Result |
|---|---|---|
| **Sign** | S1 ⊕ S2 = 0 ⊕ 1 | **1** |
| **Exponent** | E1 + E2 = 127 + 128 = 255 | **0 11111111** (9-bit, no carry-out) |
| **Mantissa** | M1 × M2 = 64 × 32 = 2048 | **00100000000000** (14-bit) |

### Final Output Vector

| Sign (1-bit) | Exponent (9-bit) | Mantissa (14-bit) |
|---|---|---|
| 1 | 011111111 | 00100000000000 |

### Verification Method

Each sub-block (Sign XOR, 8-bit Ripple Carry Adder, 7×7 Array Multiplier) was simulated independently in Cadence Virtuoso ADE using transient analysis with the above input vectors, and the output waveforms were checked against the expected results computed manually.
