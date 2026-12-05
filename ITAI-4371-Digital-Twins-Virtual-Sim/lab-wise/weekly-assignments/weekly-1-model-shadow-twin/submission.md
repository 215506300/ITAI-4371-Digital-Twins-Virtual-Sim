# Weekly 1 Submission: Model, Shadow, or Twin?

## Scenario A:

- **Classification:** Digital Model
- **Data Coupling Flow:** Nothing moves automatically in either direction, because the emergency department has not been built yet, so there is no physical asset to stream data from or send commands to. Architects and analysts enter floor plans, patient arrival rates and staffing assumptions by hand, and any design change only reaches the real building later through revised construction drawings. The coupling is manual in both directions.
- **Workforce Role:** A healthcare facility planner, working with the ED nurse manager, uses the simulation to test bed layouts and triage corridor flow before construction. This lets the team fix bottlenecks, such as long walking distances to imaging, on screen instead of paying for costly renovations after opening.

## Scenario B:

- **Classification:** Digital Shadow
- **Data Coupling Flow:** Temperature and humidity readings flow upstream automatically every 60 seconds from the warehouse sensors to the cloud SCADA dashboard, so the virtual view stays current without anyone entering data. The downstream path is manual: crossing 4°C only triggers an SMS, and a person has to go to the unit, inspect the condenser coils and move the damper by hand. Because the loop closes through a human, it is a shadow, not a twin.
- **Workforce Role:** The on-call refrigeration (HVAC-R) technician gets a specific alert instead of relying on scheduled walk-through checks, so they respond only when a problem is developing. The pharmacy quality assurance team also gets a continuous temperature record for cold-chain compliance, though product is still at risk during the technician's travel time.

## Scenario C:

- **Classification:** Digital Twin
- **Data Coupling Flow:** Joint encoder positions and force-torque readings stream upstream at high frequency to the physics simulation on the edge server, which keeps a live virtual state of the arm and workpiece. When the model predicts a slip, it sends a velocity-damping command straight back downstream to the robot's motion controller in real time, with no operator approval in between. Both directions are automated, so the loop is fully closed.
- **Workforce Role:** A robotics and controls engineer on the stamping line sets the slip thresholds and reviews logged interventions instead of reacting to dropped parts and line stoppages. Their work shifts from troubleshooting failures after they happen to tuning the model and the motion profiles that prevent them.
