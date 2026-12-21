---
# ===================== PROJECT SETTINGS (edit these) =====================
title: Closed-Loop Thermal Control for a Heat Pump
order: 2
summary: A Simulink heat pump model with a PID controller that cut energy use 69% versus on-off control.
date_range: Spring 2026 · MECH 3345 System Dynamics · Team project
award: "Best Presentation — COURI Spring 2026 Symposium"
tags: [MATLAB, Simulink, PID control, System modeling]

# MEDIA — upload files to assets/img/pid-heat-pump/ then paste the path between the quotes.
thumbnail: ""                 # e.g. /assets/img/pid-heat-pump/thumb.png
hero_image: ""                # e.g. /assets/img/pid-heat-pump/response.png (PID vs on-off plot works well)
hero_alt: "Room temperature response under PID control compared with on-off control"
youtube_id: ""

stats:
  - value: "7.6%"
    label: overshoot
  - value: "69%"
    label: less energy than on-off control

role: ""                      # one or two sentences on what YOU did

gallery:
  - src: ""                   # e.g. /assets/img/pid-heat-pump/simulink.png
    caption: Simulink model of the heat pump and room
  - src: ""                   # e.g. /assets/img/pid-heat-pump/response.png
    caption: Temperature response, PID vs. on-off control
  - src: ""                   # e.g. /assets/img/pid-heat-pump/energy.png
    caption: Energy use comparison
# ==========================================================================
---

## The problem

On-off thermostats switch the heat pump fully on or fully off. The room temperature swings around the setpoint and the system wastes energy on every cycle.

## Approach

- Modeled the heat pump and the room's thermal dynamics in MATLAB Simulink.
- Replaced on-off switching with a PID controller tuned to reduce temperature oscillation and overshoot.
- Ran both controllers on the same model and compared their temperature response and energy use.

<!-- EDIT: add one line on how you tuned the gains (e.g. manual tuning, Ziegler–Nichols,
     or Simulink's PID Tuner) and the final Kp, Ki, Kd if you can share them. -->

## Results

- 7.6% overshoot
- 69% less energy than on-off control
- Presented at the UTEP COURI Spring 2026 Symposium and won Best Presentation in Engineering, Computational & Applied Sciences
