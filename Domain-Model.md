A domain model defines the conceptual entities and the problem domain, which in Smart Droplets is Agriculture. This page summarizes key entities represented in the platform, their common representation and communication pathways through the system.

# NGSI-LD

[Next Generation Service Interface – Linked Data (NGSI-LD)](http://ngsi-ld-tutorials.readthedocs.io/en/latest/) enables syntactic interoperability between SD systems. NGSI-LD is both a standardized data model and an interface specification designed for managing and exchanging structured contextual data, developed and managed by the [FIWARE organization](https://www.fiware.org/).

# Data Management Platform APIs

# Smart Data Models

# Smart Droplets Domain Model Overview

# Field System Integrations

## Autonomous Tractors

The autonomous tractors handle movement operation on the field. Movement commands are supplied by the cloud intelligence components and consist of navigation instruction in the form of lines defined through coordinates. These lines define a broad task which should be accomplished by the autonomous field system, while on-board components handle fine tasks like object detection and avoidance.  

The input and output variables of the system are listed below.

| __Variable Name__ | __Variable Type__ | __Direction__ | __Description__ | __Smart Data Model__ |
| -------- | ------- | ------- | ------- | ------- |
| tractor_gnss | Floats | Output | Latitude, longitude, heading computed by SLAM stack | [State Message](https://smartdatamodels.org/dataModel.AutonomousMobileRobot/StateMessage) |
| tractor_map_coordinates | Floats | Output  | x,y coordinates of the system in map computed by SLAM stack | [State Message](https://smartdatamodels.org/dataModel.AutonomousMobileRobot/StateMessage) |
| mission_statistics | Number | Output  | Data statistics on mission acomplished | N/A (To Be Defined) |
| sensors_info | Strings | Output | Data on sensors on-board | [Device](https://smartdatamodels.org/dataModel.Device/Device) |
| mission_path | Array[(Float, Float)] | Output  | Path of the mission to be followed | [Command Message](https://smartdatamodels.org/dataModel.AutonomousMobileRobot/CommandMessage) |
| task_ab_lines | Array[(Float, Float)] | Input| Pairs of lat/long coordinates for each of the lines to be navegated through | [Command Message](https://smartdatamodels.org/dataModel.AutonomousMobileRobot/CommandMessage) |
