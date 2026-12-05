# Capstone: The Coffee-Shop Order-Counter Twin

**Maira Tanweer | Solo submission | North Loop Systems | 100 points | Presented Week 15**

## The one question

In the morning rush, if arrivals rise 30%, does the line grow long enough that customers walk away, and does opening a second register bring walk-aways back toward zero?

## Contents

| Path | Deliverable |
|---|---|
| [slides/Presentation_Deck.pdf](slides/Presentation_Deck.pdf) | 7-slide presentation deck |
| [video/Video_Presentation.mp4](video/Video_Presentation.mp4) | Recorded presentation |
| [anylogic-model/](anylogic-model/) | AnyLogic project archive |
| [usd-asset/](usd-asset/) | `.usda` scene file and Blender source |
| [responsible-ai/](responsible-ai/) | One-page Responsible AI and security document |

Repository link: https://github.com/215506300/ITAI-4371-Digital-Twins-Virtual-Sim

## 1. Five-tier architecture

| Tier | Component |
|---|---|
| Physical asset | Service counter and POS register (2.0 x 0.7 x 1.1 m), barista station, floor lane for the line |
| Sensing layer | POS order-start and order-complete timestamps, door beam for arrivals, overhead computer-vision counter for line length |
| Data pipeline | Events to a local broker, aggregated at the edge, forwarded over MQTT then HTTPS/TLS; OPC-UA from store controllers |
| Virtual model | AnyLogic discrete-event model (Source, Queue, Service, Sink) paired with the OpenUSD asset; pool size equals open registers |
| Control and feedback | A sustained line at or above the threshold raises a tablet alert to open the second register; the shift manager decides |

## 2. 3D spatial asset

`CoffeeCounter_01.usda` with `metersPerUnit = 1`, `upAxis = "Z"`, named parts such as `Counter_01_Cabinet` and `Register_02_Monitor`, and applied scale (1, 1, 1).

## 3. Simulation and fault injection

One variable changed: arrival rate up 30% (mean interarrival time from 3.0 to 2.3 min) with the register pool held at one.

| Metric | Baseline | Fault (+30% arrivals) |
|---|---|---|
| Register utilization (measured) | 82.7% | 99.6% (saturated) |
| Average line length | about 1.9 (below the threshold of 6) | 8.5 (well past 6) |
| Walk-aways per hour (derived) | about 1.5 (within the limit of about 2) | about 10 (over the limit) |

## 4. Verification and evaluation

Vector: accuracy. Three checks were run on the model.

| Check | Result |
|---|---|
| Conservation | Fault orderLine: 2,062 in equals 2,012 passed downstream plus 50 still waiting, so no entities were created or lost |
| Offered load | Baseline 20 / 24 = 0.833 predicted vs 0.827 measured; fault 26 / 24 = 1.09 above 1 predicts the 99.6% saturation |
| Little's Law | Baseline Lq = 0.33 x 5.5, about 1.9, reconciling the on-screen orderLine of 0 |

Validation against ground truth: pull one real morning of POS logs and confirm baseline utilization (82.7%) and mean time in system fall within plus or minus 10% of observed values using a trace-driven run.

Documented operating limits: one average service time hides drink-prep variability, arrivals are stationary within each window, queue length is a proxy for walk-aways, the second-register fix is argued rather than simulated, and the Personal Learning Edition caps run size.

## 5. Responsible AI and security

| Item | Summary |
|---|---|
| Data subjects | Customers (counted and timed), baristas (implicitly monitored), POS and loyalty records |
| Threat vector | Telemetry spoofing through a tampered people counter or injected POS feed |
| Safeguards | Mutual TLS with per-device keys over MQTT, rate-limiting and bounds-checking, edge counting that sends aggregates only, zero-trust segmentation |
| Principle | Privacy by design and a human-in-the-loop decision |

## 6. Production roadmap

Live POS and sensor feeds in place of estimates, per-item service distributions, mobile and pickup order channels, a multi-store network with demand forecasting and a staffing-cost model, continuous calibration with drift monitoring, and security, identity and access controls.

Optional extensions explored: NVIDIA Omniverse and Isaac Sim concept (see [Lab 5](../lab-5-world-models-and-security/)), Cosmos integration, and Unity import of the USD asset.

## Where each piece came from

| Capstone component | Source assignment |
|---|---|
| Target system and core question | [Twin Checkpoint](../twin-checkpoint-midterm/) |
| Architecture | Lab 1 method, applied to the cafe in the checkpoint |
| AnyLogic model | [Lab 4](../lab-4-job-shop-simulation/) and the checkpoint |
| 3D and USD asset | [Lab 2](../lab-2-build-and-render/) and [Lab 3](../lab-3-openusd-asset/) |
| Verification | Checkpoint and Week 12 |
| Responsible AI | [Weekly 3](../weekly-assignments/weekly-3-threat-and-privacy-note/) |

Week view: [week-15](../../week-wise/week-15-capstone/)
