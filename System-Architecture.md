Ordo Meritum is designed with a service-oriented architecture comprising several key components that work together to deliver its features.

# Architecture Diagram

![alt text](https://github.com/Apacher122/ordo_meritum_monorepo/blob/main/previews/pages/diagram.png "Architecture Diagram")

# Core Components

* **Electron Frontend**: A cross-platform desktop application built with Electron, React, and TypeScript.
* **Go Server**: The central intelligence of the platform. It manages model-agnostic LLM orchestration, RSA-AES security middleware, and core business logic.
* **Documents Service**: A specialized TypeScript microservice dedicated to LaTeX-to-PDF compilation. It operates as a background worker to ensure the main API remains responsive
* **Redpanda (Kafka-compatible)**: The high-performance streaming "nervous system" that enables asynchronous communication between my Go server and Documents Service. This decouples my services, enabling a more scalable and resilient architecture as I continue to decompose my monolith.
* **Azure Infrastructure**: Orchestrates the containerized Go and Node.js services for high availability and cloud scaling.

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

Ordo Meritum uses a hybrid encryption scheme to establish a secure channel between the client and the backend. This is achieved by combining the strengths of asymmetric (RSA) and symmetric (AES) cryptography.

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

The Go Backend Server is the heart of Ordo Meritum, built as a robust, high-performance backend service in Go to handle the application's core functions.

### Responsibilities

* **API Gateway**: Exposes a RESTful API for the electron frontend to consume.
* **User Management**: Handles user authentication (using Firebase and RSA-AES hybrid encryption) and data management.
* **Application Tracking**: Manages the lifecycle of my job applications, including creating, updating, and deleting application data.
* **Job Guide**: Analyzes job descriptions and provides matching summaries/metrics with user profiles.
* **Document Management**: Orchestrates document generation processes by sending requests to the ```Documents Service``` via Kafka.

### Key Tech & Libraries:

* ```Go```: The primary programming language for the backend.
* ```gorilla/mux```: URL router and dispatcher for Go.
* ```pgx```/```pq``` & ```sqlx```: Libraries for interacting with the PostgreSQL DB.
* ```kafka-go```: The Kafka client for Go.
* ```firebase.google.com/go/v4```: Firebase Admin SDK (Go). Used for authentication.
* ```uber-go/fx```: Dependency injection framework for Go (not actually Uber :/ )
* ```LLM Integration```: Various LLMs are at the user's disposal so long as they have an API Key for it.

## 3.2 Documents Service (Microservice)

The ``Documents Service `` handles all LaTeX compilation.

### Responsibilities

* **Asynchronous Document Production**: Listens for document generation requests from Kafka and processes them asynchronously.
* **LaTeX Compilation**: Uses XeLaTeX to compile LaTeX into PDF Documents (currently working on simplifying this process using ```node-latex```).
* **(WIP) Resume/Cover Letter Templating**: Compiles documents using a user-specified template.

### Key Tech & Libraries:

* **TypeScript**: The programming language used for the microservice because of its rich PDF and LaTeX support.
* ```kafkajs```: Kafka client for Node.js

## 3.3 Electron Frontend (Client)

The user-facing component (obviously). This platform provides a rich, interactive desktop experience inspired by Warhammer 40k cogitators (and yes, the platform's name is 40k-inspired, too).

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

The services within Ordo Meritum communicate via a combination of synchronous RESTful API calls and asynchronous messaging via Kafka.

## 4.1 Synchronous (REST/WebSockets)

The Electron client interacts with the Go server via REST for standard CRUD operations and WebSockets/SSE for real-time progress updates on document compilation.

## 4.2 Asynchronous (Redpanda)

To prevent long-running LaTeX tasks from blocking the API, the Go server produces a latex_compilation_request to a Redpanda topic. The Documents Service consumes this, compiles the PDF, and produces a latex_compilation_result back to the server upon completion.
