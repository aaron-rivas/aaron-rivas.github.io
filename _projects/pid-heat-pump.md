---
# ===================== PROJECT SETTINGS (edit these) =====================
title: Closed-Loop Thermal Control for a Heat Pump
order: 2
summary: A Simulink heat pump model with a PID controller that cut energy use 69% versus on-off control.
description: A Simulink heat pump model with a PID controller that cut energy use 69% versus on-off control.   # search and link previews; keep the same as summary
date_range: Spring 2026
award: "Best Presentation, COURI Spring 2026 Symposium"
tags: [MATLAB, Simulink, PID control, System modeling, Stability analysis]

# MEDIA — upload files to assets/img/pid-heat-pump/ then paste the path between the quotes.
thumbnail: "/assets/img/pid-heat-pump/thumb.png"
hero_image: "/assets/img/pid-heat-pump/pid-vs-onoff-oscillation.png"
hero_alt: "Room temperature over one hour: PID holds near the setpoint while on-off control oscillates in a sawtooth"
youtube_id: ""

stats:
  - value: "69%"
    label: less energy than on-off control
  - value: "7.6%"
    label: overshoot (target under 10%)
  - value: "590 s"
    label: settling time (target under 600 s)
  - value: "0.22 °C"
    label: RMS temperature error (on-off 1.06 °C)

role: "I wrote all the MATLAB code and built the full Simulink block design, tuned the PID controller, and created all of the plots and analysis."

gallery:
  - src: "/assets/img/pid-heat-pump/showcase-poster.jpg"
    caption: Presenting at the COURI Spring 2026 Symposium
  - src: "/assets/img/pid-heat-pump/showcase-team.jpg"
    caption: The team at the symposium
  - src: "/assets/img/pid-heat-pump/bode.png"
    caption: Bode diagram of the closed loop
  - src: "/assets/img/pid-heat-pump/pole-zero.png"
    caption: Pole-zero map, with all poles in the left half-plane
  - src: "/assets/img/pid-heat-pump/nyquist.png"
    caption: Nyquist plot near the critical point
# ==========================================================================
---

## The problem

Outdoor temperature changes all day, and conventional on-off thermostats don't track it smoothly. They run the heat pump at full power or not at all, so the room overshoots and oscillates around the setpoint. Each unnecessary cycle wastes energy and raises utility costs.

**Goal:** design and simulate a model-based, closed-loop PID temperature controller that holds the setpoint with minimal overshoot and oscillation, using only the energy it needs, while staying simple and cost-effective.

**Design targets:** overshoot under 10%, settling time under 600 s, rise time under 120 s.

## The model

We modeled the full system in MATLAB Simulink as four linked subsystems:

1. **Control electronics and sensors:** the PID controller acting on the temperature error, heating/cooling mode selection with a ±0.5 °C deadband, and a first-order sensor delay.
2. **Electric motor:** a DC armature circuit (0–120 V) driving the compressor through torque and back-EMF, with compressor speed limited to 0–600 rad/s.
3. **Heat pump:** a scroll compressor and R-410A refrigeration cycle, with a reversing valve for heating and cooling. Design COP is 3.66 when heating.
4. **Room thermal system:** a 60 m³ room modeled as one lumped thermal mass (time constant about 4.7 min) losing heat through the wall to the outdoor air.

[![Simulink block diagram showing the controller, electric motor, heat pump and room thermal subsystems](/assets/img/pid-heat-pump/block-diagram.png)](/assets/img/pid-heat-pump/block-diagram.png)
*Click the diagram to open it full size.*

**Tuning.** I tuned the PID gains separately for heating and cooling, since the plant responds differently in each mode:

| Mode | K<sub>p</sub> (V/°C) | K<sub>i</sub> (V/°C·s) | K<sub>d</sub> (V·s/°C) | Filter N |
| --- | --- | --- | --- | --- |
| Heating (cold day) | 9.78 | 0.0652 | 292.2 | 0.0985 |
| Cooling (hot day) | 4.51 | 0.0276 | 29.47 | 0.0194 |

<!-- EDIT (optional): add how you tuned the gains, e.g. Simulink's PID Tuner or manual tuning. -->

## Results

**A 24-hour extreme swing (0 °C to 40 °C outdoors).** The controller holds the room at 22 °C all day and switches automatically between heating and cooling as the outdoor temperature crosses the setpoint.

![Indoor temperature held at 22 °C while outdoor temperature swings from 0 °C to 40 °C over 24 hours](/assets/img/pid-heat-pump/extreme-swing.png)

**Startup from 28 °C** (0 °C outdoors) met all three targets: 120 s rise time, 590 s settling time and 7.56% overshoot.

![Startup transient: room temperature settles at the 22 °C setpoint within 10 minutes, with compressor speed below](/assets/img/pid-heat-pump/startup-transient.png)

**PID vs. on-off control.** Over the same day, the PID controller held the room within a fraction of a degree, with an RMS error of 0.218 °C versus 1.057 °C for on-off control. On-off control cycles in a constant sawtooth.

![Distribution of temperature error: PID tightly centered at zero, on-off spread across about ±2 °C](/assets/img/pid-heat-pump/error-distribution.png)

**Energy.** The PID controller used 24.26 kWh in a day versus 78.21 kWh for on-off control, a 69% reduction (53.96 kWh/day). At $0.12/kWh, that's about $2,363 saved per year.

![Cumulative compressor energy over 24 hours: on-off control reaches 78.21 kWh, PID 24.26 kWh](/assets/img/pid-heat-pump/cumulative-energy.png)

**Stability.** The closed loop is stable, with all poles in the left half-plane. The gain margin is 31.06 (29.84 dB) and the phase margin is 69.19°, which indicates well-damped behavior with little overshoot. The stability plots are in the gallery below.

## What's next

- Increase the model's fidelity
- Develop a user interface for the controller
