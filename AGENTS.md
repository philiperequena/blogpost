# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a Spring Boot 3.4.1 blogging platform REST API (Java 21, Maven, PostgreSQL, Flyway).
See `README.md` for full endpoint docs and configuration details.

### Running services

1. **PostgreSQL** (Docker): `docker compose -f compose.yaml up -d` — exposes port `5433` on the host.
2. **Spring Boot API** (port 8081): `./mvnw spring-boot:run -Dspring-boot.run.arguments="--spring.docker.compose.enabled=false"`

The `spring-boot-docker-compose` dependency auto-manages the Postgres container. If you start PostgreSQL manually (recommended in CI/cloud), pass `--spring.docker.compose.enabled=false` to avoid conflicts.

### Docker in this environment

Docker must be started manually: `sudo dockerd &>/tmp/dockerd.log &` then wait ~3 seconds.
Socket permissions may need fixing: `sudo chmod 666 /var/run/docker.sock`.

### Testing

- **Unit/integration tests** use H2 in-memory DB (no Docker required): `./mvnw test -Dspring.profiles.active=test`
- **Build**: `./mvnw compile`

### Gotchas

- The `.mvn/wrapper/` directory is missing from the repo. The update script creates `maven-wrapper.properties` if absent so `./mvnw` works.
- Flyway warns about untested PostgreSQL versions — this is safe to ignore.
