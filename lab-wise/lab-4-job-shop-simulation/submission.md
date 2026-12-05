# Lab 4 Submission

Model: AnyLogic Job Shop, Phases 1 and 2. Stress test: forklift pool Capacity reduced from 5 to 1.

## Hypothesis and parameter change

I changed exactly one parameter, the forklift pool Capacity, reducing it from 5 to 1. Before running, I hypothesized that if the fleet is cut to a single forklift, then utilization will rise sharply toward saturation (near 100%) and the system will lose its spare-capacity buffer, because the same pallet workload must now be carried by one unit instead of five.

## Empirical results

The hypothesis was supported. Forklift utilization rose from 0.247 (about 25%) at baseline to 0.902 (about 90%) in the single-forklift run, a 3.6x increase that confirms near-saturation. At baseline all five units sat mostly idle with an empty request queue; with one forklift the unit runs almost continuously, leaving little headroom.

## Digital twin decision

The result shows one forklift can carry the average load but with no resilience margin. At 90% utilization, a single breakdown or a modest arrival surge would immediately back up pallet handling, so the twin supports retaining 2 to 3 forklifts as a staffing and capital buffer rather than cutting the fleet to save cost.
