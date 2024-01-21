A domain model defines the conceptual entities and the problem domain, which in Smart Droplets is Agriculture. This page summarizes key entities represented in the platform, their common representation and communication pathways through the system.

# NGSI-LD Data Structure & APIs

[Next Generation Service Interface – Linked Data (NGSI-LD)](http://ngsi-ld-tutorials.readthedocs.io/en/latest/) enables syntactic interoperability between SD systems. NGSI-LD is both a standardized data model and an interface specification designed for managing and exchanging structured contextual data, developed and managed by the [FIWARE organization](https://www.fiware.org/).

# Smart Data Models

Some general smart data models from agriculture and robotics incorporated into the SD platform are listed in the table below.

| __Smart Droplets Entity__ | __Smart Data Model Equivalent__|
| -------- | ------- |
| Farm | [AgriFarm](https://smartdatamodels.org/dataModel.Agrifood/AgriFarm)    |
| Field | [AgriParcel](https://smartdatamodels.org/dataModel.Agrifood/AgriParcel)     |
| Crop | [AgriCrop](https://smartdatamodels.org/dataModel.Agrifood/AgriCrop)    |
| Pest | [AgriPest](https://smartdatamodels.org/dataModel.Agrifood/AgriPest)    |
| Weed | N/A (To Be Extended)    |
| Pesticide Application | [AgriParcelOperation](https://smartdatamodels.org/dataModel.Agrifood/AgriParcelOperation)    |
| Irrigation Event | [AgriParcelOperation](https://smartdatamodels.org/dataModel.Agrifood/AgriParcelOperation)    |
| Fertilization | [AgriParcelOperation](https://smartdatamodels.org/dataModel.Agrifood/AgriParcelOperation)    |
| Sowing / Harvest | [AgriParcelOperation](https://smartdatamodels.org/dataModel.Agrifood/AgriParcelOperation)    |
| Sensor Reading | [DeviceMeasurement](https://smartdatamodels.org/dataModel.Device/DeviceMeasurement)    |
| Autonomous Tractor | [Vehicle](https://smartdatamodels.org/dataModel.Transportation/Vehicle)    |
| Autonomous Tractor Movement Commands | [CommandMessage](https://smartdatamodels.org/dataModel.AutonomousMobileRobot/CommandMessage)    |
| Autonomous Robot State | [StateMessage](https://smartdatamodels.org/dataModel.AutonomousMobileRobot/StateMessage)    |

# Smart Droplets Domain Model Overview

The SD domain model covers numerous entities. These entities and their relationships are described by the class diagram below. Most of them are covered by the vocabulary set in place by the Smart Data Models covering agrifood, robotics, sensing, etc.

![Smart Droplets Class Diagram](https://drive.google.com/uc?id=1EawygtElsJoWv9Se4E2sLanEbYgtNkWe)


# Field System Integrations

The Smart Droplets platform consists of multiple field systems, all covering specific areas of interest like navigation, precision spraying, and intelligent decision making. Each of the field systems defines a unique interface with specific data flows in both upstream and downstream. Data in both direction flows through the main interoperability component &ndash; the Orion Context Broker. A detailed description of this component can be found on the wiki page describing the [Data Management Platform](https://github.com/Smart-Droplets-Project/.github/wiki/Smart-Droplets-Data-Management-Platform).

Below is a list of all field systems with their I/O mappings, along with general information on each of them. Specifics for each of the field systems can be found on their dedicated project wiki page.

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
