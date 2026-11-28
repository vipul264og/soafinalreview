# 🏥 Medicare – Healthcare Management System

A microservices-based healthcare management system developed using Spring Boot. The application follows a distributed architecture where independent services communicate with each other to manage healthcare-related operations.

## 🚀 Technologies Used

- Java
- Spring Boot
- Spring Cloud
- Spring Cloud Netflix Eureka
- Spring Cloud Gateway
- Spring Data JPA
- REST APIs
- Maven
- MySQL (if applicable)

## 🏗️ Project Architecture

The project consists of six independent Spring Boot applications:

| Service | Description |
|---|---|
| User Service | Manages user-related operations |
| Doctor Service | Manages doctor information |
| Appointment Service | Handles appointment booking |
| Billing Service | Manages billing operations |
| Eureka Server | Service discovery and registration |
| API Gateway | Central entry point for client requests |

## 🔄 Architecture Overview

- **API Gateway:** Routes incoming client requests to appropriate microservices.
- **Eureka Server:** Maintains service registration and discovery.
- **Microservices:** Handle individual business functionalities independently.
- **REST Communication:** Enables communication between services.

## 📁 Project Structure

```text
Medicare/
│
├── user-service/
├── doctor-service/
├── appointment-service/
├── billing-service/
├── eureka-server/
├── api-gateway/
│
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

- Java JDK
- Maven
- MySQL (if configured)
- IDE such as IntelliJ IDEA, STS or VS Code

### Running the Application

1. Clone this repository.
2. Open each microservice in your IDE.
3. Configure the required database settings.
4. Start the Eureka Server.
5. Start the four microservices.
6. Start the API Gateway.
7. Access the application through the configured gateway port.

## 👨‍💻 Author

Developed as a healthcare management system using Microservices Architecture.

## 📌 Project Status

Under Development / Completed (update as applicable).

