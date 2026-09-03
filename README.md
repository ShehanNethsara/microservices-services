# Microservices Services - Library Management System

**Student Name:** Shehan Nethsara

**Student Number:** 241711008

**GCP Project ID:** alpha-motion-5f0b0

## Project Description

This repository contains the business-logic microservices for the Library Management System, deployed on Google Cloud Platform.

- **User Service** – Manages user registration and accounts (MongoDB - non-relational database)
- **Book Service** – Manages book catalog, including cover image uploads to Google Cloud Storage (MySQL - relational database)
- **Donate Service** – Manages donation records (MySQL - relational database)

## Technology Stack

- Java 25
- Spring Boot 4
- Spring Data JPA (MySQL) / Spring Data MongoDB
- Spring Cloud Eureka Client
- Maven
- Google Compute Engine (VM / IaaS)
- Google Cloud Storage (book cover images)
- PM2 (process management)

## Setup / Getting Started

1. Clone this repository with submodules:

`git clone --recurse-submodules https://github.com/ShehanNethsara/microservices-services.git`

2. Each submodule (user-service, book-service, donate-service) is a standalone Spring Boot Maven project. Build each with:

`mvn clean package -DskipTests`

3. Ensure MySQL and MongoDB are running and accessible, and that the Config Server / Eureka Server (from the microservices-platform repo) are already running.

4. Start each service:

`java -jar target/<service-name>-0.0.1-SNAPSHOT.jar`

5. Ports: User Service 8081, Book Service 8082, Donate Service 8083.

## Related Repositories

- [microservices-platform](https://github.com/ShehanNethsara/microservices-platform) — Config Server, Eureka Server, API Gateway
- [library-frontend](https://github.com/ShehanNethsara/library-frontend) — React frontend (deployed on Cloud Run)
