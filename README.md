# Insurance API (Hexagonal Architecture)

[![CI](https://github.com/lesmoraes96/insurance-api-hexagonal/actions/workflows/ci.yml/badge.svg)](https://github.com/lesmoraes96/insurance-api-hexagonal/actions/workflows/ci.yml)

A small REST API for managing insurance policies, built with **Java 17** and **Spring Boot 3.4** to practice and demonstrate **ports and adapters (hexagonal) architecture**. It offers CRUD for policies, a premium calculation per policy, and the total premium of claimed policies grouped by month.

> The premium formula is intentionally fictional (`insuredAmount × riskFactor × 0.05`). The goal of the project is the structure, not the actuarial model.

## Stack

- Java 17, Spring Boot 3.4 (Web, Data JPA, Actuator)
- H2 in-memory database (no setup needed)
- Maven (wrapper included), Lombok
- JUnit 5 and Mockito

## Architecture

```
web.controller                 REST adapter (inbound)
  └── InsuranceController
application
  ├── ports
  │     ├── InsuranceServicePort        inbound port (use cases)
  │     └── InsuranceRepositoryPort     outbound port (persistence)
  └── service.InsuranceServiceImpl      use-case implementation
domain.model
  └── Insurance                         entity and premium rules
infrastructure.adapters
  └── InsuranceRepositoryImpl           outbound adapter (Spring Data JPA)
```

The business rules live in the domain and application layers. Persistence is reached only through `InsuranceRepositoryPort`, so the storage can be replaced without touching the use cases.

## Endpoints

Base path: `/api/insurance`

| Method | Path | Description | Success |
|---|---|---|---|
| POST | `/api/insurance` | Create a policy | 201 |
| GET | `/api/insurance` | List all policies | 200 |
| GET | `/api/insurance/{id}` | Get one policy | 200 / 404 |
| PUT | `/api/insurance/{id}` | Update a policy | 200 / 404 |
| DELETE | `/api/insurance/{id}` | Delete a policy | 204 / 404 |
| GET | `/api/insurance/premium/{id}` | Premium of one policy | 200 / 404 |
| GET | `/api/insurance/total-premium-by-month` | Sum of premiums of policies with a claim date, keyed by claim month | 200 / 204 |

Policy fields: `policyNumber`, `holderName`, `startDate`, `endDate`, `claimDate` (optional), `insuredAmount`, `riskFactor`.

## Run locally

Requirements: JDK 17.

```bash
git clone https://github.com/lesmoraes96/insurance-api-hexagonal.git
cd insurance-api-hexagonal
./mvnw spring-boot:run
```

The API starts on `http://localhost:8080`.

```bash
curl -X POST http://localhost:8080/api/insurance \
  -H "Content-Type: application/json" \
  -d '{
    "policyNumber": "POL-001",
    "holderName": "Jane Doe",
    "startDate": "2026-01-01",
    "endDate": "2027-01-01",
    "claimDate": "2026-06-15",
    "insuredAmount": 10000,
    "riskFactor": 1.2
  }'

curl http://localhost:8080/api/insurance/premium/1
curl http://localhost:8080/api/insurance/total-premium-by-month
```

## Tests

```bash
./mvnw test
```

The suite has unit tests for the domain model and the service (Mockito) and tests for the controller. CI runs them on every push and pull request.

## Known limitations and next steps

This is a learning project, and I prefer to list what is not done:

- The controller depends on the concrete service class instead of `InsuranceServicePort`, and the domain entity carries JPA annotations. A stricter hexagonal design would separate the domain model from the persistence model.
- There is no request validation (Bean Validation) and no centralized error handling; failures are mapped to 404 responses in the controller.
- The premium calculation uses `double`; money should use `BigDecimal`.
- No Dockerfile yet, and no persistence beyond the in-memory H2 database.

## License

MIT
