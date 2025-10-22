# The Go Backend Server

The ```Go Backend Server``` is the heart of Ordo Meritum, built as a robust and performant backend service using Go, designed to handle the core functions of the application.

## Responsibilities
* **API Gateway**: Exposes a RESTful API for the electron frontend to consume.
* **User Management**: Handles user authentication (using Firebase and RSA-AES hybrid encryption) and data management.
* **Application Tracking**: Manages the lifecycle of my job applications, including creating, updating, and deleting application data.
* **Job Guide**: Analyzes job descriptions and provides matching summaries/metrics with user profiles.
* **Document Management**: 