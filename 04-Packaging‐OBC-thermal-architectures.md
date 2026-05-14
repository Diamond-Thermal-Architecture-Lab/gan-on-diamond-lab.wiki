## Overview

On-Board Charger (OBC) thermal architectures are thermal management systems designed to dissipate heat generated during AC-to-DC power conversion inside electric vehicles.

Modern EV onboard chargers operate at increasingly high:

- Power density
- Switching frequency
- Conversion efficiency
- Charging voltage
- Integration level

As a result:

```text
Thermal management has become one of the primary OBC design constraints
```

---

# What Is an OBC

## Basic Function

An onboard charger converts grid AC power into regulated DC power for charging the vehicle battery.

---

# Typical OBC Power Flow

```mermaid
flowchart LR

A[AC Grid]
--> B[EMI Filter]
--> C[PFC Stage]
--> D[DC Link]
--> E[Isolated DC/DC]
--> F[Battery]
```

Modern OBC systems typically include:

- PFC stage
- Isolated DC/DC converter
- Control electronics
- Protection systems
- Thermal management system

:contentReference[oaicite:0]{index=0}

---

# Why Thermal Management Is Critical

## OBC Power Losses

Even high-efficiency OBC systems generate significant heat.

Example:

| OBC Power | Efficiency | Heat Generation |
|---|---:|---:|
| 6.6 kW | 96% | ~264 W |
| 11 kW | 97% | ~330 W |
| 22 kW | 97% | ~660 W |

---

# Heat Sources in OBC Systems

## Major Loss Contributors

| Component | Typical Heat Source |
|---|---|
| SiC MOSFET | Switching and conduction loss |
| GaN HEMT | Switching loss |
| Magnetic components | Core and copper loss |
| Rectifiers | Conduction loss |
| Capacitors | ESR heating |
| Gate drivers | Switching activity |

Semiconductors and magnetic components are typically the dominant thermal sources in compact OBC systems. :contentReference[oaicite:1]{index=1}

---

# OBC Thermal Architecture

## Basic Thermal Path

```mermaid
flowchart TB

A[Power Semiconductor]
--> B[TIM]
--> C[Baseplate]
--> D[Cold Plate or Heat Sink]
--> E[Coolant or Air]
```

---

# Thermal Resistance Model

## Fundamental Cooling Equation

ASCII Engineering Formula:

```text
Rth = deltaT / P
```

Where:

| Parameter | Description |
|---|---|
| Rth | Thermal resistance |
| deltaT | Temperature rise |
| P | Dissipated power |

Lower thermal resistance improves cooling capability.

---

# Junction Temperature

## Critical Reliability Parameter

ASCII Engineering Formula:

```text
Tj = Ta + (Rth * P)
```

Where:

| Parameter | Description |
|---|---|
| Tj | Junction temperature |
| Ta | Ambient temperature |
| Rth | Thermal resistance |
| P | Power dissipation |

---

# Typical OBC Thermal Targets

| Parameter | Typical Value |
|---|---:|
| Junction temperature | <150 C |
| Coolant temperature | 65 ~ 85 C |
| Power density | >3 kW/L |
| Efficiency | >96% |

Very-high-density OBC research platforms have exceeded approximately 3.1 kW/dm3. :contentReference[oaicite:2]{index=2}

---

# OBC Cooling Architectures

## Main Cooling Categories

| Cooling Method | Typical Application |
|---|---|
| Natural convection | Low-power OBC |
| Forced-air cooling | Mid-power systems |
| Liquid cooling | High-power EV OBC |
| Refrigerant cooling | Advanced architectures |
| Hybrid cooling | Future systems |

---

# Air Cooling

## Traditional Cooling Method

Air cooling uses:

- Heat sinks
- Fans
- Forced airflow

Advantages:

- Low cost
- Simple structure
- Easy maintenance

Limitations:

```text
Air cooling struggles at high power density
```

---

# Air Cooling Structure

```mermaid
flowchart LR

A[Power Module]
--> B[Heat Sink]
--> C[Forced Airflow]
--> D[Heat Rejection]
```

---

# Convective Cooling Equation

ASCII Engineering Formula:

```text
Q = h * A * deltaT
```

Where:

| Parameter | Description |
|---|---|
| Q | Heat transfer |
| h | Heat transfer coefficient |
| A | Surface area |
| deltaT | Temperature difference |

---

# Liquid Cooling

## Mainstream High-Power Solution

Modern high-power OBC systems increasingly use liquid cooling.

Advantages:

- High cooling capacity
- Compact structure
- Improved temperature uniformity
- Higher power density

---

# Liquid Cooling Architecture

```mermaid
flowchart TB

A[Power Module]
--> B[Cold Plate]
--> C[Coolant Channel]
--> D[Pump]
--> E[Radiator]
```

ST reference OBC platforms support both forced-air and liquid-cooling configurations. :contentReference[oaicite:3]{index=3}

---

# Cold Plates

## Direct Heat Extraction

Cold plates are widely used in automotive OBC systems.

Typical materials:

| Material | Function |
|---|---|
| Aluminum | Lightweight cooling |
| Copper | High thermal conductivity |
| Copper-diamond composite | Advanced hotspot spreading |

---

# Microchannel Cooling

## High Heat Flux Cooling

Microchannels increase:

- Heat transfer area
- Cooling efficiency
- Local heat extraction

---

# Microchannel Structure

```mermaid
flowchart LR

A[Coolant Inlet]
--> B[Microchannels]
--> C[Heat Absorption]
--> D[Coolant Outlet]
```

---

# Refrigerant Cooling

## Direct Integration with HVAC

Some advanced OBC systems integrate cooling with:

```text
Vehicle refrigerant loop
```

Advantages:

- Higher cooling capability
- Reduced system redundancy
- Compact packaging

Challenges:

- System complexity
- Leakage reliability
- Control integration

---

# Hybrid Cooling Systems

## Multi-Mode Thermal Architecture

Hybrid systems combine:

- Liquid cooling
- Air cooling
- Heat pipes
- Phase-change materials

---

# Hybrid Thermal Architecture

```mermaid
flowchart TB

A[Power Semiconductor]
--> B[Heat Spreader]
--> C[Liquid Cooling]

B --> D[Heat Pipe]
--> E[Secondary Heat Sink]
```

---

# Wide Bandgap Devices

## SiC and GaN Thermal Impact

Wide bandgap semiconductors enable:

- Higher switching frequency
- Smaller magnetic components
- Higher efficiency
- Higher power density

:contentReference[oaicite:4]{index=4}

---

# SiC-Based OBC Systems

## Silicon Carbide Advantages

| Advantage | Description |
|---|---|
| High temperature operation | Improved thermal margin |
| High efficiency | Lower losses |
| High voltage capability | 800V compatibility |
| Fast switching | Smaller passive components |

---

# GaN-Based OBC Systems

## Gallium Nitride Advantages

| Advantage | Description |
|---|---|
| Extremely fast switching | Reduced switching loss |
| Compact design | Higher power density |
| Reduced magnetic size | Improved packaging |
| High-frequency operation | Smaller systems |

GaN-based 800V OBC designs have demonstrated higher power density compared to SiC implementations in some architectures. :contentReference[oaicite:5]{index=5}

---

# Top-Side Cooling

## Advanced Power Package Cooling

Traditional cooling extracts heat through the package bottom.

Top-side cooling instead extracts heat directly from the package top surface.

---

# Top-Side Cooling Structure

```mermaid
flowchart TB

A[Top Cold Plate]
--> B[Top-Side Cooled Package]
--> C[PCB]
```

Top-side cooled SiC packages are increasingly used for automotive OBC applications. :contentReference[oaicite:6]{index=6}

---

# Benefits of Top-Side Cooling

| Advantage | Description |
|---|---|
| Lower thermal resistance | Improved cooling |
| Higher power density | Compact system |
| Better thermal spreading | Lower hotspot temperature |
| Reduced PCB thermal stress | Improved reliability |

---

# Thermal Interface Materials (TIMs)

## Critical Interface Layer

TIMs reduce interface thermal resistance between:

- Power modules
- Baseplates
- Cold plates
- Heat spreaders

---

# TIM Equation

ASCII Engineering Formula:

```text
Rtim = t / (k * A)
```

Where:

| Parameter | Description |
|---|---|
| Rtim | TIM thermal resistance |
| t | TIM thickness |
| k | Thermal conductivity |
| A | Contact area |

---

# Common TIM Materials

| TIM Type | Characteristics |
|---|---|
| Thermal grease | Conformal interface |
| Phase-change material | Reduced void formation |
| Solder TIM | High conductivity |
| Sintered silver | High reliability |
| Liquid metal | Ultra-high conductivity |

---

# Thermal Boundary Resistance

## Interface Thermal Limitation

At high power density:

```text
Interface resistance
can dominate total thermal performance
```

---

# TBR Equation

ASCII Engineering Formula:

```text
TBR = deltaT / q
```

Where:

| Parameter | Description |
|---|---|
| TBR | Thermal boundary resistance |
| deltaT | Temperature drop |
| q | Heat flux |

---

# Magnetic Component Cooling

## Critical Thermal Challenge

Inductors and transformers generate substantial heat because of:

- Core loss
- Copper loss
- Eddy currents

---

# Magnetic Cooling Structure

```mermaid
flowchart LR

A[Magnetic Core]
--> B[Heat Spreader]
--> C[Cooling Structure]
```

---

# Integrated Cooling Baseplates

## Structural Thermal Integration

Modern OBCs increasingly integrate:

- Mechanical support
- Cooling channels
- EMI shielding
- Structural rigidity

into a single baseplate assembly.

---

# Integrated Baseplate Structure

```mermaid
flowchart TB

A[Power Stage]
--> B[Integrated Baseplate]
--> C[Coolant Channels]
```

---

# Thermal Simulation

## Electro-Thermal Co-Design

Modern OBC development relies heavily on:

- CFD simulation
- Electro-thermal modeling
- Multiphysics optimization

Electro-thermal co-design is increasingly important in bidirectional OBC development. :contentReference[oaicite:7]{index=7}

---

# Thermal Simulation Targets

| Simulation Goal | Purpose |
|---|---|
| Junction temperature | Reliability |
| Flow distribution | Cooling uniformity |
| Pressure drop | Pump optimization |
| Hotspot analysis | Failure prevention |

---

# OBC Power Density

## Compact Packaging Challenge

Higher power density improves:

- Vehicle space utilization
- Weight reduction
- System integration

However:

```text
Higher power density increases thermal stress
```

---

# Power Density Equation

ASCII Engineering Formula:

```text
PowerDensity = Power / Volume
```

---

# Thermal Stress

## Mechanical Reliability Challenge

Temperature gradients create:

- Warpage
- Delamination
- Solder fatigue
- Crack formation

---

# Thermal Stress Equation

ASCII Engineering Formula:

```text
sigma = E * alpha * deltaT
```

Where:

| Parameter | Description |
|---|---|
| sigma | Thermal stress |
| E | Young's modulus |
| alpha | Thermal expansion coefficient |
| deltaT | Temperature change |

---

# Reliability Challenges

## Major Failure Mechanisms

| Failure Mode | Description |
|---|---|
| Solder fatigue | Thermal cycling |
| TIM degradation | Increased resistance |
| Delamination | Interface separation |
| Pump failure | Cooling interruption |
| Coolant leakage | System reliability issue |

---

# Thermal Cycling

## Automotive Reliability Requirement

Automotive OBC systems experience:

- Rapid temperature changes
- Vibration
- Humidity exposure
- Long operational lifetime

---

# Thermal Cycling Failure Chain

```mermaid
flowchart LR

A[Temperature Cycling]
--> B[Stress Accumulation]
--> C[Crack Formation]
--> D[Failure]
```

---

# Vehicle Integration

## Shared Thermal Loops

Modern EVs increasingly integrate OBC cooling with:

- Inverter cooling
- Battery cooling
- HVAC systems

---

# Shared Cooling Architecture

```mermaid
flowchart TB

A[Battery]
--> D[Shared Coolant Loop]

B[OBC]
--> D

C[Traction Inverter]
--> D
```

---

# Bidirectional OBC

## V2G and V2H Systems

Bidirectional OBC systems support:

- Vehicle-to-grid (V2G)
- Vehicle-to-home (V2H)
- Vehicle-to-load (V2L)

These systems require:

- Higher switching activity
- More complex thermal control

:contentReference[oaicite:8]{index=8}

---

# Future OBC Thermal Technologies

## Emerging Directions

### Embedded Cooling

- Integrated microchannels
- Direct substrate cooling
- Double-sided cooling

### Advanced Materials

- Diamond heat spreaders
- Graphite thermal layers
- Copper-diamond composites

### AI-Assisted Thermal Optimization

- Predictive thermal control
- Dynamic cooling management
- Intelligent power balancing

### Ultra-Compact OBC

- High-frequency GaN systems
- Integrated magnetics
- Advanced thermal packaging

---

# Future OBC Trends

| Trend | Thermal Impact |
|---|---|
| 800V systems | Higher power density |
| Bidirectional charging | Increased thermal complexity |
| GaN adoption | Smaller thermal margins |
| Integrated power electronics | Shared thermal environments |

---

# Key Engineering Conclusions

## Important Design Principles

### 1. OBC thermal management is tightly linked to power density

```text
Higher power density requires more advanced cooling architectures
```

---

### 2. Wide bandgap devices are reshaping OBC cooling

```text
SiC and GaN enable compact systems but increase thermal complexity
```

:contentReference[oaicite:9]{index=9}

---

### 3. Interface thermal resistance is critically important

```text
TIMs and package interfaces strongly affect total cooling performance
```

---

### 4. Liquid cooling is increasingly becoming the dominant architecture

```text
High-power EV OBC systems increasingly require liquid cooling
```

:contentReference[oaicite:10]{index=10}

---

# References

1. How to Design an Electric Vehicle Onboard Charger (OBC)  
https://www.ampheo.com/blog/how-to-design-an-electric-vehicle-onboard-charger-obc

2. On-board charging (OBC) - Infineon Technologies  
https://www.infineon.com/application/automotive-onboard-charging-obc

3. Uni-directional Onboard Charger (OBC) - ROHM  
https://www.rohm.com/solution/automotive/xev/obc-uni-directional

4. Bi-directional Onboard Charger (OBC) - ROHM  
https://www.rohm.com/solution/automotive/xev/obc-bi-directional

5. Tiny Power Box - Thermal Investigations for Very High Power Density Onboard Chargers  
https://silicon-austria-labs.elsevierpure.com/de/publications/tiny-power-box-thermal-investigations-for-very-high-power-density

6. Electro-Thermal Model-Based Design of Bidirectional On-Board Chargers in Hybrid and Full Electric Vehicles  
https://www.mdpi.com/2079-9292/11/1/112

7. Understand practical GaN and SiC differences for EV onboard chargers  
https://www.avnet.com/wps/portal/us/resources/article/understand-practical-gan-and-sic-differences-for-ev-onboard-chargers/

8. Device Packaging is the Key to Effective Thermal Management  
https://www.powersystemsdesign.com/articles/device-packaging-is-the-key-to-effective-thermal-management/35/18723

9. Top side cooled 1200V CoolSiC MOSFETs in Q-DPAK package for automotive applications  
https://documentation.infineon.com/atv-high-power/docs/mhd1762749828600

10. Thermal Management of On-Board Chargers: A Review of Literature  
https://www.researchgate.net/publication/400048978_Thermal_Management_of_On-Board_Chargers_A_Review_of_Literature