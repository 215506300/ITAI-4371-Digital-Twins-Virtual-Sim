# Lab 2: Build and Render Your Capstone Space

**Week 9 | 20 points | Tool: Blender**

## Objective

Build a simple 3D workcell for the capstone system from primitive geometry at real-world scale (1 Blender unit = 1 m), assign at least two materials, add a light and a camera, and render a PNG.

## What was built

A cafe order workcell: entrance door, stanchion queue lane with five customers, open Register 1 with a barista, a roped-off Register 2 (the tested fix), a back bar with espresso machine, grinders and brewer, a red walk-away zone at the sixth queue position, and colored floor paths for arrival, served exit and walk-away exit.

## Deliverables

| File | Description |
|---|---|
| [cafe_render.png](cafe_render.png) | Final rendered image |
| [Lab2_Tanweer_Maira_Cafe.blend](Lab2_Tanweer_Maira_Cafe.blend) | Blender source scene |
| [Tanweer_Maira_Lab2_Capstone_Space.docx](Tanweer_Maira_Lab2_Capstone_Space.docx) | Submitted document with figure and abstract |
| [submission.md](submission.md) | Technical abstract as plain text |

## Render

![Cafe render](cafe_render.png)

## How 3D entities map to the simulation

| 3D entity | AnyLogic block |
|---|---|
| Glass entrance door | Source (arrivals) |
| Stanchion lane | Queue |
| Open register and barista | Service with ResourcePool |
| Roped-off Register 2 | The tested fix (extra pool capacity) |
| Red floor zone | Walk-away at the sixth position |
| Served exit path | Sink |

The back bar equipment is context only and is not modeled in the simulation.

Week view: [week-09](../../week-wise/week-09-spatial-build-and-render/lab-2-build-and-render/)
