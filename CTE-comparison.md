## Overview

The Coefficient of Thermal Expansion (CTE) describes how the dimensions of a material change with temperature.

CTE is one of the most critical parameters in:

* Semiconductor packaging
* GaN-on-diamond systems
* RF devices
* AI accelerators
* Power electronics
* Thermal interface engineering
* Metallization systems
* Optical modules
* Advanced substrates

CTE mismatch between materials creates:

```text id="1y6f8w"
Mechanical stress
-> warpage
-> cracking
-> delamination
-> reliability degradation
```

---

# Definition of CTE

## Linear Thermal Expansion Coefficient

The linear coefficient of thermal expansion is defined as:

```text id="gpf2v2"
alpha = (1/L0) * (dL/dT)
```

Where:

| Parameter | Description                          |
| --------- | ------------------------------------ |
| alpha     | Linear thermal expansion coefficient |
| L0        | Original length                      |
| dL        | Change in length                     |
| dT        | Temperature change                   |

Typical unit:

```text id="m4q7e0"
10^-6 /K
```

or:

```text id="t8v52u"
ppm/K
```

---

# Physical Origin of Thermal Expansion

## Atomic Bond Anharmonicity

Thermal expansion occurs because atomic bonds are not perfectly symmetric.

```text id="d6x4n9"
Temperature increase
-> larger atomic vibration amplitude
-> increased average atomic spacing
-> material expansion
```

Materials with stronger atomic bonds generally exhibit:

```text id="n8u7r1"
Lower CTE
```

Diamond is a classic example.

---

# Importance of CTE Matching

## Semiconductor Packaging Perspective

In advanced electronic systems:

```text id="v4t0z5"
CTE mismatch
is often more important
than absolute thermal conductivity
```

Large mismatch causes:

| Failure Mode     | Description              |
| ---------------- | ------------------------ |
| Delamination     | Interface separation     |
| Die cracking     | Brittle fracture         |
| Solder fatigue   | Cyclic mechanical damage |
| Warpage          | Package deformation      |
| Voiding          | Interface degradation    |
| Reliability loss | Long-term failure        |

---

# Typical CTE Values

## Semiconductor and Thermal Materials

| Material                | CTE (10^-6 /K) |
| ----------------------- | -------------: |
| Diamond                 |      0.8 ~ 1.2 |
| Silicon                 |            2.6 |
| Silicon Carbide (SiC)   |      4.0 ~ 4.5 |
| Aluminum Nitride (AlN)  |      4.5 ~ 5.3 |
| GaN                     |      3.2 ~ 5.6 |
| Gallium Arsenide (GaAs) |      5.8 ~ 6.9 |
| Alumina (Al2O3)         |          6 ~ 8 |
| Titanium                |      8.5 ~ 9.5 |
| Kovar                   |           ~5.9 |
| Tungsten                |      4.5 ~ 5.7 |
| Molybdenum              |      5.0 ~ 5.5 |
| Copper                  |      16.5 ~ 17 |
| Gold                    |            ~14 |
| Silver                  |            ~19 |
| Aluminum                |        22 ~ 23 |
| Solder alloys           |        20 ~ 28 |
| Epoxy                   |        40 ~ 80 |
| Silicone TIMs           |       30 ~ 300 |

Values vary with temperature and crystal orientation. ([[集成微制造实验室](https://cleanroom.byu.edu/cte_materials?utm_source=chatgpt.com)][1])

---

# CTE Classification

## Relative Expansion Categories

| Category      | Typical CTE Range |
| ------------- | ----------------: |
| Ultra-low CTE |                <2 |
| Low CTE       |             2 ~ 6 |
| Medium CTE    |            6 ~ 12 |
| High CTE      |               >12 |

---

# Thermal Stress Equation

## Basic Thermomechanical Relation

Thermal stress can be approximated as:

```text id="w7m2q9"
sigma = E * alpha * deltaT
```

For CTE mismatch systems:

```text id="q2r5k1"
sigma = E * (alpha1 - alpha2) * deltaT
```

Where:

| Parameter | Description        |
| --------- | ------------------ |
| sigma     | Thermal stress     |
| E         | Young's modulus    |
| alpha     | CTE                |
| deltaT    | Temperature change |

---

# Thermal Expansion Behavior

## Relative Expansion Visualization

```mermaid id="v5h9p4"
flowchart LR

A[Low CTE Material]
--> B[Small Expansion]

C[High CTE Material]
--> D[Large Expansion]
```

---

# Diamond vs Common Materials

## Diamond CTE Advantage

Diamond has one of the lowest CTE values among engineering materials.

| Material | CTE (10^-6 /K) |
| -------- | -------------: |
| Diamond  |             ~1 |
| Silicon  |           ~2.6 |
| Copper   |            ~17 |
| Aluminum |            ~23 |

This provides:

```text id="j5f1u3"
Excellent dimensional stability
```

but also creates major integration challenges with metals.

---

# Diamond-to-Copper Mismatch

## Severe Thermomechanical Challenge

```mermaid id="u0v8c7"
flowchart TB

A[Diamond]
--> B[Large CTE Mismatch]
--> C[Thermal Stress]
--> D[Potential Delamination]
```

Approximate mismatch:

```text id="a6t4r8"
Copper CTE
~
17x larger than diamond
```

---

# GaN-on-Diamond CTE Analysis

## Thermal Stress Problem

GaN-on-diamond systems experience strong thermal stress during:

* Growth
* Bonding
* Thermal cycling
* High-power operation

Typical values:

| Material | CTE (10^-6 /K) |
| -------- | -------------: |
| Diamond  |             ~1 |
| GaN      |      3.2 ~ 5.6 |
| Silicon  |            2.6 |

Large mismatch contributes to wafer bow and stress formation. ([[arXiv](https://arxiv.org/abs/2102.09664?utm_source=chatgpt.com)][2])

---

# GaN-on-Diamond Structure

```mermaid id="n2m8w5"
flowchart TB

A[GaN Device Layer]
--> B[Transition Layer]
--> C[Diamond Layer]
--> D[Metal Baseplate]
```

---

# Copper-Diamond Composite Concept

## CTE Engineering Strategy

Copper-diamond composites are designed to achieve:

```text id="z3x7k2"
High thermal conductivity
+
Moderate CTE
```

Typical composite target:

| Property             |   Typical Range |
| -------------------- | --------------: |
| Thermal conductivity | 400 ~ 800 W/m·K |
| CTE                  |    5 ~ 10 ppm/K |

These values better match semiconductor materials. ([[MDPI](https://www.mdpi.com/1996-1944/2/4/2467?utm_source=chatgpt.com)][3])

---

# CTE Matching in Semiconductor Packaging

## Ideal Matching Strategy

```mermaid id="p6n1s8"
flowchart LR

A[Semiconductor]
--> B[CTE-Matched Substrate]
--> C[CTE-Matched TIM]
--> D[CTE-Compatible Heat Sink]
```

---

# Silicon Packaging Example

## Common Matching Systems

| Material Pair      | CTE Compatibility |
| ------------------ | ----------------- |
| Silicon + AlN      | Good              |
| Silicon + Kovar    | Good              |
| Silicon + Copper   | Poor              |
| Silicon + Aluminum | Very poor         |

---

# CTE in TIM Materials

## Polymer Expansion Challenge

Most polymer TIMs have high CTE.

| TIM Type              | Typical CTE |
| --------------------- | ----------: |
| Silicone grease       |   100 ~ 300 |
| Epoxy TIM             |     40 ~ 80 |
| Metal TIM             |     15 ~ 25 |
| Diamond composite TIM |      5 ~ 20 |

High TIM expansion may cause:

* Pump-out
* Interface degradation
* Reliability failure

---

# CTE and Thermal Cycling

## Reliability Impact

Repeated thermal cycling causes:

```text id="h9u2r6"
Expansion
-> contraction
-> cyclic stress
-> fatigue failure
```

Critical in:

* EV power modules
* AI accelerators
* RF amplifiers
* Optical modules

---

# Thermal Fatigue Mechanism

```mermaid id="y8v3n0"
flowchart LR

A[Temperature Cycling]
--> B[CTE Mismatch]
--> C[Mechanical Stress]
--> D[Crack Formation]
--> E[Failure]
```

---

# CTE of Metals

## Common Packaging Metals

| Metal      | CTE (10^-6 /K) |
| ---------- | -------------: |
| Copper     |            ~17 |
| Aluminum   |            ~23 |
| Gold       |            ~14 |
| Silver     |            ~19 |
| Nickel     |            ~13 |
| Titanium   |             ~9 |
| Tungsten   |           ~4.5 |
| Molybdenum |             ~5 |

Tungsten and molybdenum are frequently used because their CTE better matches semiconductors.

---

# CTE of Ceramics

## Advanced Ceramic Materials

| Ceramic      | CTE (10^-6 /K) |
| ------------ | -------------: |
| AlN          |      4.5 ~ 5.3 |
| Si3N4        |             ~3 |
| SiC          |      4.1 ~ 5.2 |
| Alumina      |          6 ~ 8 |
| Fused silica |           ~0.5 |

Ceramics provide:

```text id="c5m9q1"
Low CTE
+
electrical insulation
+
high thermal stability
```

([[摩根陶瓷](https://www.morgantechnicalceramics.com/en-gb/ceramics-101/thermal-properties-of-ceramics/coefficient-of-thermal-expansion/?utm_source=chatgpt.com)][4])

---

# CTE of Composite Materials

## Engineered Expansion Control

Composite materials allow tailored CTE.

Examples:

| Composite  |           Typical CTE |
| ---------- | --------------------: |
| Cu-Mo-Cu   |                6 ~ 10 |
| Cu-W       |                 6 ~ 8 |
| Cu-diamond |                5 ~ 10 |
| CFRP       | Near zero to positive |

---

# Negative Thermal Expansion Materials

## Special Materials

Some materials exhibit negative thermal expansion (NTE).

```text id="b4r8v2"
Temperature increase
-> contraction
```

Examples:

| Material         |   Approximate CTE |
| ---------------- | ----------------: |
| Zerodur          |         Near zero |
| ALLVAR alloys    |          Negative |
| Certain ceramics | Slightly negative |

These materials are useful for precision optics and aerospace systems.

---

# CTE and Young's Modulus

## Combined Stress Effect

CTE alone does not determine stress.

Thermal stress also depends on stiffness.

```text id="x1f7n6"
High modulus
+
large CTE mismatch
=
high stress
```

Diamond is especially challenging because:

```text id="s8w6k4"
Very low CTE
+
extremely high modulus
```

---

# CTE in AI Accelerators

## Advanced Packaging Challenge

Modern AI packages contain:

* Silicon interposers
* HBM stacks
* Copper heat spreaders
* TIM layers
* Organic substrates

These systems experience:

```text id="d3k1v9"
Complex multi-material stress interaction
```

---

# CTE in EV Power Electronics

## Power Cycling Reliability

Power modules experience:

* Rapid heating
* Rapid cooling
* Large temperature swings

CTE mismatch strongly affects:

| Component          | Failure Risk |
| ------------------ | ------------ |
| Solder joints      | High         |
| Wire bonds         | High         |
| Ceramic substrates | Moderate     |
| TIM interfaces     | High         |

---

# CTE Optimization Strategies

## Engineering Approaches

### Material Matching

```text id="r5w2m8"
Select materials
with similar CTE
```

### Compliant Interfaces

```text id="u8q6f3"
Use soft TIMs
to absorb stress
```

### Composite Engineering

```text id="t1k4n7"
Tailor CTE
using composites
```

### Thickness Optimization

```text id="m6v2p1"
Reduce thick rigid layers
```

---

# Wafer Bow Effect

## Thermal Expansion Curvature

CTE mismatch in thin-film systems causes wafer bow.

```mermaid id="e7r9q2"
flowchart TB

A[Film Expansion]
--> B[Substrate Constraint]
--> C[Mechanical Curvature]
--> D[Wafer Bow]
```

---

# CTE Measurement Methods

## Common Characterization Techniques

| Method                          | Description                    |
| ------------------------------- | ------------------------------ |
| Dilatometry                     | Direct expansion measurement   |
| Thermomechanical analysis (TMA) | Dimensional change measurement |
| XRD thermal expansion           | Lattice expansion              |
| Optical interferometry          | Precision displacement         |

---

# Temperature Dependence of CTE

## Nonlinear Behavior

CTE is not constant.

```text id="w2r8m5"
CTE varies with temperature
```

For many materials:

```text id="n4v7k1"
Higher temperature
-> larger CTE
```

Therefore CTE values should always specify:

* Temperature range
* Crystal orientation
* Measurement method

---

# Key Engineering Conclusions

## Important Design Principles

### 1. CTE mismatch drives packaging reliability

```text id="q9v6k2"
Large CTE mismatch
-> thermal stress
-> mechanical failure
```

---

### 2. Thermal conductivity alone is insufficient

```text id="f7k2m4"
High thermal conductivity
without CTE compatibility
can still fail
```

---

### 3. Diamond creates both opportunity and challenge

```text id="v1m5r8"
Ultra-low CTE
+
ultra-high conductivity
=
excellent thermal material
but difficult integration
```

---

### 4. Composite materials are increasingly important

```text id="y4t8n6"
Engineered composites
allow simultaneous optimization
of CTE and thermal conductivity
```

---

# References

## Scientific References

1. [[BYU Cleanroom — Coefficient of Thermal Expansion Tables](https://cleanroom.byu.edu/cte_materials?utm_source=chatgpt.com)](https://cleanroom.byu.edu/cte_materials?utm_source=chatgpt.com) ([(https://cleanroom.byu.edu/cte_materials?utm_source=chatgpt.com)][1])

2. [[Morgan Technical Ceramics — Thermal Expansion of Ceramics](https://www.morgantechnicalceramics.com/en-gb/ceramics-101/thermal-properties-of-ceramics/coefficient-of-thermal-expansion/?utm_source=chatgpt.com)](https://www.morgantechnicalceramics.com/en-gb/ceramics-101/thermal-properties-of-ceramics/coefficient-of-thermal-expansion/?utm_source=chatgpt.com) ([(https://www.morgantechnicalceramics.com/en-gb/ceramics-101/thermal-properties-of-ceramics/coefficient-of-thermal-expansion/?utm_source=chatgpt.com)][4])

3. [[MDPI — Thermal Conductivity of Diamond Composites](https://www.mdpi.com/1996-1944/2/4/2467?utm_source=chatgpt.com)](https://www.mdpi.com/1996-1944/2/4/2467?utm_source=chatgpt.com) ([[MDPI](https://www.mdpi.com/1996-1944/2/4/2467?utm_source=chatgpt.com)][3])

4. [[Engineering Toolbox — Linear Expansion Coefficients](https://www.engineeringtoolbox.com/linear-expansion-coefficients-d_95.html?utm_source=chatgpt.com)](https://www.engineeringtoolbox.com/linear-expansion-coefficients-d_95.html?utm_source=chatgpt.com) ([(https://www.engineeringtoolbox.com/linear-expansion-coefficients-d_95.html?utm_source=chatgpt.com)][5])

5. [[arXiv — Thermal Stress Modelling of Diamond on GaN/III-Nitride Membranes](https://arxiv.org/abs/2102.09664?utm_source=chatgpt.com)](https://arxiv.org/abs/2102.09664?utm_source=chatgpt.com) ([[arXiv](https://arxiv.org/abs/2102.09664?utm_source=chatgpt.com)][2])

6. [[American Elements — Thermal Expansion Coefficient Database](https://americanelements.com/thermal-expansion-coe.html?utm_source=chatgpt.com)](https://americanelements.com/thermal-expansion-coe.html?utm_source=chatgpt.com) ([(https://americanelements.com/thermal-expansion-coe.html?utm_source=chatgpt.com)][6])

