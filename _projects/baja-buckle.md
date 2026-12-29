---
# ===================== PROJECT SETTINGS (edit these) =====================
published: true

title: Mini-Baja Seat Belt Buckle
order: 4
summary: A steel seat belt buckle designed for a 5 kN load, where the bolt hole turned out to matter more than the strap slot.
description: A steel seat belt buckle designed for a 5 kN load, where the bolt hole turned out to matter more than the strap slot.   # search and link previews; keep the same as summary
date_range: Spring 2026
award: ""
tags: [Autodesk Fusion, FEA, Stress concentration, Design for strength, 3D printing]

thumbnail: "/assets/img/baja-buckle/thumb.jpg"
hero_image: "/assets/img/baja-buckle/final-print.jpg"
hero_alt: "3D-printed prototype of the final buckle, with a strap slot and a bolt hole"
youtube_id: ""

stats:
  - value: "5 kN"
    label: design load
  - value: "3.05"
    label: lowest factor of safety, final design (target 3)
  - value: "7.5%"
    label: gap between hand calculation and FEA

role: "Solo project. I did the hand calculations, CAD, FEA, redesign and prototypes."

gallery:
  - src: "/assets/img/baja-buckle/g-front.jpg"
    caption: Final shape, printed in PLA
  - src: "/assets/img/baja-buckle/g-printing.jpg"
    caption: First layer of the final shape
  - src: "/assets/img/baja-buckle/g-plate.jpg"
    caption: The original plate, printed for comparison
# ==========================================================================
---

## The task

A Mini-Baja car needs a buckle plate that joins the seat belt strap to a bolt on the frame. For my Mechanical Design class, I designed one in AISI 1018 steel to carry 5,000 N with a factor of safety of at least 3, then looked for ways to make it lighter.

With a yield strength of 370 MPa, that limits the stress to 123 MPa.

## Starting point: the strap slot

I started with a 152 × 51 × 3 mm plate with a 1 in strap slot and a 1/4 in bolt hole. The narrow ends of the slot concentrate stress, so I calculated the peak there by hand and checked it in Fusion.

| | Peak stress at the slot | Factor of safety |
| --- | --- | --- |
| Hand calculation | 89.1 MPa | 4.15 |
| Fusion FEA | 96.9 MPa | 3.81 |

![Fusion stress plot of the original plate, with the highest stress at the ends of the strap slot](/assets/img/baja-buckle/fea-v1.jpg)

## Making it lighter

I tried two directions:

- **Thinner plate:** 3.0 to 2.5 mm, saving 17% of the mass.
- **New shape:** cut away the lightly loaded corners and make the plate thicker, saving about 4%.

<div class="photo-pair">
  <figure><img src="/assets/img/baja-buckle/drawing-v1.png" alt="Dimensioned drawing of the original rectangular plate"><figcaption>Original plate, 3 mm thick</figcaption></figure>
  <figure><img src="/assets/img/baja-buckle/drawing-final.png" alt="Dimensioned drawing of the final tapered shape"><figcaption>Final shape, 6.5 mm thick</figcaption></figure>
</div>

Judged by the slot alone, the thinner plate wins easily.

## The check that changed the answer

The simulation held the bolt hole fixed, so it never showed the bolt pressing on the edge of the hole. I checked that bearing stress by hand:

| Design | Mass | FEA peak stress | Bearing stress at the bolt | Lowest factor of safety |
| --- | --- | --- | --- | --- |
| Original, 3.0 mm | 183 g | 96.9 MPa | 262 MPa | 1.4 |
| Thinner, 2.5 mm | 152 g | 103.8 MPa | 315 MPa | 1.2 |
| **New shape, 6.5 mm** | **175 g** | **121.1 MPa** | **121 MPa** | **3.05** |

The bolt hole needs at least 6.4 mm of steel to meet the target, while the slot needs only about 2.2 mm. That rules out the thinner plate. The new shape is the only one of the three that passes both checks, and it is still slightly lighter than the original.

![Fusion stress plot of the final shape, with the highest stress at the ends of the strap slot](/assets/img/baja-buckle/fea-final.jpg)

## Limitations

This is a class design study, not a part approved for use in a car. I only analyzed a steady load, not a crash impact or fatigue, and the prototypes are PLA prints for checking shape, not strength.

## What I'd do next

- Model the bolt contact in FEA instead of fixing the hole
- Try a larger bolt, which would lower the bearing stress and allow a thinner, lighter plate
- Pull-test a steel version to check the calculations
