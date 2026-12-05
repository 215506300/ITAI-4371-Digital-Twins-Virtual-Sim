# Lab 3: Capstone Asset Pipeline (OpenUSD)

**Week 10 | 20 points | Tools: Blender 5.2, VS Code**

Paired with [Weekly 2](../weekly-assignments/weekly-2-generated-3d-models/).

## Objective

Model one key capstone asset at real metric scale, apply transforms so scale reads (1, 1, 1), name every part with `Thing_Number_Part` syntax, export to plain-text OpenUSD (`.usda`) and inspect the schema.

## The asset

The service counter and POS register, 2.0 x 0.7 x 1.1 m.

| Group | Parts |
|---|---|
| `Counter_01` | `Counter_01_Cabinet`, `Counter_01_Countertop`, `Counter_01_KickPlate` |
| `Register_02` | `Register_02_Base`, `Register_02_Stand`, `Register_02_Monitor`, `Register_02_CardReader` |

## Deliverables

| File | Description |
|---|---|
| [CoffeeCounter_01.usda](CoffeeCounter_01.usda) | Exported OpenUSD ASCII scene |
| [screenshots/Screenshot1_Viewport_Outliner.png](screenshots/Screenshot1_Viewport_Outliner.png) | Blender viewport with expanded Outliner and scale (1, 1, 1) |
| [screenshots/Screenshot2_USDA_Schema.png](screenshots/Screenshot2_USDA_Schema.png) | Raw `.usda` text with part tokens highlighted |
| [submission.md](submission.md) | Three schema observations and the technical abstract |

The Blender source scene for the cafe is in [lab-2](../lab-2-build-and-render/) and in the [capstone](../capstone/usd-asset/) folder.

## Screenshot 1: Blender viewport and Outliner

![Viewport and Outliner](screenshots/Screenshot1_Viewport_Outliner.png)

## Screenshot 2: USDA schema

![USDA schema](screenshots/Screenshot2_USDA_Schema.png)

## Schema observations at a glance

| Token | What it means |
|---|---|
| `metersPerUnit = 1`, `upAxis = "Z"` | One USD unit is one metre and Z is up, so the counter loads at true size |
| `def Xform` wrapping `def Mesh` | Transform hierarchy where each named part is addressable for data binding |
| `point3f[] points`, `xformOp:translate`, `xformOp:scale = (1, 1, 1)` | Geometry baked at true size with no live stretching |

Week view: [week-10](../../week-wise/week-10-openusd-and-generative-3d/lab-3-openusd-asset/)
