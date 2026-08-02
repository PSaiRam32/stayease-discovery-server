# 🔍 StayEase Discovery Server

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-brightgreen)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2023-blue)
![Netflix Eureka](https://img.shields.io/badge/Netflix-Eureka-red)
![Actuator](https://img.shields.io/badge/Spring%20Boot-Actuator-success)
![Gradle](https://img.shields.io/badge/Build-Gradle-blueviolet)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📖 Overview

The **StayEase Discovery Server** provides centralized **service registration** and **service discovery** for all microservices within the StayEase platform.

Built using **Netflix Eureka Server**, it eliminates hardcoded service URLs by allowing microservices to dynamically register themselves and discover other services at runtime.

This enables scalable, fault-tolerant, and cloud-native communication across the StayEase ecosystem.

---

# 🎯 Business Problem

In a distributed microservices architecture, maintaining hardcoded service URLs creates several challenges:

- Tight coupling between services
- Difficult service scaling
- Manual configuration updates
- Increased deployment complexity
- Poor fault tolerance
- Limited flexibility for dynamic environments

---

# 💡 Business Solution

The StayEase Discovery Server acts as a centralized registry where all microservices register themselves during startup.

Instead of communicating through fixed URLs, services discover each other dynamically using logical service names.

Benefits include:

- Dynamic Service Registration
- Dynamic Service Discovery
- Client-side Load Balancing Support
- Simplified Configuration
- Improved Scalability
- Cloud-native Architecture

---

# 🏢 Enterprise Concepts Demonstrated

- Netflix Eureka Server
- Service Discovery Pattern
- Service Registry
- Dynamic Service Registration
- Dynamic Service Lookup
- Spring Boot Actuator
- Cloud Native Architecture
- Distributed Systems
- Externalized Configuration
- Environment-based Profiles

---

# ✨ Features

- Netflix Eureka Server
- Dynamic Service Registration
- Dynamic Service Discovery
- Centralized Service Registry
- Service Health Monitoring
- Spring Boot Actuator
- Externalized Configuration
- Environment-based Profiles

---

# 🛠 Technology Stack

| Category | Technology |
|-----------|------------|
| Language | Java 21 |
| Framework | Spring Boot 3.2.5 |
| Cloud | Spring Cloud 2023 |
| Service Discovery | Netflix Eureka Server |
| Monitoring | Spring Boot Actuator |
| Build Tool | Gradle |

---

# 🏛 High-Level Architecture

```mermaid
flowchart TB

Client[Client Applications]

Gateway[API Gateway]

Discovery[Netflix Eureka Discovery Server]

Auth[Auth Service]
User[User Service]
Owner[Owner Service]
Property[Property Service]
Booking[Booking Service]
Payment[Payment Service]
Notification[Notification Service]

Client --> Gateway

Gateway --> Discovery

Auth --> Discovery
User --> Discovery
Owner --> Discovery
Property --> Discovery
Booking --> Discovery
Payment --> Discovery
Notification --> Discovery
```

---

# 📂 Project Structure

```text
stayease-discovery-server
│
├── gradle/
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── stayease
│   │   │           └── discovery_server
│   │   │               └── DiscoveryServerApplication.java
│   │   │
│   │   └── resources
│   │       └── application.yaml
│   │
│   └── test
│
├── build.gradle
├── settings.gradle
└── README.md
```

---

# 📦 Package Responsibilities

| Component | Responsibility |
|------------|----------------|
| DiscoveryServerApplication | Bootstraps the Eureka Discovery Server |
| resources | Contains Eureka Server, Actuator, and Spring Profile configuration |
| test | Contains application startup tests |

---

# 🔄 Service Registration Flow

```mermaid
sequenceDiagram

participant Service
participant Eureka

Service->>Eureka: Start Application
Service->>Eureka: Register Instance
Eureka-->>Service: Registration Successful
Service->>Eureka: Send Heartbeats
```

---

# 🔍 Service Discovery Flow

```mermaid
sequenceDiagram

participant Client
participant Eureka
participant Service

Client->>Eureka: Lookup booking-service
Eureka-->>Client: Return Instance
Client->>Service: Invoke REST API
Service-->>Client: Response
```

---

# 📊 Monitoring

Spring Boot Actuator exposes runtime endpoints including:

- `/actuator/health`
- `/actuator/info`

These endpoints help monitor the Discovery Server and verify its operational status.

---

# 🚀 Production Readiness

Implemented Features

- Netflix Eureka Server
- Dynamic Service Registration
- Dynamic Service Discovery
- Spring Boot Actuator
- Externalized Configuration
- Environment Profiles

Future Enhancements

- Docker
- Kubernetes
- Prometheus
- Grafana
- High Availability Eureka Cluster
- Config Server Integration

---

# 🚀 Getting Started

## Prerequisites

- Java 21
- Gradle 8+
- Git

---

## Clone Repository

```bash
git clone https://github.com/PSaiRam32/stayease-discovery-server.git

cd stayease-discovery-server
```

---

## Run

```bash
./gradlew bootRun
```

Windows

```cmd
gradlew.bat bootRun
```

---

## Eureka Dashboard

```
http://localhost:8761
```

---

## Actuator

```
http://localhost:8761/actuator/health
```

---

# 📚 Key Learning Outcomes

- Netflix Eureka
- Service Discovery
- Service Registry
- Dynamic Registration
- Spring Cloud
- Spring Boot Actuator
- Cloud-native Architecture
- Distributed Systems

---

# 📄 License

MIT License

---

# 👨‍💻 Author

**Sai Ram Paidipati**

Java Backend Developer

GitHub:
https://github.com/PSaiRam32

LinkedIn:
https://www.linkedin.com/in/sairam-paidipati/

---

# 🙏 Acknowledgements

This project is part of the **StayEase Microservices Backend** ecosystem and demonstrates enterprise service discovery using Netflix Eureka.

It serves as the centralized registry enabling dynamic communication between all StayEase microservices.
