![Build & DevSecOps Security Scan](https://github.com)

# Automated Package Verification (APV) & DIM Weight Fraud Detection

An event-driven, security-hardened Spring Boot microservices system that detects short-paid postage, Dimensional Weight (DIM) under-declarations, and service-class packaging mismatches in real time.

## Architecture
- **`plant-scanner-service` (Port 8081):** Ingests scale weights and dimension measurements, streaming events to Apache Kafka.
- **`revenue-audit-service` (Port 8082):** Consumes events asynchronously, evaluates DIM weight compliance and postage shortfalls.

## Security Controls (OWASP API Top 10 Mitigations)
- **Constant-Time Machine Authentication:** Uses `MessageDigest.isEqual` for `X-API-KEY` validation to prevent timing side-channel attacks.
- **Role-Based Access Control (RBAC):** Secures financial adjustment endpoints with Spring Security (`ROLE_AUDITOR`).
- **Strict Input Validation:** Utilizes Bean Validation (`@Valid`, `@Pattern`, `@Positive`) to reject malformed tracking data.
- **Shift-Left DevSecOps CI:** Integrated GitHub Actions for automated Maven builds and Trivy vulnerability scans.

## Quick Start
1. Run `docker compose up --build -d` to start MySQL 8.4, Apache Kafka, and both microservices.
2. Import the Postman collection to run end-to-end security checks.
