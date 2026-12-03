!\[Build \& DevSecOps Security Scan](https://github.com)



\## Security Controls - OWASP

\* \*\*Constant-Time Machine Authentication:\*\* plant-scanner-service enforces 'X-API-KEY' header authentication using 'MessageDigest.isEqual' to mitigate timing side-channel attacks.

\* \*\*Role-Based Access Control (RBAC):\*\* 'revenue-audit-service' protects financial adjustment endpoints ('GET /api/audits/\*\*') with stateless Spring Security HTTP Basic / 'ROLE\_AUDITOR' authorization.

\* \*\*Strict Input Validation:\*\* Bean Validation (@Valid, @Pattern, @Positive) rejects malformed tracking numbers and negative dimensions before Kafka event ingestion.

\* \*\*Shift-Left DevSecOps CI:\*\* GitHub Actions runs automated Maven builds and Trivy filesystem vulnerability scans on every push to 'main'.

