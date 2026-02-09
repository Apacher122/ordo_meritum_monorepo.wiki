Ordo Meritum is a cloud-native job application co-pilot designed to help navigate the job application process. It functions as an end-to-end strategy platform, including an application tracker, a resume/cover letter revision tool, a job match analyzer, and metrics that help candidates identify potential weaknesses. Starting as an Express/Node.js TS monolithic backend with an Electron front end, it's now a distributed, event-driven architecture designed for cloud-scale, high-concurrency.

The core functionality of Ordo Meritum centers on Firebase authentication, secure communication via RSA-AES encryption, user data management, application tracking, proofreading and reviewing application documents (e.g., resumes), and providing analytical insights into a job seeker's alignment with a specific job role. A key feature of this application is its careful use of LLMs to leverage AI's strengths as a summarizer, proofreader, research assistant, and document parser.

# The Tech Stack:

* **Languages**: Go, TypeScript/Node.js
* **Frontend**: Electron, React, and TypeScript
* **Infrastructure & Cloud**: Azure (Container Registry, Pipelines, Key Vault, and Blob Storage)
* **Messaging**: Redpanda (Kafka without the Zookeeper overhead)
* **Database**: PostgreSQL
* **Logging**: Splunk, Gitleaks