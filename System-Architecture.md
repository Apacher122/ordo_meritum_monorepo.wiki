Ordo Meritum is designed with a service-oriented architecture that consists of several key components that work together to deliver its features.

# Architecture Diagram

![alt text](https://github.com/Apacher122/ordo_meritum_monorepo/blob/main/previews/pages/diagram.png "Architecture Diagram")

# Core Components

* ```Electron Frontend```: A desktop app built using Electron and React. This is the primary user interface for the platform.
* ```Go Server```: The monolithic backend service written in **Go** (soon to be split into full microservices). This mainly handles the core business logic, authentication, encryption/decryption, user data management, database interactions, and communications with other services. It integrates with various LLM providers to provide AI-powered features.
* ```Documents Service```: A microservice written in TypeScript that is responsible for handling the generation and processing of documents from LaTeX to PDF.
* ```Kafka```: The nervous system of the system that enables asynchronous communication between my Go server and Documents Service. This decouples my services and allows for a more scalable and resilient architecture as I continue to break apart my monolith.
* ```Zookeeper```: A centralized service that maintains config information, provides distributed synchronization, and provides group services for the Kafka cluster.

***

# 1. AI/LLM Integration

Ordo Meritum carefully leverages LLMs to provide several of its core features. The platform is designed to be model-agnostic, with growing support for different LLM Providers.

## 1.1 Supported LLM Providers

* Gemini
* Cohere
* OpenAI (WIP)
* Ollama (WIP)
* Groq (WIP)
* Anthropic (WIP)

## 1.2 LLM-driven features

* **Resume and Cover Letter revisioning:** Proofreads and improves the content of resumes and cover letters, providing suggestions for clarity, impact, and overall quality.
* **Job Match Analysis**: Analyzes job posts and scrutinizes a user's profile against them to generate a "match summary" that provides insights into how well a user's skills and experiences align with a given role.
* **Information Extraction**: Extracts key information from unstructured text, such as job descriptions, job post age, and application pool count.

***

# 2. Security: RSA-AES Hybrid Cryptography

Ordo Meritum uses a hybrid encryption scheme to create a secure line of communication between the client and backend. This is all done through combining the strengths of both asymmetric (RSA) and symmetric (AES) cryptography.

## 2.1 Key Exchanging/Encryption Processes

1. **Public Key Retrieval**: Upon client startup and authentication, the frontend client requests the backend server's ``/public-key `` endpoint to fetch the server's public RSA key.
2. **Symmetric Key Generation**: Each request that needs to be secured is done so by the client generating a new, random AES symmetric key.
3. **Request Header Encryption**: Ordo Meritum is a BYOK service, so each request that requires an API key for any given LLM provider is encrypted using the newly generated AES key.
4. **Symmetric Key Encryption**: The AES key itself is encrypted using the server's public RSA key.
5. **Data Transmission**: The client sends the encrypted data and AES key to the backend server.
6. **Server-side decryption**: A middleware within the backend server intercepts all incoming requests on a secure route.
     * It first uses the server's private RSA key to decrypt the AES key.
     * Decrypts the request data with the now-decrypted AES key. 

The purpose of this hybrid approach was to ensure secure data transmission even if the communication channel is compromised. Although computationally expensive, asymmetric encryption is used only for the small AES key, while faster symmetric encryption is used for potentially large request payloads.

***

# 3. Services

## 3.1 The Go Backend Server

The ```Go Backend Server``` is the heart of Ordo Meritum, built as a robust and performant backend service using Go, designed to handle the core functions of the application.

### Responsibilities

* **API Gateway**: Exposes a RESTful API for the electron frontend to consume.
* **User Management**: Handles user authentication (using Firebase and RSA-AES hybrid encryption) and data management.
* **Application Tracking**: Manages the lifecycle of my job applications, including creating, updating, and deleting application data.
* **Job Guide**: Analyzes job descriptions and provides matching summaries/metrics with user profiles.
* **Document Management**: Orchestrates document generation processes by sending requests to the ```Documents Service``` via Kafka.

### Key Tech & Libraries:

* **Go**: The primary programming language for the backend.
* ```gorilla/mux```: URL router and dispatcher for Go.
* ```pgx```/```pq``` & ```sqlx```: Libraries for interacting with the PostgreSQL DB.
* ```kafka-go```: The Kafka client for Go.
* ```firebase.google.com/go/v4```: Firebase Admin SDK (Go). Used for authentication.
* ```uber-go/fx```: Dependency injection framework for Go (not actually Uber :/ )
* **LLM Integration***: Various LLMs are at the user's disposal so long as they have an API Key for it.

## 3.2 Documents Service (Microservice)

The ```Documents Service``` handles all LaTeX compilation.

### Responsibilities

* **Asynchronous Document Production**: Listens for document generation requests from Kafka and processes them asynchronously.
* **LaTeX Compilation**: Uses XeLaTeX to compile LaTeX into PDF Documents (currently working on simplifying this process using ```node-latex```).
* **(WIP) Resume/Cover Letter Templating**: Compiles documents using a user-specified template.

### Key Tech & Libraries:

* **TypeScript**: The programming language used for the microservice because of its rich PDF and LaTeX support.
* ```kafkajs```: Kafka client for Node.js

## 3.3 Electron Frontend (Client)

The user-facing component (obviously). This platform provides a rich and interactive desktop experience inspired by Warhammer 40k cogitators (and yes, the name of this platform is 40k-inspired, too).

### Responsibilities:

* **User Interface**: Renders the application's UI and presents a platform for user interaction.
* **API Consumption**: Communicates with the Go backend server through REST API.
* **Real-time Updates**: Connects to the Go backend's WebSocket for real-time updates.
* **Local File System Interaction**: Enables local file system usage.

### Key Tech & Libraries:

* **Electron**: The framework for creating native desktop apps with web technologies like HTML, CSS, and JavaScript.
* **React**: The JavaScript library responsible for building user interfaces.
* ``react-router-dom``: A library for routing in React applications.
* ``recharts``: A library for creating charts and graphs (used to make the radar chart in Match Summary).
* ``firebase``: The Firebase SDK for JavaScript that is used for authentication on the client-side.

***

# 4. Communication Flow

The services within Ordo Meritum communicate through a combo of synchronous RESTful API calls and asynchronous messaging with Kafka.

## 4.1 Frontend to Backend Communication

The ``Electron Frontend`` communicates with the ``Go Backend`` primarily through **RESTful API calls**. If real-time communication is required, a **WebSocket** communication is established, allowing for bidirectional communication between the server and client.

## 4.2 Backend to Microservice Communication

The communication between the ``Go Backend`` and the ``Documents Microservice`` is handled asynchronously through Kafka. When a user submits a request for document generation, the server publishes a message to a Kafka topic. The ``Documents Microservice`` subscribes to this topic and consumes the message, processes the request, and then publishes the result to another Kafka topic, which, in return, is consumed by the server.

This asynchronous approach is necessary to ensure that the main backend service is not blocked by long running document generation tasks.
