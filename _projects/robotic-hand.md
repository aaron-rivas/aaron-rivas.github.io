---
# ===================== PROJECT SETTINGS (edit these) =====================
title: Vision-Based Robotic Hand
order: 1                      # position on the home page (1 = first)
summary: A tendon-driven robotic hand that copies an operator's hand gestures in real time from a webcam feed.
description: A tendon-driven robotic hand that copies an operator's hand gestures in real time from a webcam feed.   # search and link previews; keep the same as summary
date_range: Fall 2026
award: "1st Place, Mechatronics, UTEP AME Project Showcase"
tags: [Python, MediaPipe, Arduino, Servo control, Mechanism design, 3D printing]

# MEDIA — upload files to assets/img/robotic-hand/ then paste the path between the quotes.
# Leave a field as "" and that piece is simply hidden.
thumbnail: "/assets/img/robotic-hand/thumb.jpg"       # card image on the home page
hero_image: "/assets/img/robotic-hand/hand-demo.jpg"  # shown only if there is no video
hero_alt: "Robotic hand on its rotating base at the AME Project Showcase"
youtube_id: "pna1zPsgAxU"     # from youtu.be/pna1zPsgAxU

stats:
  - value: "330 ms"
    label: end-to-end response (measured)
  - value: "6 actuators"
    label: MG996R servos driving five fingers and the wrist
  - value: "Full range"
    label: of motion, 0–90° at each finger joint

# One or two sentences on exactly what YOU did on the team. Leave "" to hide.
role: "I led the build end to end: I designed the parts and the tendon mechanism, selected the materials, designed and wired the circuit, assembled the hand, and wrote the documentation."

gallery:
  - src: "/assets/img/robotic-hand/hand-demo.jpg"
    caption: The finished hand on its rotating wrist base
  - src: "/assets/img/robotic-hand/tendons.jpg"
    caption: 3D-printed hand during assembly, with tendons routed through the palm
  - src: "/assets/img/robotic-hand/wiring.jpg"
    caption: Wiring the six servos, Arduino and power junctions
  - src: "/assets/img/robotic-hand/showcase-poster.jpg"
    caption: Presenting at the UTEP AME Project Showcase
  - src: "/assets/img/robotic-hand/showcase-team.jpg"
    caption: The team at the showcase
# ==========================================================================
---

## The problem

Handling hazardous materials in a glovebox keeps an operator's hands close to the hazard. We built this hand as a proof of concept for teleoperation: the operator moves their own hand in front of a camera, and the robotic hand does the work.

## How it works

1. **Hand tracking.** A webcam feeds a Python program that uses MediaPipe to locate 21 hand landmarks in every frame.
2. **Joint angles.** From those landmarks the program computes how far each of the five fingers is bent and how far the wrist is rolled, scales each to 0–100%, and smooths the values to reduce jitter. If no hand is in view, it resets the smoothing and sends nothing.
3. **Communication.** Every 40 ms (25 packets per second) the laptop sends one packet with the five finger values and the wrist value to an Arduino over USB serial.
4. **Actuation.** The Arduino checks each packet, converts each percentage to that servo's calibrated pulse, and every 10 ms steps each servo toward its target with a speed limit. Each finger is pulled by a tendon wound on a servo spool. We sized the spools from a tendon-excursion model so the servo's travel matches the finger's full bend.
5. **Safety.** If no valid packet arrives for 0.5 s, the hand opens and the wrist centers. After 10 s the servo outputs switch off.

![Flowchart of the laptop program and the Arduino firmware, linked by USB serial at 25 packets per second](/assets/img/robotic-hand/flowchart.png)

<!-- EDIT (optional): add a sentence on a design choice you're proud of, e.g. how you
     tuned the smoothing, how you routed the tendons, or why the servos step with a speed limit. -->

## Hardware

- **Controller:** Arduino Uno R3, powered over USB, with servo signals on pins D3–D8
- **Actuators:** six MG996R servos, one per finger plus one for the wrist
- **Power:** bench supply set to 6.0 V with a 6 A limit, feeding the servos through lever-connector junctions, with a 2200 µF capacitor across the servo supply
- **Grounding:** the Arduino and the supply share a common ground, and the supply's positive line never connects to the Uno's 5V or VIN pins

![Circuit diagram: laptop to Arduino over USB, Arduino signal pins D3 to D8 to six MG996R servos, and a 6 V bench supply powering the servos](/assets/img/robotic-hand/circuit.png)

## Results

- Full range of motion on every finger
- About 330 ms measured from a gesture in front of the camera to the hand moving, against a 300 ms design target
- Awarded 1st Place in the Mechatronics category at the UTEP AME Project Showcase

<!-- EDIT (optional): uncomment and fill in this section by deleting the arrow lines.
## What I'd improve

- 
- 
-->
