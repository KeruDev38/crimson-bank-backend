# Crimson NeoBank API

A secure and robust banking API built with Spring Boot, Java 21, PostgreSQL, Flyway, and JWT authentication.

## Features

- **User Management**: Registration and authentication with JWT tokens
- **Account Management**: Create and manage bank accounts
- **Transaction Processing**: Deposits, withdrawals, and transfers with ACID compliance
- **Security**: JWT-based authentication and authorization
- **Database Migrations**: Flyway-managed schema evolution
- **RESTful API**: DTO-based REST endpoints for all operations
- **Microservice-ready boundaries**: Auth, account, transaction, and compliance boundaries documented for extraction
- **DevOps**: GitHub Actions CI with PostgreSQL, Maven, Docker build validation, and GHCR publishing

## Prerequisites

- Java 21
- PostgreSQL database
- Maven 3.6+
- Docker, if running with Compose

## Database Setup

1. Create a PostgreSQL database named `crimson_bank`
2. Copy `.env.example` values into your shell or a local `.env` file if needed.

## Running the Application

1. Ensure Java 21 is set in JAVA_HOME
2. Run the application:
   ```bash
   mvn spring-boot:run
   ```

The application will start on port 8080 and automatically run Flyway migrations.

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login and get JWT token

### Accounts
- `GET /api/accounts` - Get user's accounts
- `POST /api/accounts` - Create a new account
- `GET /api/accounts/{accountNumber}` - Get account details

### Transactions
- `GET /api/transactions` - Get user's transaction history
- `POST /api/transactions/deposit` - Deposit money
- `POST /api/transactions/withdraw` - Withdraw money
- `POST /api/transactions/transfer` - Transfer between accounts

## Security

All endpoints except `/api/auth/**` require a valid JWT token in the Authorization header:
```
Authorization: Bearer <your-jwt-token>
```

## Database Schema

The application uses Flyway for database migrations. The schema includes:

- `users` - User accounts
- `accounts` - Bank accounts (linked to users)
- `transactions` - Transaction records

## Development

- Run tests: `mvn test`
- Build JAR: `mvn package`
- Clean build: `mvn clean compile`

Tests start the Spring context and require PostgreSQL. Use `docker compose up -d postgres` before `mvn test` for the default local setup.

## Docker

Run the API and PostgreSQL locally:

```bash
docker compose up --build
```

The API runs at `http://localhost:8080`.

## CI/CD

GitHub Actions lives in `.github/workflows/ci.yml`.

The pipeline:

- Starts PostgreSQL for integration tests
- Runs `mvn test`
- Packages the application
- Builds the Docker image
- Publishes to GitHub Container Registry on pushes to `main`

See `docs/github-actions.md` for details.

## Microservices Direction

The API has been extracted into standalone microservices. Use the top-level Docker Compose file below to start the gateway and all services.

- `docker-compose.microservices.yml`
- `docs/microservices.md`
- `docs/service-boundaries.md`
- `infra/docker-compose.microservices.example.yml`
- `docs/integration-tests.md`
- `docs/adr-0001-microservices-cutover.md`
- `scripts/smoke-test.ps1`

Extracted services currently live in:

- `services/identity-service`
- `services/account-service`
- `services/transaction-service`
- `services/compliance-service`

## Architecture

- **Controller Layer**: REST endpoints
- **DTO Layer**: Stable frontend-facing request and response contracts
- **Service Layer**: Business logic and transaction boundaries
- **Repository Layer**: Data access with Spring Data JPA
- **Security Layer**: JWT authentication and authorization
- **Database Layer**: PostgreSQL with Flyway migrations
