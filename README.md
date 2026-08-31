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

## Figures
<img width="873" height="659" alt="image" src="https://github.com/user-attachments/assets/f30344f3-1abc-4c54-ad65-bca7782b83ad" />
<img width="875" height="658" alt="image" src="https://github.com/user-attachments/assets/50f775f4-fdf6-4397-92ca-c1a6275d7e0f" />
<img width="828" height="616" alt="image" src="https://github.com/user-attachments/assets/8e950686-f087-4ba1-9305-3cf5198b6e2b" />
<img width="945" height="716" alt="image" src="https://github.com/user-attachments/assets/b1052f61-9fc2-475b-a467-2170077b5d36" />
<img width="945" height="560" alt="image" src="https://github.com/user-attachments/assets/140f09f0-5cd1-459f-b7f2-fe6781149bcc" />
<img width="845" height="629" alt="image" src="https://github.com/user-attachments/assets/7e254cf7-285c-43c7-8996-2e5708c63b85" />
<img width="945" height="716" alt="image" src="https://github.com/user-attachments/assets/582ba752-5429-47da-9006-6f5996723c01" />
<img width="945" height="710" alt="image" src="https://github.com/user-attachments/assets/a025f7c1-e36e-4fb7-bced-9e9b1e89277c" />
<img width="945" height="711" alt="image" src="https://github.com/user-attachments/assets/caf933d7-2d35-443d-aeb3-92c0aba4f664" />
<img width="945" height="711" alt="image" src="https://github.com/user-attachments/assets/76bf7068-95f8-413b-8771-fa16b8811058" />
<img width="945" height="710" alt="image" src="https://github.com/user-attachments/assets/e0eac4c8-ac3f-4f42-a5e1-c1ed84e7f0fb" />
<img width="945" height="543" alt="image" src="https://github.com/user-attachments/assets/58ca85e7-b02c-41fe-91a7-24bc2899e140" />
<img width="752" height="452" alt="image" src="https://github.com/user-attachments/assets/cc7127aa-6991-44f2-a549-7a7d64d9de48" />
<img width="752" height="452" alt="image" src="https://github.com/user-attachments/assets/ce6bdabe-d610-4931-82f1-9f6a0b17d75b" />
<img width="752" height="452" alt="image" src="https://github.com/user-attachments/assets/de0b0670-6cdc-46e1-8ffd-c2d3f89d4754" />
<img width="874" height="657" alt="image" src="https://github.com/user-attachments/assets/34262b84-5ee9-4767-a274-7db6dbd56816" />
<img width="945" height="708" alt="image" src="https://github.com/user-attachments/assets/ca982561-5f3e-43e1-a0c7-8f7122adf641" />


## Software

- ANSYS Mechanical APDL
- PLANE55
- PLANE182
