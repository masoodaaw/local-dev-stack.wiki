# Local Development Infrastructure Stack

A Docker Compose environment for running databases, cloud service emulators, messaging systems, and observability tools locally. It is intended for development and testing, not production use.

## What’s Included

| Category | Services |
| --- | --- |
| Databases and storage | PostgreSQL with pgvector, SQL Server, MongoDB, MariaDB, Redis, Azure Cosmos DB Emulator |
| Cloud emulators | AWS LocalStack, Azure Azurite, GCP Pub/Sub and Firestore emulators |
| Messaging | Kafka and RabbitMQ |
| Observability and code quality | OpenTelemetry Collector, Jaeger, Prometheus, Loki, Grafana, SonarQube |
| Management interfaces | Adminer, pgAdmin, Redis Insight, Kafka UI, RabbitMQ Management |

Services share the `dev-network` Docker network. Persistent service data is stored under the local path configured by `DATA_DIR`.

## Requirements

- Docker Desktop with Docker Compose v2
- At least 16 GB of memory allocated to Docker for the full stack
- Available host ports for the services you plan to run

Cosmos DB Emulator and SonarQube are resource-intensive. You can run only the services you need to reduce resource use.

## Getting Started

1. Create a local environment file from the example:

   ```powershell
   Copy-Item .env.example .env

2. Edit .env. Set DATA_DIR to an absolute path on your machine, and replace the sample DEV_PASS value. Keep .env private; it contains local configuration and is excluded from Git.

3. Create the shared Docker network if it does not already exist:

docker network inspect dev-network *> $null
if ($LASTEXITCODE -ne 0) { docker network create dev-network }

docker compose -f local-containers.yml up -d
docker compose -f local-containers.yml ps

docker compose -f local-containers.yml up -d postgres redis mongodb




