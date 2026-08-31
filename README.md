# Sequential Thermo-Mechanical Analysis of a Thick-Walled Steam Pipe

This project presents a sequential thermo-mechanical finite element
analysis of a thick-walled high-pressure steam pipe using ANSYS
Mechanical APDL.

A steady-state thermal analysis was first performed to determine the
temperature distribution through the pipe wall. The resulting
temperature field was then transferred to a structural model and
combined with internal pressure loading.

## Key Features

- 2D axisymmetric finite element modeling
- Steady-state thermal analysis
- Sequential thermo-mechanical coupling
- Mesh convergence study
- Analytical temperature validation
- Pressure-only and thermal-only decomposition
- Superposition verification
- Stress and displacement evaluation
- von Mises yielding assessment

## Material

AISI 316L Stainless Steel

| Property | Value |
|---|---:|
| Young's modulus | 193 GPa |
| Poisson's ratio | 0.30 |
| Thermal expansion coefficient | 16×10⁻⁶ 1/K |
| Thermal conductivity | 15 W/mK |
| Yield strength | 170 MPa |

## Loading

- Internal steam temperature: 480 °C
- Internal convection coefficient: 2000 W/m²K
- Ambient temperature: 30 °C
- External convection coefficient: 20 W/m²K
- Baseline internal pressure: 53 MPa
- Additional pressure case: 106 MPa

## Mesh Study

| Mesh | Elements | Nodes |
|---|---:|---:|
| Coarse | 640 | 729 |
| Medium | 2560 | 2737 |
| Fine | 10240 | 10593 |

## Design Assessment

| Case | Max. von Mises Stress | Safety Factor | Assessment |
|---|---:|---:|---|
| 53 MPa | 123 MPa | 1.38 | Below yield |
| 106 MPa | 247 MPa | 0.69 | Yielding expected |

## Software

- ANSYS Mechanical APDL
- PLANE55
- PLANE182
