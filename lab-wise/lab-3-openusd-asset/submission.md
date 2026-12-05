# Lab 3 Submission

Capstone: Coffee Shop Order Counter and POS Register (North Loop Systems)

Asset: The service counter and its POS register, the Service node of the queue twin and the single component the core walk-away question depends on. Built in Blender 5.2 from primitive bounding volumes at real metric dimensions (2.0 m long x 0.7 m deep x 1.1 m high). All transforms applied so every part reads scale (1.0, 1.0, 1.0). Named with Thing_Number_Part syntax: Counter_01_Cabinet, Counter_01_Countertop, Counter_01_KickPlate, Register_02_Base, Register_02_Stand, Register_02_Monitor, Register_02_CardReader. Exported to OpenUSD ASCII as CoffeeCounter_01.usda.

## OpenUSD Schema Observations

**Observation 1 - metersPerUnit / upAxis:** I identified metersPerUnit = 1 and upAxis = "Z" in the stage header. This defines the real-world unit of the scene (one USD unit equals one metre) and declares Z as the vertical axis, so the 2.0 x 0.7 x 1.1 m counter loads at true scale with its height running up the Z axis in any USD-aware engine, instead of being read as centimetres or Y-up.

**Observation 2 - def Xform / def Mesh:** I identified def Xform "Register_02" wrapping def Xform "Register_02_Monitor", which in turn wraps def Mesh "Register_02_Monitor_mesh". This defines the transform hierarchy: each Xform is a positionable node (the Thing group and each part), while the Mesh is the actual geometry prim nested inside it. The whole register moves as one unit while every named sub-part stays addressable, which is the structure a digital twin needs to attach data to a specific component.

**Observation 3 - point3f[] points / xformOp:translate / xformOp:scale:** I identified point3f[] points, double3 xformOp:translate, and float3 xformOp:scale = (1, 1, 1). points lists the mesh corner vertices in metres, translate places the part on the stage, and the scale reading (1, 1, 1) confirms the applied scale (Ctrl+A). This shows the geometry is baked at true size rather than stretched by a live transform, so downstream physics and USD stage translations stay correct.

## Technical Abstract

This asset is the service counter and its POS register, the Service node of the coffee-shop queue twin. It is the single component the core question depends on: how long each customer occupies the register sets the service time that drives line length and walk-aways. Modelled at 2.0 x 0.7 x 1.1 m with scale applied to (1, 1, 1), it exports cleanly to OpenUSD so the geometry can later carry live data. In an operational twin the register maps to the POS system, where each transaction's start and end timestamps would feed the measured service time, replacing the single average used in Lab 4. A people counter at the counter edge would validate arrivals, and the Register_02_Monitor could surface live queue state. The main operational gaps are variable drink-prep time hidden behind one average, barista fatigue across the rush, and card-reader latency, all left out here but flagged for higher fidelity.
