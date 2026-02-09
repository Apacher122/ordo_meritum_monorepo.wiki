Ordo Meritum is a job application co-pilot that is designed to assist in navigating the job application process. It functions as an application tracker, resume/cover letter revision tool, and a job match analyzer. Starting as an Express/Node TS monolithic backend with an Electron front-end, it's now a hybrid monolith server that is gradually being split into microservices. Why microservices as a solo developer? Because I can.

The core functionality of Ordo Meritum revolves around Firebase authorization, secure communication through RSA-AES encryption, user data management, application tracking, proofreading and reviewing application documents (i.e., resumes), and providing analytical insights into a job seeker's alignment with a particular job role. A key feature of this application is its careful use of LLMs to leverage the strengths of AI as a summarizer, proofreader, research assistant, and document parser.

# The Tech Stack:

* Backend: Go
* Microservice: TypeScript
* Frontend: Electron/React
* Communication: Kafka (for asynchronous communication)
* Database: PostgreSQL
* Logging: Splunk