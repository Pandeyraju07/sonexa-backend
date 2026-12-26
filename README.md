# Sonexa Backend

REST API for the Sonexa music streaming app. It handles accounts, the music catalog, search, recommendations, podcasts, live events, favourites, listening history and admin operations.

Used by the [Sonexa Android app](https://github.com/Pandeyraju07/sonexa-user) and the [Sonexa web client](https://github.com/Pandeyraju07/sonexa-admin).

## Tech stack

Java 17, Spring Boot 3.2, Spring Security with JWT, Spring Data JPA, MySQL 8, H2 (cloud profile), springdoc OpenAPI, Docker

## Run locally

**With Docker**

```bash
cp .env.example .env   # then fill in your own values
docker compose up --build
```

**With Maven** (needs Java 17 and MySQL 8)

```bash
./mvnw spring-boot:run
```

Set the database and JWT values listed in `.env.example` as environment variables first. The API runs on `http://localhost:8080/api/v1`, and `GET /api/v1/health/live` is the health check.

## Main API areas

| Path under `/api/v1` | Purpose |
| --- | --- |
| `/auth`, `/user`, `/profile-setup` | Accounts, profiles and onboarding |
| `/music`, `/search`, `/discovery` | Catalog, search and browsing |
| `/recommendations`, `/history` | Recommendations and listening history |
| `/podcasts`, `/live-events` | Podcasts and events |
| `/admin`, `/admin/ops` | Catalog management and operations |

## Configuration

Secrets are read from environment variables. Never commit `.env` or `application-local.properties`.
