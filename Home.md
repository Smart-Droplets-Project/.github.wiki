This is a public Wiki page dedicated to the [Smart Droplets project](https://smartdroplets.eu/). Here you can find all of the software components which were developed for the purpose of the project, along with additional documentation and examples. 

This GitHub Project & Wiki present a collection of software components developed for the purpose of the project, documentation, examples, and links to relevant resources used in the project.

# Table of Contents

1. Home
    1. [Project Goals](https://github.com/Smart-Droplets-Project/.github/wiki#1-project-goals)
    1. [Project Partners](https://github.com/Smart-Droplets-Project/.github/wiki#2-project-partners)
    1. [Architecture & Components](https://github.com/Smart-Droplets-Project/.github/wiki#3-architecture--components)
    1. [Interoperability & Vocabulary](https://github.com/Smart-Droplets-Project/.github/wiki#4-interoperability--vocabulary)
    1. [Useful Links](https://github.com/Smart-Droplets-Project/.github/wiki#5-useful-links)
1. [Smart Droplets Digital Platform Introduction](https://github.com/Smart-Droplets-Project/.github/wiki/2.-Smart-Droplets-Digital-Platform-introduction)
    1. [Architecture Overview](https://github.com/Smart-Droplets-Project/.github/wiki/2.-Smart-Droplets-Digital-Platform-introduction#architecture-overview)
    1. [Functional Components](https://github.com/Smart-Droplets-Project/.github/wiki/2.-Smart-Droplets-Digital-Platform-introduction#functional-components)
    1. [Interoperability](https://github.com/Smart-Droplets-Project/.github/wiki/2.-Smart-Droplets-Digital-Platform-introduction#interoperability)
1. [Domain Model](https://github.com/Smart-Droplets-Project/.github/wiki/3.-Domain-Model)
    1. [NGSI-LD Data Structure & APIs](https://github.com/Smart-Droplets-Project/.github/wiki/3.-Domain-Model#ngsi-ld-data-structure--apis)
    1. [Smart Data Models](https://github.com/Smart-Droplets-Project/.github/wiki/3.-Domain-Model#smart-data-models)
    1. [Smart Droplets Domain Model Overview](https://github.com/Smart-Droplets-Project/.github/wiki/3.-Domain-Model#smart-droplets-domain-model-overview)
    1. [Field System Integrations](https://github.com/Smart-Droplets-Project/.github/wiki/3.-Domain-Model#field-system-integrations)
        1. [Autonomous Tractors](https://github.com/Smart-Droplets-Project/.github/wiki/3.-Domain-Model#autonomous-tractors)
1. [Smart Droplets Data Management Platform](https://github.com/Smart-Droplets-Project/.github/wiki/4.-Smart-Droplets-Data-Management-Platform)
1. [Digital Twin Framework](https://github.com/Smart-Droplets-Project/.github/wiki/5.-Digital-Twin-framework)
1. [Autonomous Retrofitted Tractors](https://github.com/Smart-Droplets-Project/.github/wiki/6.-Autonomous-Retrofitted-Tractors)

# 1. Project Goals

Smart Droplets aims to leverage contemporary techniques and technologies in AI, ML, Big Data, Digital Twins, and Robotics in order to advance hardware and software capabilities during chemical application, the goal being to meet sustainability goals set by the EU. 

# 2. Project Partners

All of the partners involved in the Smart Droplets project are listed on the [Smart Droplets website](https://smartdroplets.eu/meet-our-partners-3/).


# 3. Architecture & Components

Smart Droplets seamlessly fuses both physical and software components in order to achieve its goals of optimizing chemical use during agricultural operations. In general, robotic components include retrofit tractors and sprayers, while intelligent components such as Digital Twins and the Data Management Platform represent the software components of the system. 

Smart systems which are in use in agriculture generate large amount of data. Smart Droplets focuses on the management of __heterogeneous data streams__ (field data, legacy data, third party weather data...) and their high performance processing. Additionally, the Data Management Platform solves the problem of interoperability between various subsystems by serving as an interoperability hub through the use of ontologies/vocabularies, and by providing data adapters to these systems. The image below represents a high level architecture overview of the involved systems.

![Smart Droplets Architecture](https://drive.google.com/uc?id=1iZGs1vLDYWrLsc7A23JYnEJgr6-DyvVe)

SD includes components in both the edge and the cloud, with data pipelines set up between them, from which the following functional components can be defined:

* Data Connectors - They integrate heterogeneous data streams in both the upstream and downstream directions. This layer introduces interoperability between SD and third party systems.

* Data Warehouse - A set of databased used to store information relevant to digital twins. 

* Digital Twins & AI - Digital Twin framework used for AI predictions and simulations in the cloud. 

* Security & Data Protection - Authentication and access control.

* SD Dashboard - A Web-based dashboard used for data visualisation and management.

This Wiki is structured in such a way to cover the key technical functional components, accompanied by examples and additional utility and setup scripts. 

# 4. Interoperability & Vocabulary

The Data Management Platform of the SD project represents the core interoperability component of the system. It is concerned with storage and seamless communication of data between collaborating edge and cloud systems. It does so by acting as an interoperability hub for these systems, defining and enforcing a __standardized communication protocol__ and __vocabulary__. 

A key component of the Data Management Platform is the [Orion Context Broker](https://github.com/telefonicaid/fiware-orion), maintained by the [FIWARE organization](https://www.fiware.org/). The CB is used for management of contextual data, and is compliant with the [NGSI-LD](https://fiware-datamodels.readthedocs.io/en/stable/ngsi-ld_howto/) API and information model. All components of the SD system wishing to communicate contextual agricultural data can do so in a standardized way through the CB, formatting the data according to the NGSI-LD standard. 

A shared vocabulary based on [Smart Data Models](https://smartdatamodels.org/), maintained as well by the FIWARE organization, is introduced to the SD system in order to facilitate the seamless communication of contextual data. The various edge and cloud systems map their internal data representations to the vocabulary defined in the SD project, following which the data is formatted according to the NGSI-LD standard and communicated with the CB. This mapping and formatting of data prior to communication is done by Data Connectors for each subsystem.

![Edge Component Data Mapping](https://drive.google.com/uc?id=1tqRaDHt-mqk7P8Xw6UmA9L1WFq2VXVAt)

You can find detailed explanations and examples in the section in the [context broker examples repository](https://github.com/Smart-Droplets-Project/contextBrokerExamples) of the Smart Droplets project.

The SD system handles entities from multiple different domains. Consequently, multiple Smart Data Model vocabularies are in use: [agricultural](https://github.com/smart-data-models/SmartAgrifood), [smart sensing](https://github.com/smart-data-models/Smart-Sensoring), and [smart robotics](https://github.com/smart-data-models/SmartRobotics). A vast majority of these entities are already defined in the Smart Data Models vocabulary. The mapping is listed in the table below.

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

You can find more on the topic on the [Domain Model page](https://github.com/Smart-Droplets-Project/.github/wiki/Domain-Model).

# 5. Useful Links

[Smart Droplets website](https://smartdroplets.eu/)

[Smart Droplets on X](https://twitter.com/SmartDroplets)

[Smart Droplets on Facebook](https://www.facebook.com/SmartDroplets/)

[Smart Droplets on LinkedIn](https://www.linkedin.com/showcase/83491885)

[Smart Droplets on YouTube](https://www.youtube.com/channel/UC4el1fcol5HBhXLvMfAWdvA)

[Smart Droplets on SlideShare](https://www.slideshare.net/SmartDroplets)

# 6. Acknowledgments

The Smart Droplets project has received funding from the European Union's Horizon research and innovation programme under grant agreement No. 101070496.

![Cofunded by the EU](img/eu-cofunded.png)