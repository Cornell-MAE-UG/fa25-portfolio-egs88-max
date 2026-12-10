---
layout: project
title: Torque Wrench Design — Lightweight 600 in-lbf Tool
description: MAE 3270 · Materials Design · Fall 2026
technologies: [Ti-6Al-4V, ANSYS Mechanical, MATLAB, Granta EduPack]
image: /assets/images/torque-wrench-final-cad.png
---

## Project overview

For the MAE 3270 design project, I worked with **Flavia Capet** to design a non-ratcheting, 3/8 in drive torque wrench that indicates torque through handle deflection. The wrench is rated for 600 in-lbf. The design must deflect at least 1.0 in at rated torque and meet requirements for yield or brittle failure, crack growth, and fatigue under fully reversed ±600 in-lbf for 10⁵ cycles. We also considered cost, weight, recyclability, corrosion resistance, and machinability.

Our final design uses an annealed Ti-6Al-4V handle with a flared, tapered profile. It deflects 1.207 in in FEM and meets each required safety factor.

<img class="project-figure" src="{{ "/assets/images/torque-wrench-final-cad.png" | relative_url }}" alt="CAD model of the final torque wrench" style="display:block;max-width:85%;max-height:360px;width:auto;height:auto;object-fit:contain;margin:1.25rem auto 1.75rem;" />
{:.project-figure}

## 5.1 Baseline design — M42 steel

### 5.1.1 Results

The baseline has a uniform M42 steel handle, 16 in long, with width 0.45 in and thickness 0.50 in. We modeled it as a cantilever fixed at the drive and loaded laterally with P = T/L = 600/16 = 37.5 lbf.

For a rectangular handle, the hand model uses I = bh³/12, σₘₐₓ = Mc/I = 6T/(bh²), and δ = PL³/(3EI).

| Quantity | Hand calculation | ANSYS FEM |
| --- | ---: | ---: |
| Maximum normal stress anywhere | 35.56 ksi | 96.2 ksi at drive–handle corner |
| Load-point deflection | 0.421 in | 0.467 in |

The hand calculations reproduce the assignment’s sample baseline results.

### 5.1.2 Comparison questions

**1. How do the maximum normal stresses compare? Why do they differ?**  
The FEM peak of 96.2 ksi is about 2.7 times the 35.56 ksi hand-calculated stress. Beam theory predicts nominal bending stress in the uniform handle and does not capture the local concentration at the sharp, re-entrant drive–handle corner. A perfectly sharp corner behaves like a stress singularity in FEM, so its peak can rise with mesh refinement. Away from the corner, the FEM handle stress follows beam theory; a real wrench would use a rounded transition.

**2. How do the displacements compare? Why do they differ?**  
The FEM load-point deflection, 0.467 in, is about 11% larger than the hand result of 0.421 in. The hand model treats the drive as a perfectly rigid clamp. In FEM, the support is applied to the upper 0.40 in of the drive, so the drive and joint rotate and flex slightly; that small root rotation is amplified along the 16 in handle. Shear deformation adds a small amount.

## 5.2 Final design — Ti-6Al-4V

### Design iterations and material choice

We used MATLAB hand calculations to screen materials and iterate the handle dimensions. The baseline M42 design was strong and inexpensive, but its 0.421 in deflection missed the 1 in target and its crack-growth safety factor was only 1.06. Material screening in Granta EduPack Level 3 used minimum fracture toughness of 45 MPa·√m and yield strength of 500 MPa, together with recyclability and acceptable-or-better fresh-water corrosion resistance. Twenty-six of 4,392 materials passed. We selected annealed Ti-6Al-4V for its strength, toughness, low density, and corrosion resistance.

Our first titanium design had a uniform handle. Hand calculations met the requirements, but FEM found 82.5 ksi at the handle–head neck, giving a fatigue safety factor below target. Widening the handle near the head reduced stress there; tapering it toward the load point made the handle more uniformly stressed. The final iteration reduced the handle peak from 82.5 ksi to about 27.8 ksi, raised FEM deflection from 1.116 in to 1.207 in, and reduced weight from 1.06 lb to 0.80 lb.

### 5.2.1 Results

**1. CAD model and key dimensions.**  
The final model has a 1.00 in diameter head and a constant-thickness handle whose width varies along its length. The drawing gives the overall geometry and key dimensions. A production wrench would extend about 3–4 in past the modeled load point to provide a grip; that unloaded extension is not included in the analysis.

| Dimension | Value |
| --- | ---: |
| Drive center to load point, L | 16.00 in |
| Handle thickness, b | 0.90 in, constant |
| Handle width at x = 0, 1, 2, 4, 8, 12, 16 in | 1.000, 0.596, 0.366, 0.330, 0.280, 0.230, 0.180 in |
| Drive | 0.375 in square, 0.50 in tall |
| Drive-base fillet | 0.04 in radius |

The width profile is h(x) = 2[0.19 − 0.00625x + 0.31e^(−x²)], where x is in inches from the drive center.

<img class="project-figure" src="{{ "/assets/images/torque-wrench-dimensioned-drawing.png" | relative_url }}" alt="Dimensioned drawing of the torque wrench" style="display:block;max-width:85%;max-height:360px;width:auto;height:auto;object-fit:contain;margin:1.25rem auto 1.75rem;" />
{:.project-figure}

**2. Material and mechanical properties.**  
The material is annealed Ti-6Al-4V. The values below use the conservative end of the Granta Level 3 ranges.

| Property | Value |
| --- | ---: |
| Young’s modulus, E | 16.0 × 10⁶ psi |
| Poisson’s ratio, ν | 0.31 |
| Yield strength, Sᵧ | 114 ksi |
| Fracture toughness, Kᵢ꜀ | 76.4 ksi·√in |
| Fatigue strength, R = −1 | 47.4 ksi at 10⁷ cycles |
| Density | 0.161 lb/in³ |

The fatigue strength is taken at 10⁷ cycles, more cycles than the required 10⁵, making it a conservative value for this design check.

<img class="project-figure" src="{{ "/assets/images/torque-wrench-material-screening.png" | relative_url }}" alt="Granta material screening chart" style="display:block;max-width:85%;max-height:360px;width:auto;height:auto;object-fit:contain;margin:1.25rem auto 1.75rem;" />
{:.project-figure}

**3. FEM loads and boundary conditions.**  
We ran a static structural analysis in ANSYS Mechanical 2026 R1. A 37.5 lbf force acts in +Y on the end face 16 in from the drive center, producing T = 600 in-lbf. The fixed support constrains the upper 0.40 in of the four drive faces; the lower 0.10 in remains free, following the assignment setup.

<img class="project-figure" src="{{ "/assets/images/torque-wrench-loads-boundary-conditions.png" | relative_url }}" alt="ANSYS load and boundary conditions: fixed support at the drive and applied end force" style="display:block;max-width:85%;max-height:360px;width:auto;height:auto;object-fit:contain;margin:1.25rem auto 1.75rem;" />
{:.project-figure}

**4. Maximum normal-stress contour from FEM.**  
The full-model contour shows tensile and compressive peaks of +42.5 and −46.8 ksi at the edge of the constrained region on the drive. These are local support-edge peaks. On the handle side faces, away from the drive, the tensile and compressive peaks are +27.65 and −27.79 ksi at about x = 3 in. The handle stress closely matches the hand calculation.

<img class="project-figure" src="{{ "/assets/images/torque-wrench-full-model-normal-stress.png" | relative_url }}" alt="Full-model ANSYS normal-stress contour, including the drive support edge" style="display:block;max-width:85%;max-height:360px;width:auto;height:auto;object-fit:contain;margin:1.25rem auto 1.75rem;" />
{:.project-figure}

<img class="project-figure" src="{{ "/assets/images/torque-wrench-handle-stress.png" | relative_url }}" alt="ANSYS normal stress on the handle side faces" style="display:block;max-width:85%;max-height:360px;width:auto;height:auto;object-fit:contain;margin:1.25rem auto 1.75rem;" />
{:.project-figure}

**5. Final FEM results and comparison with hand calculations.**

| Quantity | Hand calculation | ANSYS FEM |
| --- | ---: | ---: |
| Maximum normal stress anywhere | — | +42.5 / −46.8 ksi at drive support edge |
| Maximum handle normal stress | 27.69 ksi at x = 2.94 in | +27.65 / −27.79 ksi at about x = 3 in |
| Load-point deflection in Y | 1.130 in | 1.207 in |
| Deflection sensitivity | 1.88 × 10⁻³ in per in-lbf | 2.01 × 10⁻³ in per in-lbf |

The FEM deflection is 6.8% above the hand result because the partially supported drive and head flex and rotate; the beam calculation assumes a rigid root. The handle stresses agree within 0.5%. The required safety factors, evaluated using the 27.8 ksi peak handle stress, are Xₒ = 114/27.8 = 4.1 for yield, Xₖ = 6.9 for crack growth, and Xₛ = 47.4/27.8 = 1.71 for fatigue. Each exceeds its target.

<img class="project-figure" src="{{ "/assets/images/torque-wrench-deflection.png" | relative_url }}" alt="ANSYS load-point deflection: 1.207 in at 600 in-lbf" style="display:block;max-width:85%;max-height:360px;width:auto;height:auto;object-fit:contain;margin:1.25rem auto 1.75rem;" />
{:.project-figure}

**6. Weight, cost, and environmental factors.**

| Factor | M42 baseline | Final Ti-6Al-4V design |
| --- | ---: | ---: |
| Weight | 1.04 lb | 0.80 lb |
| Material cost | $6.26 | $8.61–$9.88 |
| Recyclability | Yes | Yes |
| Fresh-water corrosion resistance | Acceptable | Excellent |
| Machinability | Average | Poor; machining speed 38.2 sfm |

The titanium wrench is lighter and more corrosion resistant, but the material costs about 1.4 times as much as the baseline and machines more slowly, increasing manufacturing cost. Titanium also has a susceptibility to stress-corrosion cracking in chloride environments, which would need attention in service and material qualification.

### 5.2.2 Reflection

**1. Other environmental, economic, safety, or aesthetic factors.**  
A commercial wrench would need accurate, readable torque markings and calibration that stays stable over years of use. I would evaluate overloads, drops, grip comfort, surface finish, drive wear, and whether a hardened steel drive insert is needed. Manufacturing volume, machining time, titanium’s embodied energy, repairability, packaging, and end-of-life recycling would affect cost and environmental impact.

**2. Additional information, knowledge, and skills needed.**  
I would need to compare forging and machining, learn heat treatment and tolerancing, and estimate production cost at realistic volumes. I would also need prototype fatigue and overload testing, calibration methods, mesh-convergence work, realistic socket-contact modeling, and knowledge of applicable standards and product-liability requirements.

**3. How I would acquire the needed knowledge and skills.**  
I would study ASM handbooks, material-supplier data, and the relevant standards; consult machinists and manufacturing and design engineers; and inspect existing torque wrenches to understand their construction. I would build and test prototypes, then use the results to improve the analysis and design.

**4. Why lifelong learning matters and how I plan to continue learning.**  
This project required materials selection, fracture and fatigue analysis, beam theory, CAD, and FEM, and each method revealed different limits in the design. Materials, tools, and standards continue to change, so engineers need to keep learning throughout their careers. I plan to do that through continued coursework, hands-on design and testing, mentorship from experienced engineers, and regular study of technical literature and standards.
