# Pick and place factory simulation

Material handling system that moves the ten parts from the source conveyor **B1** into the destination **Box** in the Virtual Learning Factory Toolkit (VEB.js), routing them around the obstacle **Grid**. These are fixed elements of the factory layout: their position and model cannot be changed.

Course: Digital Factory – Prof. M. Urgo and W. Terkaj

Author: Andrea Esposito

## Quick start (1 minute)

1. Click this link to run the model:

   **[▶ Open DFE_03 in VEB.js](https://digital-factory.io/vebjs/?inputscene=https://aespositoandrea-coder.github.io/Simulation_Pick-Place_line/DFE_03&inputanim=https://aespositoandrea-coder.github.io/Simulation_Pick-Place_line/DFE_03_anim&inputenv=https://aespositoandrea-coder.github.io/Simulation_Pick-Place_line/DFE_03_env&repoMod3d=https://aespositoandrea-coder.github.io/Simulation_Pick-Place_line/models/)**

2. Wait until the scene is fully loaded (about 20–30 s).
3. Press **Start**.
4. Keep the browser tab **in the foreground** for the whole lot (about 90 s): the physics advances with the rendered frames, so a background tab slows down the motion.

<details><summary>Full link (if needed, copy and paste)</summary>

```
https://digital-factory.io/vebjs/?inputscene=https://aespositoandrea-coder.github.io/Simulation_Pick-Place_line/DFE_03&inputanim=https://aespositoandrea-coder.github.io/Simulation_Pick-Place_line/DFE_03_anim&inputenv=https://aespositoandrea-coder.github.io/Simulation_Pick-Place_line/DFE_03_env&repoMod3d=https://aespositoandrea-coder.github.io/Simulation_Pick-Place_line/models/
```
</details>

## What you will see

Conveyor B1 → **Cartesian robot PP** → **Conveyor B2** → **Conveyor B2E** → **Cartesian robot PP2** → **Conveyor B3** → **Conveyor B3E** → **Robotic arm UR1** → Box (2 rows × 5 cells)

- Belts run at 200 mm/s (B1), 150 mm/s (B2, B2E) and 160 mm/s (B3, B3E).
- **B2E** and **B3E** are short accumulation zones in front of the robots: the main belts run continuously and stop only when the zone in front of the robot is occupied.
- **UR1** (6-axis robot on a 200 mm pedestal) places the parts in the Box, about one part every 5.2 s.
- **End of lot by counting sensors:** SensorPick stops B1 after the 10th part, SensorZ2 stops B2 when the 10th part has passed onto B2E, SensorEnd stops B3, B3E and B2E after UR1 has picked the 10th part.

Expected result: 10/10 parts in the Box, lot completed in about 86 s.

## Initial situation

The initial configuration contains the source conveyor **B1** with the ten parts, the Cartesian robot **PP**, the obstacle **Grid** and the destination **Box**. Their positions cannot be modified, except for the Cartesian robot **PP**.

<img width="730" height="664" alt="initial_situation" src="https://github.com/user-attachments/assets/66385bac-66e3-415c-996c-273a413b9a63" />

## Contents

| File / folder | Content |
|---|---|
| `DFE_03.xlsm` | Modelling spreadsheet for animation, environment and assets. Source of all the JSON files; it contains all the StateCharts used. |
| `DFE_03.json` | Models description, layout, physics properties and all the StateCharts. |
| `DFE_03_anim.json` | Animation (only the start events). |
| `DFE_03_env.json` | Environment (cameras, lights, physics). |
| `models/` | All 3D models used by the scene. |
| `Video_demonstration/` | Video of the working line. |
| `Technical_report/` | The 5-page technical report (PDF) and a short PowerPoint presentation of the work objectives and results. |
