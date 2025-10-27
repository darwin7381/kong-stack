# Kong + Konga API Gateway Stack

This project provides a complete API gateway solution using Kong and Konga with PostgreSQL database, optimized for Zeabur deployment.

## Architecture

- **PostgreSQL 15**: Database for Kong and Konga
- **Kong 3.7**: API Gateway
- **Konga**: Web UI for Kong management

## Services

- Kong Proxy: Port 8000
- Kong Admin API: Port 8001
- Konga Web UI: Port 1337
- PostgreSQL: Internal network only

## Quick Deploy on Zeabur

1. Fork/clone this repository to your GitHub account
2. In Zeabur dashboard, click "Add Service → GitHub"
3. Select this repository
4. Zeabur will automatically detect the `docker-compose.yml` and deploy all services
5. Access Konga web UI through the provided Zeabur URL

## Local Development

```bash
docker-compose up -d
```

Access services:
- Konga: http://localhost:1337
- Kong Admin: http://localhost:8001
- Kong Proxy: http://localhost:8000

## Environment Variables

All configuration is handled through the `.env` file and `docker-compose.yml`. No manual configuration required.

## First Time Setup

1. Access Konga web interface
2. Create admin account
3. Connect to Kong Admin API at: `http://kong:8001`
4. Start managing your APIs through the Konga interface