# Lab 1 Technical Brief

Physical asset and mission: I am modeling the raw water intake pump station of a municipal water treatment plant, centered on vertical turbine pump P-101 and its PowerFlex 755 drive. The twin has two goals: catch bearing and impeller wear before an unplanned pump failure cuts off raw water supply, and lower pumping energy by running P-101 at the slowest speed that still meets plant demand.

Coupling complexity: The hardest interface is the virtual-to-physical feedback path. Telemetry is light by comparison: about 42 tags at 1 Hz, with vibration waveforms reduced to RMS at the edge. Commands are harder. A setpoint from a cloud model would have to cross the plant DMZ, so I kept the optimizer and the OPC UA write on-premises, limited updates to every 15 minutes, and left all safety trips hard-wired in the PLC.

Operator impact: A static SCADA screen shows current values and alarms only when a fixed limit is crossed. The twin estimates values operators cannot measure directly, like pump efficiency and wear, runs what-if scenarios on river level and demand, and gives early warning with a recommended action, so maintenance can be planned instead of reacting to a trip.
