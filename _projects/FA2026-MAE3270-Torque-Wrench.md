---
layout: project
title: Torque Wrench Design — Lightweight 600 in-lbf Tool
description: MAE 3270 · Materials Design
technologies: [Ti-6Al-4V, ANSYS Mechanical, MATLAB, Granta EduPack]
image: /assets/images/torque-wrench-final-cad.png
---

## Project overview

I designed a non-ratcheting, 3/8 in drive torque wrench that indicates torque through handle deflection. The goal was to reach at least 1.0 in of deflection at 600 in-lbf while meeting strength, fracture, and fatigue safety requirements. The final design uses an annealed Ti-6Al-4V handle with a flared, tapered profile.

![CAD model of the final torque wrench]({{ "/assets/images/torque-wrench-final-cad.png" | relative_url }})

## Requirements and final results

| Requirement | Target | Hand calculation | ANSYS FEM |
| --- | ---: | ---: | ---: |
| Load-point deflection at 600 in-lbf | ≥ 1.0 in | 1.130 in | 1.207 in |
| Yield safety factor, (X_o) | ≥ 2.0 | 4.12 | 4.1 |
| Crack-growth safety factor, (X_K), (a=0.04) in | ≥ 2.0 | 6.95 | 6.9 |
| Fatigue safety factor, (X_S), ±600 in-lbf | ≥ 1.5 | 1.71 | 1.71 |

The final handle stress from FEM is 27.8 ksi, which is used for the safety-factor calculations. The highest normal stress in the full model occurs at the edge of the fixed support on the drive; the drive is a standard feature, so the handle stress is used to evaluate the design requirements.

## Design process

### Baseline and material selection

The baseline was a uniform M42 steel handle, 16 in long, analyzed as a cantilever under a 37.5 lbf load. Hand calculations predicted 0.421 in of deflection and 35.56 ksi nominal bending stress. ANSYS predicted 0.467 in deflection and a 96.2 ksi peak at the sharp drive–handle corner. The local FEM peak reflects the corner stress concentration, while the hand calculation describes nominal beam stress.

For the final material screen, I used Granta EduPack Level 3 and required fracture toughness of at least 45 MPa·√m, yield strength of at least 500 MPa, recyclability, and acceptable or better fresh-water corrosion resistance. Twenty-six of 4,392 materials passed. Ti-6Al-4V, annealed, offered the needed toughness and strength with low density and strong corrosion resistance.

![Granta material screening chart]({{ "/assets/images/torque-wrench-material-screening.png" | relative_url }})

### Handle iterations

A first titanium design used a uniform handle. Its hand calculation met the requirements, but FEM showed 82.5 ksi at the handle–head neck, producing a fatigue safety factor below the target. I then widened the handle near the head to reduce bending stress and tapered it toward the load point to distribute stress more evenly. The revised handle reduced the FEM peak along the handle to about 27.8 ksi, increased deflection to 1.207 in, and reduced weight from 1.06 lb to 0.80 lb.

## Final geometry and material

The handle has constant thickness and a width that varies along its length. It flares from a 1.00 in diameter head and tapers toward the load point.

| Dimension | Value |
| --- | ---: |
| Drive center to load point, (L) | 16.00 in |
| Handle thickness, (b) | 0.90 in |
| Handle width at (x=0,1,2,4,8,12,16) in | 1.000, 0.596, 0.366, 0.330, 0.280, 0.230, 0.180 in |
| Drive | 0.375 in square, 0.50 in tall |
| Drive-base fillet | 0.04 in radius |

The width profile is
[
h(x)=2\left[0.19-0.00625x+0.31e^{-x^2}\right],
]
with (x) measured in inches from the drive center.

![Dimensioned drawing of the torque wrench]({{ "/assets/images/torque-wrench-dimensioned-drawing.png" | relative_url }})

The selected Ti-6Al-4V properties were (E=16.0\times10^6) psi, yield strength 114 ksi, fracture toughness 76.4 ksi·√in, and density 0.161 lb/in³. The final wrench weighs 0.80 lb. Estimated material cost is $8.61–$9.88, compared with $6.26 for the 1.04 lb M42 baseline. Titanium is recyclable and corrosion resistant, but its slow machining increases manufacturing cost.

## FEM setup and results

I ran a static structural analysis in ANSYS Mechanical 2026 R1. A 37.5 lbf force on the end face at 16 in produces the 600 in-lbf design torque. The support fixes the upper 0.40 in of the four drive faces, leaving the lower 0.10 in free, as specified in the project setup.

The FEM predicts 1.207 in of load-point deflection, 6.8% above the 1.130 in hand estimate. The handle stress agrees with beam calculations to within 0.5%. The difference in deflection comes mainly from slight flex and rotation of the drive and head under the partial support. The high local stresses at the end of the fixed region are support-edge effects; in service, a socket would transfer load through contact.

![FEM normal stress on the handle]({{ "/assets/images/torque-wrench-handle-stress.png" | relative_url }})

![FEM load-point deflection]({{ "/assets/images/torque-wrench-deflection.png" | relative_url }})

## Reflection

The project combined material screening, beam theory, fatigue and fracture analysis, CAD, and FEM. Comparing the hand model with FEM showed where the simplified cantilever model was useful and where local geometry and support conditions mattered. A production design would need prototype fatigue tests, calibration and accuracy checks, a more realistic socket-contact model, and a manufacturable grip that extends beyond the modeled load point.
