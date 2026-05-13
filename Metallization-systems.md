## Overview

Metallization systems are engineered metal layer structures deposited onto semiconductor, ceramic, or diamond surfaces to enable:

* Electrical interconnection
* Thermal conduction
* Die attachment
* Wire bonding
* Soldering
* Packaging integration
* Corrosion protection
* Diffusion control

Metallization is one of the most critical technologies in:

* GaN power electronics
* RF devices
* AI accelerators
* Diamond heat spreaders
* Semiconductor packaging
* Optical modules
* Advanced substrates
* Power modules

A metallization system is rarely a single metal layer.

Instead, it is usually a multi-layer stack designed to optimize:

```text id="gx6w13"
Adhesion
+ conductivity
+ diffusion barrier performance
+ solderability
+ reliability
```

---

# Basic Metallization Stack

## Generic Layer Structure

```mermaid id="4y0q8m"
flowchart TB

A[Substrate]
--> B[Adhesion Layer]
--> C[Barrier Layer]
--> D[Seed Layer]
--> E[Functional Metal]
--> F[Protective Finish]
```

---

# Main Functions of Metallization

## Functional Roles

| Layer Function   | Purpose                 |
| ---------------- | ----------------------- |
| Adhesion layer   | Bonding to substrate    |
| Barrier layer    | Prevent diffusion       |
| Seed layer       | Enable electroplating   |
| Conductive layer | Current transport       |
| Wetting layer    | Improve soldering       |
| Protective layer | Oxidation resistance    |
| Bonding layer    | Wire bond compatibility |

---

# Common Metallization Materials

## Frequently Used Metals

| Metal                   | Main Function                  |
| ----------------------- | ------------------------------ |
| Titanium (Ti)           | Adhesion                       |
| Chromium (Cr)           | Adhesion                       |
| Tungsten (W)            | Barrier                        |
| Titanium tungsten (TiW) | Barrier                        |
| Nickel (Ni)             | Barrier/solderable             |
| Gold (Au)               | Oxidation resistance           |
| Copper (Cu)             | Conductivity                   |
| Silver (Ag)             | Conductivity                   |
| Platinum (Pt)           | High-temperature stability     |
| Palladium (Pd)          | Corrosion resistance           |
| Molybdenum (Mo)         | High-temperature compatibility |

---

# Metallization Design Principles

## Layer Optimization

Typical design philosophy:

```text id="x9s4tm"
Substrate adhesion
-> diffusion control
-> conductivity
-> environmental protection
```

Each layer serves a different purpose.

---

# Adhesion Layers

## Interface Bonding

Adhesion layers are deposited directly onto the substrate.

Common materials:

| Material | Typical Application      |
| -------- | ------------------------ |
| Ti       | Diamond, SiC, ceramics   |
| Cr       | Oxides, ceramics         |
| TiW      | Compound semiconductors  |
| Mo       | High-temperature systems |

Typical thickness:

| Material |   Thickness |
| -------- | ----------: |
| Ti       | 20 ~ 200 nm |
| Cr       | 20 ~ 200 nm |
| TiW      | 50 ~ 500 nm |

---

# Diffusion Barrier Layers

## Barrier Function

Barrier layers prevent atomic diffusion between metals.

Without barriers:

```text id="n5xkzq"
Interdiffusion
-> intermetallic formation
-> electrical degradation
-> reliability failure
```

---

# Common Barrier Materials

| Barrier Material | Typical Usage            |
| ---------------- | ------------------------ |
| TiW              | Cu diffusion barrier     |
| Ni               | Solder barrier           |
| Pt               | High-temperature barrier |
| W                | Semiconductor barrier    |
| Ta/TaN           | Advanced ICs             |

---

# Conductive Layers

## Current Carrying Metals

Main conductive layers:

| Metal    | Conductivity |
| -------- | -----------: |
| Silver   |      Highest |
| Copper   |    Excellent |
| Gold     |    Excellent |
| Aluminum |     Moderate |

Copper is widely used because:

```text id="2y6tbt"
High conductivity
+ relatively low cost
```

---

# Protective Finishes

## Surface Protection

Surface finishes prevent oxidation and improve assembly compatibility.

Typical finishes:

| Finish Type      | Function             |
| ---------------- | -------------------- |
| ENIG             | Oxidation resistance |
| ENEPIG           | Wire bonding         |
| Immersion silver | Conductivity         |
| Immersion tin    | Solderability        |
| Gold plating     | Corrosion resistance |

---

# ENIG Structure

## Electroless Nickel Immersion Gold

Widely used PCB and substrate finish.

```mermaid id="6b4fcl"
flowchart TB

A[Copper]
--> B[Electroless Nickel]
--> C[Immersion Gold]
```

Typical thickness:

| Layer  |     Thickness |
| ------ | ------------: |
| Nickel |      3 ~ 7 um |
| Gold   | 0.03 ~ 0.1 um |

Advantages:

* Excellent solderability
* Corrosion resistance
* Flat surface

---

# ENEPIG Structure

## Electroless Nickel Electroless Palladium Immersion Gold

Advanced finish for semiconductor packaging.

```mermaid id="f9f28w"
flowchart TB

A[Copper]
--> B[Nickel]
--> C[Palladium]
--> D[Gold]
```

Advantages:

* Excellent wire bonding
* Improved reliability
* Better corrosion resistance

---

# Metallization on Diamond

## Diamond Metallization Challenge

Diamond is chemically inert.

This creates challenges:

```text id="6s7y2o"
Poor direct metal adhesion
```

Special adhesion layers are required.

---

# Typical Diamond Metallization Stack

```mermaid id="hbx12m"
flowchart TB

A[Diamond]
--> B[Ti or Cr]
--> C[Pt or Ni]
--> D[Au]
```

---

# Diamond Metallization Functions

## Layer Roles

| Layer | Function                  |
| ----- | ------------------------- |
| Ti/Cr | Carbide-forming adhesion  |
| Pt/Ni | Barrier layer             |
| Au    | Bonding/soldering surface |

Titanium is commonly used because:

```text id="iyt5z6"
Ti + C
-> TiC formation
-> strong adhesion
```

---

# Metallization on GaN

## GaN Contact Systems

GaN devices require:

* Ohmic contacts
* Schottky contacts
* Gate metals
* Interconnect metals

---

# Ohmic Contact Metallization

## Typical GaN Ohmic Stack

```mermaid id="z9n2nk"
flowchart TB

A[GaN]
--> B[Ti]
--> C[Al]
--> D[Ni]
--> E[Au]
```

Typical stack:

```text id="0wjlwm"
Ti / Al / Ni / Au
```

---

# GaN Ohmic Contact Mechanism

Titanium reacts with GaN during annealing:

```text id="y7gr8n"
Ti + GaN
-> nitrogen vacancies
-> lower contact resistance
```

Typical annealing temperatures:

| Process      |  Temperature |
| ------------ | -----------: |
| Ohmic anneal | 750 ~ 900 °C |

---

# Schottky Contact Metallization

## Schottky Metal Systems

Typical Schottky metals:

| Metal | Barrier Height |
| ----- | -------------- |
| Ni    | Moderate       |
| Pt    | High           |
| Pd    | High           |
| Au    | Moderate       |

Schottky contacts require:

```text id="cfy4k7"
Controlled barrier height
+ low leakage current
```

---

# Thermal Conductivity of Metallization Metals

## Heat Transfer Importance

| Material | Thermal Conductivity |
| -------- | -------------------: |
| Silver   |           ~430 W/m·K |
| Copper   |           ~400 W/m·K |
| Gold     |           ~318 W/m·K |
| Aluminum |           ~237 W/m·K |
| Nickel   |            ~90 W/m·K |
| Titanium |            ~22 W/m·K |

---

# Thermal Stress

## CTE Mismatch

Thermal expansion mismatch creates stress.

| Material | CTE (10^-6 /K) |
| -------- | -------------: |
| Diamond  |             ~1 |
| Si       |           ~2.6 |
| GaN      |           ~5.6 |
| Cu       |            ~17 |
| Au       |            ~14 |
| Ti       |           ~8.6 |

Large mismatch may cause:

* Delamination
* Cracking
* Voiding
* Reliability degradation

---

# Intermetallic Formation

## Metallurgical Reactions

Intermetallic compounds form during bonding and aging.

Examples:

| System | Intermetallic |
| ------ | ------------- |
| Au-Sn  | AuSn          |
| Cu-Sn  | Cu6Sn5        |
| Ni-Sn  | Ni3Sn4        |

Excessive intermetallic growth causes:

```text id="pqsyk8"
Brittleness
+ electrical degradation
```

---

# Wire Bond Compatibility

## Bonding Metallization

Common wire bond metals:

| Wire Type     | Compatible Finish |
| ------------- | ----------------- |
| Gold wire     | Au, ENEPIG        |
| Copper wire   | PdAu, ENEPIG      |
| Aluminum wire | Al pads           |

---

# Metallization Deposition Methods

## Common Techniques

| Method              | Characteristics        |
| ------------------- | ---------------------- |
| Sputtering          | Excellent uniformity   |
| Evaporation         | High purity            |
| Electroplating      | Thick metal deposition |
| Electroless plating | Uniform coating        |
| CVD                 | Conformal coating      |
| ALD                 | Atomic-scale precision |

---

# Sputtering Process

## Physical Vapor Deposition (PVD)

Widely used for:

* Adhesion layers
* Barrier layers
* Seed layers

Advantages:

* Dense films
* Good adhesion
* Precise thickness control

---

# Electroplating Process

## Thick Copper Formation

Electroplating commonly deposits:

* Copper redistribution layers
* Thick Au layers
* Ni barriers

Typical copper thickness:

| Application     |   Thickness |
| --------------- | ----------: |
| RDL             |   2 ~ 20 um |
| Power module Cu | 50 ~ 500 um |

---

# Metallization Reliability Issues

## Common Failure Modes

| Failure Mode       | Cause                         |
| ------------------ | ----------------------------- |
| Delamination       | Poor adhesion                 |
| Electromigration   | High current density          |
| Corrosion          | Moisture exposure             |
| Kirkendall voiding | Unequal diffusion             |
| Cracking           | Thermal stress                |
| Oxidation          | Poor environmental resistance |

---

# Electromigration

## Current-Induced Failure

High current density causes metal atom migration.

```text id="9lmh1p"
Electron momentum transfer
-> metal atom migration
```

Consequences:

* Voids
* Open circuits
* Resistance increase

---

# Black Pad Failure

## ENIG Reliability Issue

Black pad is caused by excessive nickel corrosion during gold deposition.

Effects:

* Weak solder joints
* Brittle fracture
* Reliability failure

---

# Contact Resistance

## Electrical Contact Equation

```text id="jlwmj9"
Rc = rho / A
```

Where:

| Parameter | Description        |
| --------- | ------------------ |
| Rc        | Contact resistance |
| rho       | Resistivity        |
| A         | Contact area       |

Lower contact resistance improves:

* Efficiency
* RF performance
* Heat generation

---

# Thermal Interface Metallization

## TIM Compatibility

Metallization layers strongly influence TIM performance.

```text id="5ggdgm"
Surface roughness
+ wettability
+ oxidation state
=
TIM effectiveness
```

---

# Metallization in AI Systems

## Advanced Packaging

Modern AI systems require:

* Ultra-low resistance interconnects
* High-current capability
* Advanced thermal spreading
* Fine-pitch metallization

Applications:

| Technology          | Metallization Importance |
| ------------------- | ------------------------ |
| CoWoS               | Critical                 |
| HBM                 | Critical                 |
| Chiplets            | Critical                 |
| Silicon interposers | Critical                 |

---

# Metallization in GaN-on-Diamond

## Thermal and Electrical Integration

GaN-on-diamond systems require metallization that simultaneously supports:

```text id="1vkt65"
Electrical conduction
+ thermal conduction
+ adhesion
+ reliability
```

Typical stack:

```mermaid id="4n0l7k"
flowchart TB

A[GaN]
--> B[Transition Layer]
--> C[Diamond]
--> D[Ti Adhesion Layer]
--> E[Barrier Metal]
--> F[Au Surface Finish]
```

---

# Future Metallization Technologies

## Emerging Directions

### Advanced Barrier Systems

* TaN barriers
* Ruthenium barriers
* Graphene barriers

### Ultra-Low Resistance Contacts

* Semi-metal contacts
* 2D material contacts
* Alloy-engineered contacts

### Advanced Thermal Metallization

* Diamond-metal composites
* Nano-sintered silver
* Copper-diamond systems

---

# Key Engineering Conclusions

## Important Design Principles

### 1. Metallization is a system, not a single layer

```text id="nl8hl2"
Adhesion
Barrier
Conductive
Protective
layers all matter
```

---

### 2. Interface quality is critical

```text id="qarf6w"
Poor adhesion
-> delamination
-> reliability failure
```

---

### 3. Thermal and electrical performance are strongly coupled

```text id="br9b0x"
Higher resistance
-> more Joule heating
-> higher temperature
```

---

### 4. CTE mismatch drives reliability challenges

```text id="mxclq8"
Thermal cycling
-> mechanical stress
-> metallization degradation
```

---

# References

## Scientific References

1. Tummala, "Fundamentals of Microsystems Packaging"

2. Sze and Ng, "Physics of Semiconductor Devices"

3. Schroder, "Semiconductor Material and Device Characterization"

4. ASM Handbook — Surface Engineering and Thin Films

5. Kim et al., "Metallization Systems for Wide Bandgap Semiconductors" ([[ieeexplore.ieee.org](https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=GaN%20metallization%20systems&utm_source=chatgpt.com)](https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=GaN%20metallization%20systems&utm_source=chatgpt.com))

6. Diamond metallization review papers ([[sciencedirect.com](https://www.sciencedirect.com/search?qs=diamond%20metallization&utm_source=chatgpt.com)](https://www.sciencedirect.com/search?qs=diamond%20metallization&utm_source=chatgpt.com))

7. Advanced Packaging Metallization Technologies ([[semiengineering.com](https://semiengineering.com/?s=metallization&utm_source=chatgpt.com)](https://semiengineering.com/?s=metallization&utm_source=chatgpt.com))

