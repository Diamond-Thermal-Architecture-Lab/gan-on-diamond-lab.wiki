# Thermal Resistance

Thermal resistance fundamentals for semiconductor thermal systems and GaN-on-diamond architectures.

---

# Overview

Thermal resistance describes how difficult it is for heat to flow through a material or structure.

Lower thermal resistance generally leads to:

- Lower junction temperature
- Better thermal efficiency
- Improved reliability
- Higher power density
- Better RF performance

Thermal resistance is one of the most critical concepts in:

- Semiconductor packaging
- AI thermal design
- RF power electronics
- EV power systems
- GaN-on-diamond integration

---

# Basic Definition

Thermal resistance is defined as:

```text
Rth = ΔT / Q
```

---

# Parameter Definition

| Symbol | Meaning | Unit |
|---|---|---|
| Rth | Thermal resistance | K/W |
| ΔT | Temperature difference | K or °C |
| Q | Heat flow rate | W |

---

# Physical Meaning

Higher thermal resistance means:

- Heat flow becomes more difficult
- Temperature rises more rapidly
- Hotspots become more severe

Lower thermal resistance means:

- Better heat extraction
- Lower junction temperature
- Better thermal spreading

---

# Conduction Thermal Resistance

For solid materials:

```text
Rth = L / (k × A)
```

---

# Parameter Definition

| Symbol | Meaning | Unit |
|---|---|---|
| Rth | Thermal resistance | K/W |
| L | Thickness | m |
| k | Thermal conductivity | W/(m·K) |
| A | Cross-sectional area | m² |

---

# Engineering Interpretation

Thermal resistance decreases when:

```text
Thermal conductivity ↑
Area ↑
Thickness ↓
```

---

# Semiconductor Thermal Stack

Typical thermal path:

```text
GaN Chip
→ TIM
→ Diamond Layer
→ Metal Baseplate
→ Cold Plate
→ Ambient
```

Each layer contributes thermal resistance.

---

# Thermal Resistance Network

Simplified thermal resistance model:

```mermaid
flowchart LR
A[Junction] --> B[R_chip]
B --> C[R_TIM]
C --> D[R_diamond]
D --> E[R_baseplate]
E --> F[R_coldplate]
F --> G[Ambient]
```

---

# Total Thermal Resistance

Series thermal resistance:

```text
Rtotal = R1 + R2 + R3 + ...
```

---

# Junction-to-Ambient Thermal Resistance

Common system-level metric:

```text
Rja = (Tj - Ta) / Q
```

---

# Parameter Definition

| Symbol | Meaning | Unit |
|---|---|---|
| Rja | Junction-to-ambient thermal resistance | K/W |
| Tj | Junction temperature | °C |
| Ta | Ambient temperature | °C |
| Q | Heat dissipation | W |

---

# Junction Temperature

Junction temperature estimation:

```text
Tj = Ta + (Q × Rja)
```

---

# Why Junction Temperature Matters

High junction temperature causes:

- Reduced lifetime
- Thermal runaway
- Electromigration
- RF degradation
- Package fatigue
- Delamination

---

# Thermal Bottlenecks

## TIM Layers

TIMs often dominate package thermal resistance.

---

## Bonding Interfaces

Poor bonding creates large interface resistance.

---

## Low Thermal Conductivity Materials

Materials such as FR4 limit heat extraction.

---

## Interface Thermal Resistance

At heterogeneous interfaces:

```text
GaN ↔ Diamond
Metal ↔ Diamond
TIM ↔ Substrate
```

additional resistance occurs.

This is called:

```text
Thermal Boundary Resistance (TBR)
```

---

# Diamond Thermal Advantage

Diamond reduces thermal resistance through:

- Ultra-high thermal conductivity
- Rapid heat spreading
- Reduced hotspot formation

---

# Simplified Diamond Cooling Concept

```mermaid
flowchart TD
A[High Heat Flux GaN Device] --> B[Diamond Heat Spreader]
B --> C[Lower Thermal Resistance]
C --> D[Reduced Junction Temperature]
D --> E[Improved Reliability]
```

---

# Typical Thermal Resistance Sources

| Component | Typical Thermal Concern |
|---|---|
| TIM | Low conductivity |
| Bonding Layer | Interface voids |
| Substrate | Limited heat spreading |
| Baseplate | Spreading resistance |
| Cold Plate | Convective limitation |

---

# RF Applications

Lower thermal resistance improves:

- RF output power
- Efficiency
- Frequency stability
- Reliability

---

# AI Thermal Applications

AI accelerators require extremely low thermal resistance due to:

- High current density
- Localized hotspots
- High package density

---

# Optical Applications

Lower thermal resistance stabilizes:

- Laser wavelength
- Optical efficiency
- Signal integrity

---

# EV Applications

Diamond may improve:

- OBC thermal management
- Inverter cooling
- High-power switching reliability

---

# Future Directions

- Ultra-low TBR interfaces
- Wafer-scale diamond
- AI-assisted thermal optimization
- Advanced thermal packaging
- Integrated cooling structures

---

# Related Pages

- Thermal Conductivity
- Thermal Boundary Resistance
- Heat Transfer
- Diamond Fundamentals
- Thermal Simulation Workflow
- GaN Basics