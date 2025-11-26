# Twitch Game Web App

Twitch Game Web App is a backend-focused game streaming platform that integrates with the official Twitch APIs. It allows users to browse live streams, videos, and clips, with secure authentication and production-ready deployment on AWS.

---

## Features

- Browse Twitch live streams, VODs, and clips via Twitch API integration  
- Secure authentication with Spring Security and MySQL-backed user accounts  
- Role-based access control for different user types (e.g., viewer / admin)  
- RESTful APIs for listing streams, videos, and clips  
- 50+ unit and integration tests with high coverage to prevent regressions  
- AWS-based deployment with logs and metrics for monitoring  

---

## Tech Stack

**Backend**

- Java, Spring Boot  
- Spring Security  
- Spring Data JPA / MySQL  
- JUnit (unit & integration tests)  
- Twitch API (HTTP client + OAuth)

**Infrastructure**

- AWS App Runner / ECS (containerized backend)  
- Amazon Aurora RDS (MySQL compatible)  
- Amazon ECR for container images  
- Amazon CloudWatch for logs & metrics  
- IAM roles & security groups for secure access  

**Frontend (Optional)**

- React / Vanilla JS  
- Axios / Fetch for API calls  
- HTML5 / CSS3  

---

## Architecture Overview

- **Authentication & Authorization**  
  - Spring Security for login and session/JWT-based authentication.  
  - User accounts, roles, and permissions stored in MySQL.  

- **Twitch Integration Layer**  
  - Dedicated service layer to call Twitch APIs with an HTTP client.  
  - Manages OAuth tokens with Twitch client ID and secret.  
  - Supports pagination, filtering, and mapping Twitch responses to internal DTOs.  

- **REST API**  
  - `/api/streams` – list and filter live streams  
  - `/api/videos` – browse VODs  
  - `/api/clips` – list popular clips  
  - Protected endpoints for authenticated users (e.g. favorites / personalized feeds)  

- **Testing**  
  - JUnit-based unit and integration tests.  
  - High coverage on core services and controllers to ensure stability during refactors.  

---

## Project Structure

```text
gamePlatform/
├── src/
│   ├── main/java/com/yourorg/twitch/
│   │   ├── TwitchApplication.java
│   │   ├── config/        # Security, Twitch API config, etc.
│   │   ├── controller/    # REST controllers (streams, videos, clips, auth)
│   │   ├── dto/           # Data transfer objects
│   │   ├── entity/        # User, Role, etc.
│   │   ├── repository/    # Spring Data JPA repositories
│   │   └── service/       # Business logic & Twitch API integration
│   └── main/resources/
│       └── application.yml
└── pom.xml
