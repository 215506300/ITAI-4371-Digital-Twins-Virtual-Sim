# ITAI 4371: Digital Twins and Virtual Simulation in AI

**Student:** Maira Tanweer
**Course:** ITAI 4371, Fall 2026, Houston City College
**Capstone:** The Coffee-Shop Order-Counter Twin (North Loop Systems)
**Repository:** https://github.com/215506300/ITAI-4371-Digital-Twins-Virtual-Sim

This repository is the full portfolio for the course: every lab, weekly assignment, the midterm Twin Checkpoint and the final capstone. It is organized two ways so you can browse by whichever view you prefer. Both views point to the same work, and each file lives in exactly one place.

## Two ways to browse

| Folder | Organized by | Start here if you want |
|---|---|---|
| [`lab-wise/`](lab-wise/) | Assignment (Lab 1 to Lab 5, weeklies, checkpoint, capstone) | The actual files, screenshots, models and write-ups for one assignment |
| [`week-wise/`](week-wise/) | Course week (Week 8 to Week 15) | A chronological view of what was done each week, with links into `lab-wise/` |

## The capstone in one paragraph

An operational digital twin of a single cafe order counter and the line in front of it. The twin asks one question: in the morning rush, if arrivals rise 30%, does the line grow long enough that customers walk away, and does opening a second register bring walk-aways back toward zero? It combines an AnyLogic discrete-event model, an OpenUSD (.usda) 3D asset built in Blender at real metric scale, a five-tier data architecture and a responsible AI and security note.

## Headline result

| Metric | Baseline | Fault (+30% arrivals) |
|---|---|---|
| Register utilization | 82.7% | 99.6% (saturated) |
| Average line length | about 1.9 | 8.5 |
| Walk-aways per hour | about 1.5 | about 10 |

## Course progression

| Week | Work | Lab-wise folder |
|---|---|---|
| 8 | Lab 1 architecture mapping, Weekly 1 model vs shadow vs twin | [lab-1](lab-wise/lab-1-architecture-mapping/), [weekly-1](lab-wise/weekly-assignments/weekly-1-model-shadow-twin/) |
| 9 | Lab 2 build and render the capstone space | [lab-2](lab-wise/lab-2-build-and-render/) |
| 10 | Lab 3 OpenUSD asset, Weekly 2 generated 3D models | [lab-3](lab-wise/lab-3-openusd-asset/), [weekly-2](lab-wise/weekly-assignments/weekly-2-generated-3d-models/) |
| 11 | Lab 4 Job Shop discrete-event simulation | [lab-4](lab-wise/lab-4-job-shop-simulation/) |
| 12 | Twin Checkpoint (midterm) | [twin-checkpoint-midterm](lab-wise/twin-checkpoint-midterm/) |
| 13 | Lab 5 world models and security, Weekly 3 threat and privacy note | [lab-5](lab-wise/lab-5-world-models-and-security/), [weekly-3](lab-wise/weekly-assignments/weekly-3-threat-and-privacy-note/) |
| 14 | Thanksgiving break, presentation rehearsal | [week-14](week-wise/week-14-thanksgiving-break/) |
| 15 | Capstone presentation and artifact archive | [capstone](lab-wise/capstone/) |

## Tools used

Blender 5.2 (modeling and rendering), OpenUSD ASCII (.usda), AnyLogic Personal Learning Edition (discrete-event simulation), draw.io (architecture diagrams), VS Code (schema inspection).

## Repository layout

```
ITAI-4371-Digital-Twins-Virtual-Sim/
  README.md
  lab-wise/
    README.md
    lab-1-architecture-mapping/
    lab-2-build-and-render/
    lab-3-openusd-asset/
    lab-4-job-shop-simulation/
    twin-checkpoint-midterm/
    lab-5-world-models-and-security/
    weekly-assignments/
      weekly-1-model-shadow-twin/
      weekly-2-generated-3d-models/
      weekly-3-threat-and-privacy-note/
    capstone/
  week-wise/
    README.md
    week-08-twin-architecture-and-coupling/
    week-09-spatial-build-and-render/
    week-10-openusd-and-generative-3d/
    week-11-discrete-event-simulation/
    week-12-twin-checkpoint/
    week-13-world-models-and-security/
    week-14-thanksgiving-break/
    week-15-capstone/
```
