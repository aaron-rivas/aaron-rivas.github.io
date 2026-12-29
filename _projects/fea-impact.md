---
# ===================== PROJECT SETTINGS (edit these) =====================
published: true

title: Transient Impact Response of an Aircraft Skin Panel
order: 3
summary: An ANSYS transient study of how edge support, material and thickness change an aircraft skin panel's response to a 5 kN impact.
description: An ANSYS transient study of how edge support, material and thickness change an aircraft skin panel's response to a 5 kN impact.   # search and link previews; keep the same as summary
date_range: Fall 2026
award: ""
tags: [ANSYS Mechanical, Transient FEA, Shell elements, Mesh convergence, Analytical verification]

# MEDIA — upload files to assets/img/fea-impact/ then paste the path between the quotes.
thumbnail: "/assets/img/fea-impact/thumb.jpg"
hero_image: "/assets/img/fea-impact/stress-contour.jpg"   # shown only if there is no video
hero_alt: "Maximum principal stress contour on the skin panel shortly after impact"
youtube_id: "Mp6N76NvEAk"     # from youtu.be/Mp6N76NvEAk

stats:
  - value: "0.2%"
    label: agreement with the analytical Navier solution
  - value: "52%"
    label: lower peak stress from 2.0 to 3.0 mm
  - value: "4.4×"
    label: higher edge stress when clamped
  - value: "0.02%"
    label: peak change between the two finest meshes

role: "Individual project. I built the model in ANSYS, ran the mesh-convergence study and all four design cases, verified the results against an analytical solution, and wrote the report."

gallery:
  - src: "/assets/img/fea-impact/g-geometry.png"
    caption: Panel geometry with the 20 mm load patch
  - src: "/assets/img/fea-impact/g-mesh-full.jpg"
    caption: Full-panel mesh, 5 mm elements
  - src: "/assets/img/fea-impact/g-mesh-patch.jpg"
    caption: Mesh refined to 1 mm at the load patch
  - src: "/assets/img/fea-impact/g-impact-force.png"
    caption: Applied force, a 5 kN triangular pulse over 2 ms
  - src: "/assets/img/fea-impact/g-stress-contour.jpg"
    caption: Maximum principal stress contour, steel, simply supported, at 1.04 ms
# ==========================================================================
---

## The question

Aircraft skin panels are thin and light. On the ground they often take low-velocity impacts from dropped tools or fasteners. These may not puncture the skin, but the transient bending can still cause high local stress, dents and hidden damage.

I modeled one such impact to see how **edge support**, **material** and **panel thickness** change the stress where the panel is struck, and which configuration resists the impact best.

## The model

- **Geometry:** a flat 600 × 400 mm panel modeled as a mid-surface shell, 2.0 mm thick (3.0 mm for the thickness study). Center lines and a 20 mm circle were imprinted so a node sits exactly at the center and the load has a defined patch.
- **Load:** a 5 kN triangular force pulse peaking at 1 ms and ending at 2 ms, spread over the 20 mm patch (15.9 MPa at peak).
- **Elements and mesh:** SHELL181 four-node shells with a 5 mm global size, refined to 1 mm at the load patch, for 10,793 nodes and 10,988 elements.
- **Solver:** full transient analysis with the implicit HHT-α time integrator, a fixed 0.02 ms step from 0 to 30 ms (1,500 steps). That gives 50 steps across the load rise and more than 1,000 per fundamental period.
- **Materials:** structural steel and aluminum alloy from the ANSYS library, modeled as linear elastic.

| Run | Material | Edge support | Thickness |
| --- | --- | --- | --- |
| R1 (baseline) | Steel | Simply supported | 2.0 mm |
| R2 | Steel | Clamped | 2.0 mm |
| R3 | Aluminum alloy | Simply supported | 2.0 mm |
| R4 | Steel | Simply supported | 3.0 mm |

## Checking the model

**Mesh convergence.** Refining from a 20 mm to a 10 mm mesh changed the peak stress by 0.56%, and from 10 mm to 5 mm by only 0.02%, so the 5 mm mesh is converged.

**Analytical verification.** I compared the ANSYS results against the Navier solution for a simply supported plate under the same pulse. Stress and deflection histories overlay almost exactly, with peaks within 0.2% for all three simply supported runs.

![ANSYS and Navier analytical stress and deflection histories overlapping over 30 ms](/assets/img/fea-impact/verification.png)

## Results

In every run the highest stress is a sharp peak on the bottom surface under the load patch, about 1.08 ms after impact, just after the force peaks.

| Run | Peak σ₁, bottom center (MPa) | Peak center deflection (mm) | Peak σ₁ at edges, bottom / top (MPa) |
| --- | --- | --- | --- |
| R1 Steel, simply supported, 2.0 mm | 1,701 | 27.9 | 323 / 318 |
| R2 Steel, clamped, 2.0 mm | 1,693 | 19.5 | 1,408 / 1,036 |
| R3 Aluminum, simply supported, 2.0 mm | 1,745 | 77.9 | 312 / 307 |
| R4 Steel, simply supported, 3.0 mm | 822 | 11.4 | 157 / 156 |

**Edge support moves the risk to the edges.** Clamping the edges barely changes the peak at the center, because the peak arrives before bending waves can reflect back from the edges. Clamping cuts center deflection about 30%, but the edges now carry the bending moment, so peak edge stress rises 4.4× on the bottom surface and 3.3× on the top. For a riveted skin, that shifts the risk from the impact site to the fasteners.

![Stress at the panel center is nearly the same for both supports, while edge stress is much higher when clamped](/assets/img/fea-impact/edge-support.png)

**Material makes little difference to stress.** Aluminum's peak is only 2.6% higher than steel's, and the two stress histories nearly overlay. Aluminum deflects 2.79× more, close to its 2.83× lower mass per unit area. On a strength-to-weight basis aluminum is the better skin material, with a specific yield strength of 101 kN·m/kg versus 32 kN·m/kg for steel.

![Steel and aluminum stress histories at the panel center almost overlap](/assets/img/fea-impact/material.png)

**Thickness is the most effective change.** Going from 2.0 to 3.0 mm cut the peak center stress 52% (1,701 to 822 MPa), center deflection 59% and edge stress 51%, for 50% more panel mass.

![The 3.0 mm panel's peak stress is about half the 2.0 mm panel's](/assets/img/fea-impact/thickness.png)

![Center deflection over time for all four runs; aluminum deflects most, the 3.0 mm steel panel least](/assets/img/fea-impact/deflection.png)

## Limitations

- The model is linear elastic, but the peak stresses exceed yield by more than six times. A real panel would yield and dent, so these stresses are upper-bound estimates, and dent depth can't be compared.
- Center deflections reach 4 to 39 times the panel thickness, beyond small-deflection theory, so deflections are overpredicted.
- The force is prescribed, so the impactor's mass and stiffness aren't modeled.
- The panel is idealized as flat and unstiffened, with ideal supports.

## What's next

An elastic-plastic material model with large-deflection effects, a modeled impactor and a curved, stiffened panel would bring the study closer to real aircraft skins.
