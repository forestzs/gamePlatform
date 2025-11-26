# Twitch Game Web App

A full-stack game streaming web application that allows users to browse Twitch streams, videos, and clips through the official Twitch APIs. The project focuses on clean backend architecture, secure authentication, and cloud deployment on AWS.

## Features

- Browse 1000+ Twitch live streams, videos, and clips via integrated Twitch APIs
- Secure authentication with Spring Security and MySQL-backed user storage
- Role-based access control for different user types (e.g., viewer vs. creator)
- RESTful APIs for fetching stream lists, details, and user-specific content
- 50+ unit and integration tests with 90%+ coverage to prevent regressions
- Production deployment on AWS with logging and monitoring

## Tech Stack

**Backend**

- Java, Spring Boot
- Spring Security
- JPA / MySQL
- JUnit for unit & integration tests
- Twitch API SDK / HTTP client

**Infrastructure**

- AWS App Runner for backend deployment
- Amazon Aurora RDS (MySQL compatible)
- Amazon ECR for container images
- Amazon CloudWatch for logs and metrics
- IAM roles and security groups for secure access

**Frontend (if applicable)**

- React / Vanilla JS (depending on your actual implementation)
- Axios / Fetch for API calls
- HTML5 / CSS3

## Architecture Overview

- **Authentication & Authorization**  
  - Spring Security handles login, JWT/session-based auth, and role-based access control.
  - User accounts and roles are stored in MySQL.

- **Twitch Integration Layer**  
  - A dedicated service layer calls the Twitch APIs.
  - Supports pagination, filtering, and mapping API responses to internal DTOs.

- **REST API**  
  - `/api/streams` – list and filter streams
  - `/api/videos` – browse VODs
  - `/api/clips` – list popular clips
  - Protected endpoints for authenticated users where needed.

- **Testing**  
  - 50+ unit and integration tests.
  - 90%+ coverage on core services and controllers to avoid regressions during future feature additions.

## Getting Started

### Prerequisites

- JDK 17+
- Maven or Gradle
- MySQL database
- Twitch Developer account & client credentials
- AWS account (for real deployment)

### Local Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/gamePlatform.git
   cd gamePlatform
