# Weekly 1: Model, Shadow, or Twin?

**Week 8 | 10 points**

## Concept

What separates a model, a shadow and a twin is data coupling, not 3D fidelity.

| Type | Physical to virtual | Virtual to physical |
|---|---|---|
| Digital model | Manual | Manual |
| Digital shadow | Automated | Manual (human in the loop) |
| Digital twin | Automated | Automated |

## Classifications

| Scenario | Classification | Deciding factor |
|---|---|---|
| A. Emergency department spatial simulation | Digital Model | The building does not exist yet, so nothing flows in either direction |
| B. Cold-storage logistics telemetry | Digital Shadow | Sensors stream automatically but a person must act on the SMS alert |
| C. Autonomous articulated manipulator | Digital Twin | Slip prediction triggers an automatic velocity-damping command in real time |

Rule of thumb: if a human has to walk over and turn a wrench, it is a shadow, not a twin.

Full write-up: [submission.md](submission.md)

Week view: [week-08](../../../week-wise/week-08-twin-architecture-and-coupling/weekly-1-model-shadow-twin/)
