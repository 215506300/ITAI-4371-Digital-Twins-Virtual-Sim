# Lab 5 (Path B): Industrial Simulation Analysis

Source videos: "Amazon Robotics Warehouse Digital Twins with NVIDIA Isaac Sim" and "Industrial Digital Twins for Simulating Robot Fleets" (NVIDIA).

## Capture 1. Fleet coordination and path planning

Simulated telemetry: each robot's position, heading, and planned path across the shared warehouse floor, shown as the green and red route lines.

Decision or policy supported: the fleet traffic-control policy that routes many AMRs at once and resolves conflicts so they do not collide or deadlock.

## Capture 2. Simulated sensor output

Simulated telemetry: a virtual camera and depth sensor producing four synchronized ground-truth channels: semantic segmentation, distance-to-image-plane (depth), instance segmentation, and 2D bounding boxes.

Decision or policy supported: training and validating the perception model that detects and classifies objects, because every pixel already carries a known correct label.

## Capture 3. Synthetic training data generation

Simulated telemetry: thousands of auto-generated, labeled camera frames with randomized lighting, viewpoint, and robot placement (domain randomization), produced without any real-world capture.

Decision or policy supported: training a robust detection or counting model that generalizes across lighting and angles it has never physically seen.

## Synthetic perturbation prompt for the capstone

"A coffee shop order counter with register and POS monitor, customers waiting in a single queue. Heavy pedestrian congestion with a long queue backing up past the counter. Preserve geometric boundaries and equipment placement."

## Synthesis

This Path B review of NVIDIA Isaac Sim and Omniverse warehouse twins maps directly onto the coffee-shop queue twin. The edge case that matters is heavy queue congestion during the morning rush, the one condition that breaks accurate people counting and therefore the walk-away estimate. The case studies show how a simulator generates labeled camera, depth, and segmentation data and randomizes lighting and viewpoint across thousands of frames, which is exactly how an IR-counter perception model could be trained and stressed without collecting real customers or risking their privacy. The simulated scenes were not flawless: the randomized camera grid produced near-black, over-dark frames where a real sensor would be blind, and segmentation masks bled across thin railings and poles, blurring object boundaries. Those are the failures a counting model must survive. Before any synthetic scene trains a production counter, a human geometric and sensor-fidelity gate must verify scale, lighting realism, and clean instance boundaries.
