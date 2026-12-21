---
# ===================== PROJECT SETTINGS (edit these) =====================
title: Vision-Based Robotic Hand
order: 1                      # position on the home page (1 = first)
summary: A tendon-driven robotic hand that copies an operator's hand gestures in real time from a webcam feed.
date_range: Fall 2026 · MECH 4346 Mechatronics · Team project
award: "1st Place, Mechatronics — UTEP AME Project Showcase"
tags: [Python, MediaPipe, Arduino, Servo control, Mechanism design]

# MEDIA — upload files to assets/img/robotic-hand/ then paste the path between the quotes.
# Leave a field as "" and that piece is simply hidden.
thumbnail: ""                 # card image on the home page, e.g. /assets/img/robotic-hand/thumb.jpg
hero_image: ""                # big image at the top (used only if there is no video)
hero_alt: "Robotic hand mirroring an operator's open-hand gesture"
youtube_id: ""                # from your unlisted YouTube link: youtu.be/XXXXXXXXXXX -> XXXXXXXXXXX

stats:
  - value: "300 ms"
    label: end-to-end response
  - value: "6"
    label: servos (5 fingers + wrist)
  - value: "Full"
    label: finger range of motion

# One or two sentences on exactly what YOU did on the team. Leave "" to hide.
role: ""

gallery:
  - src: ""                   # e.g. /assets/img/robotic-hand/cad.jpg
    caption: CAD model of the hand and tendon routing
  - src: ""                   # e.g. /assets/img/robotic-hand/spools.jpg
    caption: Servo spools sized from the tendon-excursion model
  - src: ""                   # e.g. /assets/img/robotic-hand/wiring.jpg
    caption: Arduino and servo wiring
  - src: ""                   # e.g. /assets/img/robotic-hand/showcase.jpg
    caption: At the UTEP AME Project Showcase
# ==========================================================================
---

## The problem

Handling hazardous materials in a glovebox keeps an operator's hands close to the hazard. We built this hand as a proof of concept for teleoperation: the operator moves their own hand in front of a camera, and the robotic hand does the work.

## How it works

1. **Hand tracking.** A webcam feeds a Python program that uses MediaPipe hand tracking to estimate how far each finger is bent and how the wrist is rotated.
2. **Control.** The program converts those estimates into servo commands and sends them to an Arduino.
3. **Actuation.** The Arduino drives six servos, one per finger plus one for the wrist. Each finger is pulled by a tendon wound on a servo spool. We sized the spools from a tendon-excursion model so the servo's travel matches the finger's full bend.

<!-- EDIT (optional): add a sentence on a design choice you're proud of, e.g. how you
     filtered jittery tracking data, how you routed the tendons, or how you powered six servos. -->

## Results

- Full range of motion on every finger
- About 300 ms from a gesture in front of the camera to the hand moving
- Awarded 1st Place in the Mechatronics category at the UTEP AME Project Showcase

<!-- EDIT (optional): uncomment and fill in this section by deleting the arrow lines.
## What I'd improve

- 
- 
-->
