# Microservices Services - Library Management System

**Student Name:** Shehan Nethsara

**Student Number:** 241711008

**GCP Project ID:** alpha-motion-5f0b0

## Project Description
This repository contains the business-logic microservices for the Library
Management System, deployed on Google Cloud Platform.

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
