# 🏥 Clinic Management System — Full-Stack .NET 10 & Angular 21

[![CI Pipeline](https://github.com/Lorenzo-Zagallo/clinica-fullstack-docker/actions/workflows/ci.yml/badge.svg)](https://github.com/Lorenzo-Zagallo/clinica-fullstack-docker/actions/workflows/ci.yml)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/)
[![Angular](https://img.shields.io/badge/Angular-21.0-DD0031?style=flat-square&logo=angular)](https://angular.io/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-2022-CC2927?style=flat-square&logo=microsoft-sql-server)](https://www.microsoft.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

A production-grade clinical management platform engineered with **.NET 10 (Clean Architecture & DDD principles)**, **Angular 21 (Standalone Components)**, **SQL Server 2022**, and **Docker Compose**.

---

## 🏗️ System Architecture

The solution enforces strict separation of concerns across layers, ensuring domain rules remain isolated from infrastructure and delivery mechanisms.

```mermaid
flowchart LR
    subgraph Client ["Frontend Container (Nginx + Angular 21)"]
        UI[Standalone Components & Tailwind]
        Guards[Functional AuthGuards]
        Interceptors[JWT & Error Interceptors]
        UI --> Guards --> Interceptors
    end

    subgraph API ["Backend Container (.NET 10 Web API)"]
        Controllers[REST Controllers + ProblemDetails]
        Filters[FluentValidation Filters]
        App[Application Services]
        Domain[Rich Domain Entities]
        Infra[EF Core + BCrypt + JWT]

        Controllers --> Filters --> App --> Domain
        App --> Infra
    end

    subgraph DB ["Database Container"]
        SQL[(SQL Server 2022)]
    end

    Interceptors -- "HTTP / JSON (Bearer JWT)" --> Controllers
    Infra -- "TCP / EF Core Migrations" --> SQL

```

---

## 🧠 Architectural Decisions & Trade-offs

| Decision | Choice | Rationale & Trade-off |
| --- | --- | --- |
| **Architecture Style** | **Modular Monolith (Clean Architecture)** | Avoids premature distributed systems overhead (network latency, eventual consistency) while keeping Domain, Application, Infrastructure, and API strictly decoupled for future extraction. |
| **Domain Modeling** | **Rich Domain Model** | Encapsulated entity state (`private set`) with invariant checks inside constructors and domain methods, preventing anemic models and scattered validation logic. |
| **Error Handling** | **Global `IExceptionHandler` + RFC 7807** | Standardizes all API errors into `ProblemDetails` JSON responses without leaking internal stack traces. |
| **Database Startup** | **Docker Healthchecks (`service_healthy`)** | Replaces brittle `Thread.Sleep` retry loops with native SQL Server readiness probes (`sqlcmd`), ensuring deterministic container orchestration. |
| **Integration Testing** | **Testcontainers (SQL Server)** | Spins up an ephemeral SQL Server container during test runs instead of using EF Core In-Memory providers, guaranteeing 100% SQL dialect and constraint parity. |
| **Container Security** | **Non-Root Runtime (`USER $APP_UID`)** | Minimizes container breakout attack surface in production by running the .NET runtime under an unprivileged user. |
| **Frontend Styling** | **Tailwind CSS (Utility-First)** | Eliminates CSS bundle bloat and cascade conflicts compared to traditional SCSS architectures, accelerating UI delivery. |

---

## 🚀 Getting Started

### Prerequisites

* [Docker Desktop](https://www.docker.com/products/docker-desktop/) (with Linux containers enabled)

### Running with One Command

1. **Clone the repository:**
```bash
git clone [https://github.com/Lorenzo-Zagallo/clinica-fullstack-docker.git](https://github.com/Lorenzo-Zagallo/clinica-fullstack-docker.git)
cd clinica-fullstack-docker

```


2. **Configure environment variables:**
Copy the example template and set your local secrets (ensure `JWT_SECRET` is at least 32 characters long and `DB_PASSWORD` meets SQL Server complexity rules):
```bash
cp .env.example .env

```


3. **Build and start the stack:**
```bash
docker-compose up -d --build

```



### Service Endpoints & Default Credentials

* **Web Application (Angular):** `http://localhost:4200`
* **API Documentation (Swagger):** `http://localhost:5137/swagger`
* **API Health Check:** `http://localhost:5137/health`
* **Default Admin Login (Seeded via EF Core):**
* **Username:** `admin`
* **Password:** `admin`



---

## 🧪 Running Automated Tests

The backend test suite includes isolated unit tests (**xUnit**, **Moq**, **FluentAssertions**) and end-to-end integration tests (**WebApplicationFactory** + **Testcontainers**).

> **Note:** Docker must be running to execute the integration test suite.

```bash
cd clinica-backend
dotnet test ClinicaModerno.sln --configuration Release

```

---

## 📸 Screenshots

> *Tip: Replace the placeholders below with actual screenshots of your running application (`/docs/screenshots/...`).*

| Login Screen | Executive Dashboard & Scheduling |
| --- | --- |
| ![Login Screen](docs/screenshots/login.png) | ![Executive Dashboard & Scheduling](docs/screenshots/dashboard.png) |

---

## 👨‍💻 Author

**Lorenzo Zagallo** — .NET & Full-Stack Software Engineer
