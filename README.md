# Banking Transaction Simulation

Minimal Spring Boot application to simulate bank transactions (transfer, history) with MySQL.

Focus: integrity and confidentiality (demo-ready; add TLS and auth for production).

## Prerequisites
- Java 17+ and Maven (for local build)
- Docker and Docker Compose (you said you have these)

## Build & Run with Docker Compose

Build and start:

```bash
cd "C:/Users/yalla/Downloads/End Sem LAb/banking-transaction-simulation"
docker compose up --build
```

The app will be available at http://localhost:8080

Endpoints:
- POST /api/accounts?owner=Alice -> create account
- POST /api/transfer?from=1&to=2&amount=100 -> transfer
- GET /api/transactions/{accountId} -> history

## Security Notes and Next Steps
- Use TLS (HTTPS) in front of the app (Ingress / TLS certs) to ensure confidentiality in transit.
- Add authentication & authorization (JWT or OAuth2) to prevent spoofing.
- Store DB credentials in secrets (Docker secrets / Kubernetes Secrets) rather than env vars.
- Consider enabling encryption at rest in MySQL or disk-level encryption for data confidentiality.
