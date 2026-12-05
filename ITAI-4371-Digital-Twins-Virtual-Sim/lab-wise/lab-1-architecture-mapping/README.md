# Lab 1: Industrial Digital Twin Architecture Mapping

**Week 8 | 20 points | Tool: draw.io**

## Objective

Design the end-to-end architecture of a digital twin with five subsystems, label every data flow with its payload and rate, close the feedback loop to the physical asset, and tag every compute block as [Edge], [On-Prem] or [Cloud].

## System modeled

Raw water intake pump station P-101 at a municipal water treatment plant. This was the system chosen for Week 8 and is separate from the coffee-shop capstone twin built later in the term.

## The five pillars

| Pillar | Real components named in the diagram |
|---|---|
| 1. Physical asset | Raw Water Intake Pump P-101 (250 hp vertical turbine), Allen-Bradley PowerFlex 755 VFD, discharge valve FV-101, standby pump P-102 |
| 2. Sensor and ingestion | E+H Promag W 400 flow meter, Rosemount 3051 pressure transmitters, Wilcoxon 786A accelerometers, Pt100 RTDs, Hach TU5300 sc turbidimeter, Rockwell ControlLogix 5580 PLC |
| 3. Pipeline and transport | Siemens SIMATIC IOT2050 edge gateway (OPC UA to MQTT Sparkplug B), Eclipse Mosquitto broker (TLS 1.3), AVEVA PI Server historian, Azure IoT Hub |
| 4. Virtual model | Isolation Forest anomaly model, Extended Kalman Filter state estimator, EPANET 2.2 hydraulic model, Azure Digital Twins |
| 5. Feedback and actuation | Human-in-the-loop Ignition SCADA alarm, closed-loop energy optimizer writing a speed setpoint every 15 minutes, hard-wired safety layer in the PLC |

## Deliverables

| File | Description |
|---|---|
| [Tanweer_Maira_DigitalTwin_Architecture.png](Tanweer_Maira_DigitalTwin_Architecture.png) | Exported architecture diagram |
| [submission.md](submission.md) | Technical brief answering the three prompts |

## Diagram

![Lab 1 architecture diagram](Tanweer_Maira_DigitalTwin_Architecture.png)

## Key design decision

The optimizer and the OPC UA write stay on-premises. A cloud setpoint would have to cross the plant DMZ, so cloud services only receive 1-minute aggregates while all safety trips remain hard-wired in the PLC and the twin cannot override them.

Week view: [week-08](../../week-wise/week-08-twin-architecture-and-coupling/lab-1-architecture-mapping/)
