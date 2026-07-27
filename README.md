# OcaPay

## Table of Contents

* [About](#about)
* [Tech Stack](#tech-stack)
* [Why these choices?](#why-these-choices)
  * [PostgreSQL for the main backend API](#postgresql-for-the-main-backend-api)
  * [MongoDB for the Antifraud API](#mongodb-for-the-antifraud-api)
  * [An independent API for antifraud](#an-independent-api-for-antifraud)
  * [Kafka connecting API and Antifraud](#kafka-connecting-api-and-antifraud)
* [System Design](#system-design)

## About

OcaPay is a modern payment gateway built for scale, powering secure and reliable transactions.

## Tech Stack

* Frontend - **Next.js**
* Backend API - **Golang**
  * Database - **PostgreSQL**
* Antifraud Service - **Nestjs**
  * Database - **MongoDB**
* CI/CD Pipeline - **GitHub Actions**
* Data Streaming - **Apache Kafka**
* Observability - **Prometheus**
* Dashboards - **Grafana**
* Containerization - **Docker, Docker Compose**

## Why these choices?

### PostgreSQL for the main backend API

Payment data needs well defined relationship between entities, strong consistency and ACID transactions, which is why I chose PostgreSQL for the backend API.

### MongoDB for the Antifraud API

For the antifraud system, we're dealing with logs, behavioral patterns and risk-scoring data that are semi-structured and don't need strong relational constraints, a flexible schema works really well here.

### An independent API for antifraud

Fraud detection and payment processing have different concerns, different failure tolerances, and different release cadences. Keeping antifraud as its own service (NestJS) means it can evolve, scale, and deploy independently. A bug or a slow model update in fraud scoring doesn't risk the stability of the payment core, and vice versa.

### Kafka connecting API and Antifraud

The payment API and the antifraud service don't need to talk synchronously. Using Kafka to connect them decouples the two: the Go API publishes a transaction event and moves on, without needing to know how long fraud analysis takes or whether the antifraud service is temporarily down. This also means the antifraud service can be scaled, restarted, or even reprocess past events independently.
