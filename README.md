# PostgreSQL Exporter Snap

[![Pull Request](https://github.com/canonical/postgres-exporter-snap/actions/workflows/pull-request.yaml/badge.svg)](https://github.com/canonical/postgres-exporter-snap/actions/workflows/pull-request.yaml)
[![Release Snap](https://github.com/canonical/postgres-exporter-snap/actions/workflows/release.yaml/badge.svg)](https://github.com/canonical/postgres-exporter-snap/actions/workflows/release.yaml)

A snap package for [Prometheus PostgreSQL Exporter](https://github.com/prometheus-community/postgres_exporter).

## Overview

The PostgreSQL Exporter scrapes PostgreSQL server metrics and exports them as Prometheus metrics.

### Default Ports

| Port | Protocol | Description |
|------|----------|-------------|
| 9187 | TCP | Prometheus metrics endpoint |

## Installation

```bash
sudo snap install postgres-exporter
```

## Usage

### Running as a Service (Daemon)

The snap includes a daemon service that is disabled by default. To enable and start it:

```bash
sudo snap start --enable postgres-exporter
```

To stop the service:

```bash
sudo snap stop postgres-exporter
```

## Configuration

### Database Connection

```bash
# Set the PostgreSQL host and database (default: localhost:5432/postgres?sslmode=disable)
sudo snap set postgres-exporter data-source.uri=myhost:5432/mydb?sslmode=disable

# Set the database username (default: postgres)
sudo snap set postgres-exporter data-source.user=myuser

# Set the database password
sudo snap set postgres-exporter data-source.password=mypassword

# Restart to apply changes
sudo snap restart postgres-exporter
```

### Port Configuration

```bash
# Change the Prometheus metrics endpoint port (default: 9187)
sudo snap set postgres-exporter web.listen-port=9188

# Restart to apply changes
sudo snap restart postgres-exporter
```

To view current configuration:

```bash
sudo snap get postgres-exporter
```

### PostgreSQL User Setup

The exporter needs a PostgreSQL user with read access to statistics views:

```sql
CREATE USER postgres_exporter WITH PASSWORD 'password';
GRANT pg_monitor TO postgres_exporter;
```

## Development

This snap follows the [Canonical Observability snaps blueprint](https://github.com/canonical/observability/tree/main/blueprints/snaps).

### Prerequisites

- `snapcraft`
- `just`
- `yq`
- `gh` (GitHub CLI)

### Common Commands

```bash
# Build the snap locally
just pack

# Run tests
just test

# Update to latest upstream version
just update prometheus-community/postgres_exporter

# Fetch latest centralized files from canonical/observability
just refresh
```

## License

Apache License 2.0
