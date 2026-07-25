## Project Description

**Approximate BFloat16 Floating-Point Unit (FPU)** designed and implemented at the transistor level using Cadence Virtuoso.

This project implements a hardware **Floating-Point Multiplier/Adder Unit** for the **bfloat16 (Brain Floating Point)** format which is a 16-bit floating-point representation widely adopted in AI/ML accelerators for its balance between dynamic range and hardware efficiency. Unlike IEEE 754 half-precision (FP16), bfloat16 retains the full 8-bit exponent of FP32 while truncating the mantissa to 7 bits, making it well-suited for deep learning workloads where range matters more than precision.

The design follows **approximate computing principles**, trading a controlled degree of numerical precision for reduced circuit complexity, lower power consumption, and improved speed. It is an increasingly relevant approach for energy-constrained AI hardware.

### Format Overview

The standard bfloat16 format consists of:
- **1-bit Sign (S)**
- **8-bit Exponent (E)**
- **7-bit Mantissa (M)**

### Architecture

| Stage | Function | Implementation |
|---|---|---|
| **Sign** | Computes the result sign | XOR gate, custom CMOS logic |
| **Exponent** | Adds the two exponents | 8-bit Ripple Carry Adder (1 Half Adder + 7 Full Adders) built from CMOS XOR, AND, OR gates |
| **Mantissa** | Multiplies the two mantissas | 7×7 Array Multiplier, reusing the same custom half adder/full adder cells |

All logic gates (XOR, AND, OR, half adders, full adders) were designed from scratch at the **CMOS transistor level** in Cadence Virtuoso, rather than using standard cell libraries as it gives full control over the transistor sizing and approximate design trade-offs.

### Output Format

Due to the nature of full-width addition and multiplication (no truncation/rounding stage implemented), the raw output is wider than standard bfloat16:
- **1-bit Sign**
- **9-bit Exponent** (carry-out preserved from the ripple carry adder)
- **14-bit Mantissa** (full product of two 7-bit operands)

This raw output can optionally be rounded/normalized back to the standard 16-bit bfloat16 format in a future extension.

### Tools & Methodology

- **Design Environment:** Cadence Virtuoso (Schematic Capture & Simulation)
- **Design Level:** Full-custom CMOS transistor-level design
- **Verification:** Functional simulation via transient/DC analysis in ADE

### Key Highlights

- Fully custom CMOS gate library (no standard cells)
- Modular design: sign, exponent, and mantissa paths independently designed and verified
- Approximate arithmetic approach targeting reduced power/area for AI inference hardware
- Built and simulated entirely in Cadence Virtuoso
