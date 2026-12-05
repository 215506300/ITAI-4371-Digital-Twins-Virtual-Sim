# Lab 4: Make the Job Shop Move

**Week 11 | 20 points | Tool: AnyLogic Personal Learning Edition**

## Objective

Build Phases 1 and 2 of the AnyLogic Job Shop tutorial (core process flow and forklift resource pool), capture baseline telemetry, then run a single-variable what-if stress test.

## Model

Process flow: `sourcePallets` to `storeRawMaterial` to `rawMaterialInStorage` to `retrieveRawMaterial` to `sink`, with a `forklifts` ResourcePool moving pallets between the receiving dock, the storage racking (2 shelves x 13 bays) and forklift parking.

## Experiment

| Item | Value |
|---|---|
| Perturbed parameter | `forklifts` ResourcePool Capacity |
| Baseline | 5 forklifts |
| Stress test | 1 forklift |
| Hypothesis | Utilization rises toward saturation and the spare-capacity buffer disappears |

## Results

| Metric | Baseline (5 forklifts) | Stress (1 forklift) |
|---|---|---|
| Forklift utilization | 0.247 (about 25%) | 0.902 (about 90%) |
| Idle units | 5 | 1 |
| Request queue | empty | empty |

The hypothesis was supported: a 3.6x rise in utilization. The twin supports keeping 2 to 3 forklifts as a staffing and capital buffer.

## Deliverables

| File | Description |
|---|---|
| [screenshots/Screenshot1_Baseline_5forklifts.png](screenshots/Screenshot1_Baseline_5forklifts.png) | Baseline run with the forklifts inspector open |
| [screenshots/Screenshot2_StressTest_1forklift.png](screenshots/Screenshot2_StressTest_1forklift.png) | Stress test run with the forklifts inspector open |
| [submission.md](submission.md) | Hypothesis, results and digital twin decision write-up |

## Baseline

![Baseline](screenshots/Screenshot1_Baseline_5forklifts.png)

## Stress test

![Stress test](screenshots/Screenshot2_StressTest_1forklift.png)

## Note

The Job Shop `.alp` project file is not stored in this folder. The AnyLogic model that grew out of this lab is in [twin-checkpoint-midterm](../twin-checkpoint-midterm/anylogic-model/) and [capstone](../capstone/anylogic-model/).

Week view: [week-11](../../week-wise/week-11-discrete-event-simulation/lab-4-job-shop-simulation/)
