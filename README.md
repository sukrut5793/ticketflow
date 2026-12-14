# TicketFlow

TicketFlow is a planned single-organization service desk for employees and support teams to submit, assign, resolve, report on, and audit incidents and service requests. The current backend and frontend are starter applications; most product behavior and integrations remain design-stage work.

## Technology

| Component | Current version |
| --- | --- |
| Java | 21 (required by the backend build) |
| Spring Boot | 4.2.0 |
| Maven | 3.10.2 via Maven Wrapper 3.3.4 |
| Angular | 22.3.x |
| Node.js | 22.22.3 (Node 22 LTS; CI version) |
| TypeScript | 6.0.x |
| RxJS | 7.8.x |


The design documents describe a broader target architecture, including PostgreSQL, OIDC identity, and event-driven workflows. These are not all implemented in the current starter applications.

## Prerequisites

- JDK 21
- Node.js 22.22.3 and npm 8 or later
- A browser for the Angular Karma tests
- Docker Desktop with Docker Compose
- Git

Maven is not required separately; use the checked-in Maven Wrapper.

## Repository structure

```text
backend/ticketflow-backend/  Spring Boot application and Maven Wrapper
frontend/                    Angular application and npm lockfile
contracts/                   Reserved for API/event contracts
infrastructure/
  local/                     PostgreSQL Docker Compose service and environment files
  postgres/init/             Reserved for PostgreSQL initialization scripts
docs/                        Requirements, architecture, and delivery designs
```

## Local PostgreSQL

The local Compose configuration starts PostgreSQL 17.12, bound to `127.0.0.1:5432`, with a named volume for persistent data and a readiness health check. The database and user credentials come from `infrastructure/local/.env`; the service timezone is UTC.

On first use, copy the example and replace its placeholder password with a local-only value:

```powershell
cd .\infrastructure\local
Copy-Item .env.example .env
# Edit .env and set POSTGRES_PASSWORD.
docker compose up -d
docker compose ps
```

Compose reads `.env` automatically from this directory. Keep `.env` local and do not commit it; `.env.example` is the shareable template. Changing `POSTGRES_PASSWORD` after PostgreSQL has initialized does not rotate the existing database user's password. Use `docker compose down` to stop the service while preserving data; removing the named volume deletes the database data.

### Verify the database connection

From `infrastructure/local`, confirm the container is healthy and PostgreSQL accepts connections:

```powershell
docker compose ps
docker compose exec postgres pg_isready -U ticketflow -d ticketflow
```

The container should show `healthy`, and `pg_isready` should report `accepting connections`. To verify with a client, connect from DBeaver using host `127.0.0.1`, port `5432`, database and username `ticketflow`, and the password from `.env`. Use **Test Connection**, then run `SELECT 1;` in the SQL editor.

## Run locally

Run the backend from PowerShell in one terminal:

```powershell
cd .\backend\ticketflow-backend
.\mvnw.cmd spring-boot:run
```

Run the frontend from another terminal:

```powershell
cd .\frontend
npm ci
npm start
```

The Angular development server is available at <http://localhost:4200>. Spring Boot uses its default port, 8080.
The backend health endpoint is <http://localhost:8080/actuator/health>; a healthy response is `{"status":"UP"}`.

## Build and test

From `backend\ticketflow-backend`:

```powershell
.\mvnw.cmd clean package
.\mvnw.cmd test
```

From `frontend`:

```powershell
npm ci
npm run build
npm run test:ci
```

The Angular CI test script runs the Karma tests once in Chrome Headless. GitHub Actions runs both application checks for pull requests and pushes to `main`; both are required checks on `main`.

## Architecture and project references

- [ADR 0001: Organize application code by feature](docs/adr/0001-module-layout.md)
- [Master technical specification and implementation plan](docs/TicketFlow_Master_Technical_Specification.md)
- [Project charter and requirements](docs/TicketFlow_Project_Charter_and_Requirements.pdf)
- [High-level software design](docs/TicketFlow_High_Level_Software_Design_v0.3.pdf)
- [Low-level software design](docs/TicketFlow_Low_Level_Software_Design_v0.1.pdf)
- [REST API specification](docs/TicketFlow_REST_API_Specification_v0.1.pdf)
- [Database design](docs/TicketFlow_Database_Design_v0.1.pdf)
- [Event-driven architecture and design](docs/TicketFlow_Event_Driven_Architecture_and_Design_v0.1.pdf)
- [UI/UX design specification](docs/TicketFlow_UI_UX_Design_Specification_v0.3.pdf)
- [Security architecture and design](docs/TicketFlow_Security_Architecture_and_Design_v0.1.pdf)
- [Deployment architecture and CI/CD design](docs/TicketFlow_Deployment_Architecture_and_CICD_Design_v0.1.pdf)
- [Testing strategy and QA design](docs/TicketFlow_Testing_Strategy_and_QA_Design_v0.1.pdf)
- [Development backlog and implementation roadmap](docs/TicketFlow_Development_Backlog_and_Implementation_Roadmap_v0.1.pdf)

## Release status

TicketFlow is in pre-release development; there is no stable release or local Git release tag. The backend artifact is `0.0.1-SNAPSHOT`, and the frontend package is `0.0.0`. Design documents are proposals and should not be read as evidence that planned features have shipped.
