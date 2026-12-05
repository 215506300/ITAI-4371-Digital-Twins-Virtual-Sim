# Twin Checkpoint (Midterm Project)

**Week 12 | 100 points | 20% of course grade**

## What it is

The first full operational digital twin of the capstone system: a behavioral AnyLogic model, a 3D OpenUSD asset and a six-section design document.

## Part 1: AnyLogic behavioral model and fault test

Process flow: Source (customer arrivals) to Queue (order line) to Service with a `registers` ResourcePool to Sink (served exit), plus a walk-away exit.

| Item | Value |
|---|---|
| Perturbed parameter | Source interarrival time, raised 30% in rate (about every 3.0 min to about every 2.3 min) |
| Held constant | Register ResourcePool at 1 |
| Hypothesis | Utilization climbs toward saturation, line length and time in system rise sharply, and the line spends much more time at or above the walk-away threshold of 6 |

| Metric | Baseline | Fault (+30% arrivals) |
|---|---|---|
| Register utilization (measured) | 82.7% | 99.6% |
| Average line length | about 1.9 (below the threshold of 6) | 8.5 (well past 6) |
| Mean time in system | about 8 min | about 24 min |
| Walk-aways per hour (derived) | about 1.5 | about 10 |

Root cause: the surged arrival rate (about 26 per hour) exceeds the single register's service capacity (about 24 per hour). The bottleneck is the single register, and opening a second register adds a parallel server as the modeled fix.

![Baseline](screenshots/ScreenshotA_Baseline_util82.png)

![Fault](screenshots/ScreenshotB_Fault_util99.png)

## Part 2: 3D spatial asset

`usd-asset/CoffeeCounter_01.usda` is the Lab 3 export: a 2.0 x 0.7 x 1.1 m counter and register with `Thing_Number_Part` names and applied scale. Details in [lab-3](../lab-3-openusd-asset/).

## Part 3: Design document

[Tanweer_Maira_TwinCheckpoint_DesignDocument.docx](Tanweer_Maira_TwinCheckpoint_DesignDocument.docx) covers six sections:

1. Target physical system and core inquiry
2. Five-tier architecture specification
3. Abstractions and simplifications
4. Empirical fault injection analysis
5. Model verification and evaluation (vector: accuracy, trace-driven run against one real morning of POS logs, tolerance of plus or minus 10%)
6. Responsible AI and cyber-physical security

## Contents

| Path | Description |
|---|---|
| [Tanweer_Maira_TwinCheckpoint_DesignDocument.docx](Tanweer_Maira_TwinCheckpoint_DesignDocument.docx) | Design document |
| [anylogic-model/CoffeeShopTwinModel.zip](anylogic-model/CoffeeShopTwinModel.zip) | AnyLogic project archive |
| [usd-asset/CoffeeCounter_01.usda](usd-asset/CoffeeCounter_01.usda) | OpenUSD asset |
| [screenshots/](screenshots/) | Telemetry screenshots A (baseline) and B (fault) |

Week view: [week-12](../../week-wise/week-12-twin-checkpoint/)
