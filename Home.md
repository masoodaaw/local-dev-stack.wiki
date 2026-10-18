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
   ```

2. Edit `.env`. Set `DATA_DIR` to an absolute path on your machine, and replace the sample `DEV_PASS` value. Keep `.env` private; it contains local configuration and is excluded from Git.

3. Create the shared Docker network if it does not already exist:

   ```powershell
   docker network inspect dev-network *> $null
   if ($LASTEXITCODE -ne 0) { docker network create dev-network }
   ```

4. Start the stack:

   ```powershell
   docker compose -f local-containers.yml up -d
   docker compose -f local-containers.yml ps
   ```

To start selected services, list their Compose service names:

```powershell
docker compose -f local-containers.yml up -d postgres redis mongodb
```

## Management Interfaces

Once the relevant services are running, open these addresses from your host machine:

| Tool | URL | Notes |
| --- | --- | --- |
| Adminer | [http://localhost:8088](http://localhost:8088) | Database management |
| pgAdmin | [http://localhost:5050](http://localhost:5050) | Uses `DEV_EMAIL` and `DEV_PASS` from `.env` |
| Redis Insight | [http://localhost:5540](http://localhost:5540) | Redis browser and profiler |
| Kafka UI | [http://localhost:8082](http://localhost:8082) | Kafka topics and consumer groups |
| RabbitMQ Management | [http://localhost:15672](http://localhost:15672) | Uses `DEV_USER` and `DEV_PASS` from `.env` |
| SonarQube | [http://localhost:9000](http://localhost:9000) | Initial login prompts you to change the default password |
| Jaeger | [http://localhost:16686](http://localhost:16686) | Distributed traces |
| Grafana | [http://localhost:3000](http://localhost:3000) | Uses `admin` and `DEV_PASS` from `.env` |
| Prometheus | [http://localhost:9091](http://localhost:9091) | Metrics and PromQL |
| Loki | [http://localhost:3100](http://localhost:3100) | Log storage and query API |

Grafana includes dashboards for container logs, database activity, service activity, infrastructure usage, and container status.

## Observability

Compose container stdout and stderr are sent through the OpenTelemetry Collector to Loki. Grafana is configured with Loki, Prometheus, and Jaeger data sources.

Use Grafana’s **Explore** view with Loki to query logs. For example:

```logql
{service_name=~".+"}
{service_name="dev-kafka-ui"}
{service_name=~".+"} |~ "(?i)\\b(error|err|fatal|critical)\\b"
```

The severity queries use text matching and are best-effort; they are not authoritative classifications.

The container status dashboard shows current Docker state and refreshes periodically. It is a current-state view, not a historical event timeline. Container metrics reflect the Docker Linux environment; on Docker Desktop for Windows, they do not represent total Windows host usage.

## Activity Logs and Sensitive Data

Some services have detailed activity logging enabled for local troubleshooting. PostgreSQL and MariaDB write database logs, and a Redis sidecar records commands using `MONITOR`.

These logs may contain sensitive values, use additional disk space, and affect performance. Protect the configured `DATA_DIR` and Grafana/Loki access. This setup is not a compliance-grade audit system, and service logs do not provide complete records of every database or messaging operation.

## Stopping the Stack

Stop the containers without removing the persisted service data:

```powershell
docker compose -f local-containers.yml down
```

## Troubleshooting

- Check container state and port mappings with `docker compose -f local-containers.yml ps`.
- Check whether a required host port is already in use.
- Confirm that `dev-network` exists.
- Verify that `DATA_DIR` is set to a valid absolute path in `.env`.
- Check Docker Desktop’s memory allocation if resource-intensive services fail to start.
- Review a service’s logs with `docker compose -f local-containers.yml logs <service-name>`.

## Contributing

Contributions are welcome. Before opening a pull request, describe the service or change, its port mappings, persistence needs, and intended use. Verify the Compose configuration and confirm that the affected services start successfully.

For project details and the latest setup instructions, see the [repository README](https://github.com/masoodaaw/local-dev-stack#readme).