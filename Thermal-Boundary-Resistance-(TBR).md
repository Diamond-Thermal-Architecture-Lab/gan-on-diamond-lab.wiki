# Thermal Boundary Resistance (TBR)

Thermal boundary resistance fundamentals for GaN-on-diamond systems and advanced semiconductor thermal architectures.

---

# Overview

Thermal Boundary Resistance (TBR) is the thermal resistance that occurs at the interface between two materials.

TBR is also commonly called:

- Interface Thermal Resistance
- Kapitza Resistance

TBR becomes critically important in:

- GaN-on-diamond
- Heterogeneous integration
- Advanced semiconductor packaging
- AI thermal systems
- RF power electronics
- High heat flux cooling

In many modern thermal systems, interface resistance dominates the total thermal resistance.

---

# Physical Meaning

Even when two materials are in physical contact, heat does not transfer perfectly across the interface.

This occurs because:

- Phonon spectra differ
- Acoustic impedance differs
- Surface roughness exists
- Voids may form
- Bonding quality may be imperfect

These effects create additional resistance to heat flow.

---

# Basic Definition

```text
TBR = ΔT / q
```

---

# Parameter Definition

| Symbol | Meaning | Unit |
|---|---|---|
| TBR | Thermal boundary resistance | m²·K/W |
| ΔT | Temperature drop across interface | K |
| q | Heat flux | W/m² |

---

# Thermal Boundary Conductance

The inverse of TBR is thermal boundary conductance.

```text
G = 1 / TBR
```

---

# Parameter Definition

| Symbol | Meaning | Unit |
|---|---|---|
| G | Thermal boundary conductance | W/(m²·K) |
| TBR | Thermal boundary resistance | m²·K/W |

---

# Why TBR Matters

As semiconductor systems become more compact and power density increases:

```text
Heat flux ↑
→ Interface temperature drop ↑
→ Junction temperature ↑
```

This is especially critical in:

- GaN RF devices
- AI accelerators
- Optical engines
- EV power modules

---

# Typical Semiconductor Thermal Stack

```text
GaN Device
→ Bonding Layer
→ Diamond Layer
→ Baseplate
→ Cold Plate
```

Each interface contributes TBR.

---

# Interface Thermal Resistance Network

```mermaid
flowchart LR
A[GaN Device] --> B[TBR: GaN/Bonding]
B --> C[Bonding Layer]
C --> D[TBR: Bonding/Diamond]
D --> E[Diamond Layer]
E --> F[TBR: Diamond/Baseplate]
F --> G[Cold Plate]
```

---

# Why GaN-on-Diamond is Challenging

GaN and diamond have very different phonon properties.

This creates phonon transport mismatch.

---

# Simplified Phonon Mismatch Concept

```mermaid
flowchart TD
A[Phonons in GaN] --> B[Interface]
B --> C[Partial Transmission]
B --> D[Partial Reflection]
D --> E[Thermal Resistance]
```

---

# Dominant Heat Carriers

| Material Type | Dominant Heat Carrier |
|---|---|
| Metals | Electrons |
| Semiconductors | Phonons |
| Diamond | Phonons |
| Ceramics | Phonons |

---

# Phonon Transport

In GaN-on-diamond systems, heat transport is primarily phonon-driven.

Phonons crossing the interface may experience:

- Reflection
- Scattering
- Mode conversion
- Energy loss

---

# Typical TBR Values

## Approximate Literature Ranges

| Interface | Typical TBR Range (m²·K/W) |
|---|---|
| GaN / Diamond | 1e-8 to 1e-7 |
| Metal / Diamond | 1e-8 to 1e-6 |
| Si / SiO2 | 1e-8 to 1e-7 |
| TIM Interfaces | 1e-6 to 1e-4 |

Actual values strongly depend on process quality.

---

# Factors Affecting TBR

## Surface Roughness

Rough interfaces reduce effective contact area.

---

## Voids and Defects

Microscopic voids dramatically increase thermal resistance.

---

## Bonding Quality

Poor bonding creates localized thermal barriers.

---

## Phonon Mismatch

Large differences in phonon spectra increase reflection probability.

---

## Interfacial Layers

Adhesion layers may improve or worsen TBR depending on thickness and material selection.

---

# Surface Roughness Effects

```mermaid
flowchart TD
A[Smooth Interface] --> B[Better Contact]
B --> C[Lower TBR]

D[Rough Interface] --> E[Voids and Gaps]
E --> F[Higher TBR]
```

---

# Bonding Technologies

Common bonding approaches include:

| Method | Characteristics |
|---|---|
| AuSn Bonding | Mature packaging process |
| Surface Activated Bonding | Low-temperature bonding |
| Direct Bonding | Potentially ultra-low TBR |
| Adhesive Bonding | Easier process but higher resistance |
| Metal Thermocompression | Strong mechanical bonding |

---

# Interlayer Structures

Typical interlayers:

- SiNx
- AlN
- SiC
- Ti
- Au
- TiW

Interlayers influence:

- Adhesion
- Stress
- Thermal transport

---

# Acoustic Mismatch Model (AMM)

AMM assumes:

- Smooth interface
- Specular phonon reflection

Phonon transmission depends on acoustic impedance mismatch.

---

# Diffuse Mismatch Model (DMM)

DMM assumes:

- Diffuse phonon scattering
- Randomized phonon directions

DMM is often more realistic for practical semiconductor interfaces.

---

# Comparison of AMM and DMM

| Model | Assumption | Best For |
|---|---|---|
| AMM | Smooth interface | Low temperature |
| DMM | Diffuse scattering | Real interfaces |

---

# TBR Measurement Techniques

## TDTR

Time-Domain Thermoreflectance

Widely used for nanoscale interface thermal measurements.

---

## FDTR

Frequency-Domain Thermoreflectance

Useful for multilayer thermal analysis.

---

## Raman Thermography

Uses Raman peak shift for temperature estimation.

---

## Infrared Thermography

Provides larger-area temperature mapping.

---

# TDTR Simplified Workflow

```mermaid
flowchart TD
A[Ultrafast Laser Pulse] --> B[Surface Heating]
B --> C[Transient Thermal Response]
C --> D[Reflectivity Change]
D --> E[TBR Extraction]
```

---

# TBR in GaN-on-Diamond

TBR often dominates overall thermal performance.

Even with extremely high diamond conductivity:

```text
Diamond conductivity ↑
BUT
TBR remains high
→ Limited thermal improvement
```

---

# Importance in RF Systems

High TBR increases:

- Junction temperature
- RF gain compression
- Reliability degradation

Lower TBR improves:

- Power density
- RF efficiency
- Device lifetime

---

# Importance in AI Systems

AI accelerators generate extremely localized hotspots.

TBR becomes increasingly important as:

- Package density increases
- Chiplet integration increases
- Heat flux increases

---

# Importance in Optical Systems

TBR affects:

- Laser temperature stability
- Wavelength drift
- Optical efficiency

---

# Engineering Strategies to Reduce TBR

## Improve Surface Polishing

Reduce nanoscale roughness.

---

## Reduce Void Formation

Improve bonding uniformity.

---

## Optimize Interlayer Thickness

Avoid excessive phonon scattering.

---

## Improve Bonding Quality

Increase effective contact area.

---

## Reduce Interface Contamination

Particles and oxides increase resistance.

---

# Future Research Directions

- Wafer-scale low-TBR bonding
- Direct diamond deposition
- Nano-engineered interfaces
- AI-assisted interface optimization
- Advanced phonon engineering

---

# Key Challenges

| Challenge | Impact |
|---|---|
| Phonon mismatch | Increased reflection |
| Surface roughness | Reduced contact |
| Thermal stress | Delamination risk |
| Voids | Localized hotspots |
| Process scalability | Manufacturing limitation |

