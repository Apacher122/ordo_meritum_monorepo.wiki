Ordo Meritum is designed with a service-oriented architecture that consists of several key components that work together to deliver its features.

# Architecture Diagram

![alt text](https://github.com/Apacher122/ordo_meritum_monorepo/blob/main/previews/pages/diagram.png "Architecture Diagram")

# Core Components

* ```Electron Frontend```: A desktop app built using Electron and React. This is the primary user interface for the platform.
* ```Go Server```: The monolithic backend service written in **Go** (soon to be split into full microservices). This mainly handles the core business logic, authentication, encryption/decryption, user data management, database interactions, and communications with other services.
* ```Documents Service```: A microservice written in TypeScript that is responsible for handling the generation and processing of documents from LaTeX to PDF.
* ```Kafka```: The nervous system of the system that enables asynchronous communication between my Go server and Documents Service. This decouples my services and allows for a more scalable and resilient architecture as I continue to break apart my monolith.
* ```Zookeeper```: A centralized service that maintains config information, provides distributed synchronization, and provides group services for the Kafka cluster.
