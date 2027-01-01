# Grafana + Loki + Alloy

Grafana dashboards with Loki as the log store and Alloy as the log collector. Loki is preconfigured as Grafana's default data source.

## Usage

```bash
make setup   # choose 1) Domain; port access is not supported by this stack
make dns     # adds the Grafana, Loki and Alloy domains to the hosts file
make up
```

| Service | URL | Prefix variable | Default prefix |
|---------|-----|-----------------|----------------|
| Grafana | `https://DOMAIN_PREFIX.DOMAIN` | `DOMAIN_PREFIX` | `grafana` |
| Loki API | `https://LOKI_DOMAIN_PREFIX.DOMAIN` | `LOKI_DOMAIN_PREFIX` | `loki` |
| Alloy UI | `https://ALLOY_DOMAIN_PREFIX.DOMAIN` | `ALLOY_DOMAIN_PREFIX` | `alloy` |

Set these in `.env`. `make setup` suggests the directory name (`grafana-stack`) for `DOMAIN_PREFIX`, so type `grafana` there to get the default above.

**There is no authentication.** Anyone who can reach Traefik is a Grafana admin and can read and write logs. Do not run this stack on a server or an untrusted network.

## Sending logs

Alloy collects the logs of **all containers on the Docker host**, including ones outside this repository, and ships them to Loki (`config/config.alloy`). Query them in Grafana's Explore view by the `container`, `project` or `service` label, for example `{container="traefik"}`.

Alloy mounts the Docker socket, which gives it full control of the Docker daemon.

### OTLP/HTTP (through Alloy)

Applications can send OpenTelemetry logs to Alloy, which forwards them to Loki:

- From containers on `shared_network`: `http://alloy:4318/v1/logs`
- From elsewhere: `https://ALLOY_DOMAIN_PREFIX.DOMAIN/v1/logs` (use `https`; the `http` redirect can break `POST` requests)

Only logs are accepted, not traces or metrics. Query them by the `service_name` label, taken from the `service.name` resource attribute.

### Loki push API

Applications can also push logs directly to Loki:

- From containers on `shared_network`: `http://loki:3100/loki/api/v1/push`
- From elsewhere: `https://LOKI_DOMAIN_PREFIX.DOMAIN/loki/api/v1/push`

```bash
curl -H 'Content-Type: application/json' https://loki.example.com/loki/api/v1/push \
  -d "{\"streams\":[{\"stream\":{\"job\":\"test\"},\"values\":[[\"$(date +%s)000000000\",\"hello loki\"]]}]}"
```

Then query `{job="test"}` in Grafana's Explore view.

Logs are kept for 7 days (`config/loki.yaml`).

## Dependencies

- `shared_network` (`make install` in the repository root)
- Traefik
- No external database: Grafana uses its built-in SQLite
