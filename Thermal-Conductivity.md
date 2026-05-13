# Thermal Conductivity

Thermal conductivity fundamentals for semiconductor thermal management and GaN-on-diamond systems.

---

# Overview

Thermal conductivity describes the ability of a material to conduct heat.

It is one of the most important parameters in:

- Semiconductor cooling
- RF power electronics
- AI accelerator thermal design
- EV power electronics
- Optical module packaging
- GaN-on-diamond systems

Higher thermal conductivity generally improves:

- Heat extraction
- Heat spreading
- Junction temperature control
- Thermal uniformity
- Reliability

---

# Basic Definition

Thermal conductivity is represented by:

```text
k
```

Unit:

```text
W / (m·K)
```

---

# Fourier’s Law

Heat conduction is governed by Fourier’s Law:

```text
q = -k × A × (dT/dx)
```

---

# Parameter Definition

| Symbol | Meaning | Unit |
|---|---|---|
| q | Heat flow rate | W |
| k | Thermal conductivity | W/(m·K) |
| A | Cross-sectional area | m² |
| dT/dx | Temperature gradient | K/m |

---

# Physical Meaning

Higher thermal conductivity means:

- Faster heat transport
- Lower temperature gradient
- Better hotspot suppression
- Lower thermal resistance

---

# Semiconductor Thermal Path

Typical semiconductor thermal conduction path:

```text
GaN Device
→ TIM
→ Diamond Layer
→ CuW Baseplate
→ Cold Plate
→ Coolant
```

---

# Material Comparison

## Typical Thermal Conductivity Values

| Material | Thermal Conductivity (W/m·K) |
|---|---|
| Single Crystal Diamond | 1800 - 2200 |
| Polycrystalline Diamond | 1000 - 1800 |
| Silver | ~430 |
| Copper | ~400 |
| Copper-Molybdenum | 180 - 220 |
| SiC | 350 - 490 |
| AlN | 170 - 220 |
| GaN | 130 - 230 |
| Silicon | ~150 |
| Alumina (Al2O3) | 20 - 35 |
| FR4 PCB | 0.2 - 0.4 |
| Thermal Grease | 1 - 10 |

---

# Why Diamond is Exceptional

Diamond possesses:

- Strong covalent bonding
- Extremely high phonon velocity
- Low phonon scattering
- High crystal stiffness

These properties enable exceptional phonon-mediated heat transport.

---

# Phonon Heat Transport

In non-metallic materials, heat is mainly transported by phonons.

Phonon transport is affected by:

- Crystal defects
- Grain boundaries
- Impurities
- Interface roughness
- Temperature

---

# Temperature Dependence

Thermal conductivity typically decreases at higher temperatures due to increased phonon scattering.

---

# Diamond Thermal Conductivity vs Temperature

## General Trend

```text
Temperature ↑
→ Phonon scattering ↑
→ Thermal conductivity ↓
```

---

# Factors Affecting Thermal Conductivity

## Crystal Quality

Defects reduce thermal conductivity.

Examples:

- Vacancies
- Dislocations
- Impurity atoms

---

## Grain Boundaries

Polycrystalline materials exhibit lower conductivity due to phonon scattering at grain boundaries.

---

## Interface Quality

Poor interfaces may dominate total thermal resistance.

This is critical in:

- GaN-on-diamond
- Advanced packaging
- Heterogeneous integration

---

## Surface Roughness

Rough interfaces reduce effective heat transfer.

---

# Diamond vs Copper

## Key Comparison

| Property | Diamond | Copper |
|---|---|---|
| Thermal Conductivity | Much Higher | Lower |
| Electrical Conductivity | Insulator | Conductor |
| Density | Lower | Higher |
| Thermal Diffusivity | Higher | Moderate |
| CTE | Much Lower | Higher |

---

# Importance in GaN Systems

GaN devices generate extremely high local heat flux.

Typical hotspots may exceed:

```text
1000 W/cm²
```

High thermal conductivity materials are essential for:

- Heat spreading
- Junction cooling
- Reliability improvement

---

# Thermal Spreading

Diamond improves lateral heat spreading.

---

# Simplified Heat Spreading Concept

```mermaid
flowchart TD
A[Localized Hotspot] --> B[Diamond Heat Spreading]
B --> C[Reduced Peak Temperature]
B --> D[Improved Thermal Uniformity]
```

---

# Advanced Applications

## RF Power Amplifiers

Diamond reduces junction temperature and improves RF output power capability.

---

## AI Accelerators

Diamond improves hotspot control for:

- GPUs
- AI ASICs
- High-current VRMs

---

## Optical Modules

Diamond stabilizes laser temperature and improves wavelength stability.

---

## EV Power Electronics

Diamond may improve:

- OBC cooling
- Inverter thermal performance
- Power density

---

# Engineering Challenges

## Cost

Semiconductor-grade diamond remains expensive.

---

## Metallization

Reliable metallization remains challenging.

Common systems:

- Ti/Pt/Au
- Cr/Au
- TiW/Au

---

## Bonding

Low thermal resistance bonding remains a major research topic.

---

# Future Directions

- Wafer-scale diamond
- AI thermal architecture
- Diamond-Cu composites
- Integrated thermal packaging
- Low-cost polycrystalline diamond

---

# Related Pages

- Thermal Resistance
- Thermal Boundary Resistance
- Heat Transfer
- Diamond Fundamentals
- GaN Basics
- Diamond Submount Architecture