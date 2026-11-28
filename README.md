# QDMON - Quick and Dirty Monitoring

A lightweight Docker Compose lab to spin up **Zabbix 8.0 LTS**, **PostgreSQL 18**, **ClickHouse + Zabbix Proxy (APM)**, and **Grafana** with pre-provisioned data sources (API, PostgreSQL, and ClickHouse).

## 🛠️ Tech Stack

- **Monitoring:** Zabbix Server, Zabbix Web, and Zabbix Proxy (8.0 LTS)
- **Database:** PostgreSQL 18
- **APM / Telemetry:** ClickHouse + Zabbix Proxy (OTLP)
- **Visualization:** Grafana (Latest) with Zabbix and ClickHouse plugins pre-installed and provisioned
- **Containerization:** Docker & Docker Compose

## 🚀 How to Use

### Prerequisites

- Docker and Docker Compose v2
- At least 4 GB of RAM (6 GB recommended)

### Setup

1. Clone the repository:

```bash
git clone https://github.com/gustavawn/qdmon.git && cd qdmon
```

2. Create your `.env` file from `.env.example` and adjust passwords/ports if needed:

```bash
cp .env.example .env
```

3. Start the stack:

```bash
docker compose up -d
```

### Default Access

| Service | Default Port | Default Credentials |
|---------|--------------|---------------------|
| Zabbix Web | `8080` | `Admin` / `zabbix` |
| Grafana | `3000` | `admin` / see `.env` |
| ClickHouse HTTP | `8123` | see `.env` |

## Useful Commands

```bash
# Check container status
docker compose ps

# Follow logs
docker compose logs -f

# Stop containers (keep volumes)
docker compose down

# Reset everything including data volumes
docker compose down -v
```