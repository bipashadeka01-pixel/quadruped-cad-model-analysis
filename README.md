# Quadruped Robot — CAD Design & Gait Simulation

A simplified quadruped robot designed in SolidWorks, with walking gait (trot) generated and validated through inverse kinematics in Python.

![Quadruped trot gait simulation](Q6_quadruped_simulation.gif)

## Overview

- **Body:** Rectangular frame, 350 × 200 × 30 mm
- **Legs:** 4 identical legs, 2-DOF each (hip + knee), planar sagittal motion
- **Gait:** Diagonal trot — front-left/rear-right and front-right/rear-left move as diagonal pairs, 0.5-cycle phase offset
- **Joint limits:** Hip ±45°, Knee 20°–160°
- **Stride length:** 80 mm · **Cycle time:** 0.8 s · **Walking speed:** 100 mm/s

## How it works

1. **CAD assembly** (SolidWorks) — body frame + 4 legs, hip and knee joints defined with motion limits, full bilateral symmetry.
2. **Gait trajectory** — foot tip path generated per leg (stance: linear sweep on the ground; swing: sine-arc lift), with per-leg phase offsets for the trot pattern.
3. **Inverse kinematics** — 2-link planar IK converts each foot position into hip/knee joint angles.
4. **Stability check** — static stability margin computed from the support polygon formed by the 4 foot contact points; CoM confirmed inside the polygon (SSM = 100 mm).

## Repo contents

| File / folder | Description |
|---|---|
| `CAD_files/` | SolidWorks parts, assembly, and STEP export |
| `gait_trajectory.py` | Python script — IK, gait generation, all plots |
| `Quadruped_Robot_Report.pdf` | Full write-up (design, math, validation, limitations) |
| `All_Plots_Q4_Q5_Q6_Q7.pdf` | Foot trajectory, joint angle, and stability plots |
| `Q6_quadruped_simulation.gif` | Animated trot gait |
| `Screenshots/` | CAD assembly views (front, top, right, isometric) |

## Run it

```bash
pip install numpy matplotlib
python gait_trajectory.py
```

Generates the foot trajectory, hip/knee joint angle plots (single leg + all 4 legs), and the static stability diagram.

## CAD preview

<img src="Screenshots/isometric.png" width="450">

## Design limitations

- Planar 2-DOF legs only — no turning or lateral motion (would need a 3rd hip DOF for abduction/adduction)
- No actuator/torque modeling — joints treated as ideal revolutes
- Trot gait is dynamically (not statically) stable during the 2-foot-contact phase
- No terrain adaptation — fixed trajectory assumes flat ground
