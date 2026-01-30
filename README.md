# Research: Heterogeneous Edge-AI Drone Swarm (IEEE ICCECE '26)

**Paper ID:** 568
**Status:** Accepted for Publication  ![Scout   Mule](https://github.com/user-attachments/assets/ef93ec62-20d2-4755-a21c-9ab10c62172f)

**Hardware:** Custom Quadcopter (Scout) + Hexacopter (Delivery)
**Controller:** Pixhawk 6c (PX4 Autopilot v1.14)
**Compute:** NVIDIA Jetson Orin Nano (Ubuntu 20.04, JetPack 5.1)

## Abstract
This repository contains the system architecture and configuration for a dual-drone swarm capable of autonomous BVLOS logistics. The system integrates edge-based human detection (YOLOv8) with a master-slave control loop over 4G LTE.

## System Architecture

### 1. Avionics & Control
- **Flight Controller:** Pixhawk 6c running PX4.
- **Offboard Control:** MAVLink stream via serial (TELEM1) to Jetson Orin.
- **Telemetry:** 4G LTE Modem (Quectel) utilizing Cloudflare Zero Trust for secure, low-latency tunneling (~150ms).

### 2. Perception Stack (Jetson Orin)
- **Model:** YOLOv8n (Quantized for TensorRT).
- **Input:** 4K CSI Camera (IMX219).
- **Logic:** Custom Python script triggers `MAV_CMD_DO_REPOSITION` upon detection confidence > 0.85.

### 3. Swarm Coordination
- **Protocol:** ROS 2 Humble.
- **Architecture:** The Scout unit identifies targets and relays GPS coordinates to the Delivery unit via a centralized GCS bridge.

## Performance Metrics
- **Inference Speed:** ~32 FPS on Orin Nano.
- **Link Range:** Global (via 4G), tested stable at 5km+.
- **Detection Accuracy:** 91% mAP at 30m altitude.

## Citation
*Paper titled "Design and Implementation of a Heterogeneous Edge-AI Drone Swarm for Autonomous Logistics" accepted at IEEE ICCECE 2026.*
