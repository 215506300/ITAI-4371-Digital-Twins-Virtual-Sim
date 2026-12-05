# Lab 5: Make a New World, Then Check It

**Week 13 | 20 points | Path B: Isaac Sim video case study**

Paired with [Weekly 3](../weekly-assignments/weekly-3-threat-and-privacy-note/).

## Objective

Evaluate where generative and simulated world models succeed and fail under engineering constraints, then connect the findings to the capstone twin.

## Path chosen

Path B: analysis of two NVIDIA Isaac Sim digital twin videos, with three screenshots and timestamps.

| Capture | Simulated telemetry | Decision supported |
|---|---|---|
| 1. Fleet coordination | Robot position, heading and planned path | Fleet traffic control policy |
| 2. Sensor output | Semantic, depth, instance and bounding box channels | Perception model training and validation |
| 3. Synthetic data | Labeled frames with randomized lighting and viewpoint | Robust detection and counting model |

## Fidelity audit findings

| Check | Finding |
|---|---|
| Sensor field of view | Randomized camera grid produced near-black frames where a real sensor would be blind |
| Entity artifacts | Segmentation masks bled across thin railings and poles |

## Capstone connection

Heavy queue congestion in the morning rush is the edge case that most threatens accurate people counting. Synthetic data could stress the IR counter without collecting real customer data, provided a human geometric and sensor-fidelity gate approves each scene before it reaches production.

## Deliverables

| File | Description |
|---|---|
| [Tanweer_Maira_Lab5_PathB_Submission.docx](Tanweer_Maira_Lab5_PathB_Submission.docx) | Submitted document with the three captures |
| [submission.md](submission.md) | Plain-text version of the captures, prompt and synthesis |

Week view: [week-13](../../week-wise/week-13-world-models-and-security/lab-5-world-models-and-security/)
