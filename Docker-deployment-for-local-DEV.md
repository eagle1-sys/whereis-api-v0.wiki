# Deployment Process (DEV - Local with Docker)

This guide outlines the local development deployment process using Docker, as implemented at Eagle1.

## Overview

We use Docker to run the `whereis-api` and a PostgreSQL database in separate containers with minimal configuration changes.

### Key Configurations
You'll need to set up passwords for:
- PostgreSQL admin (`postgres` user)
- `whereis` database user (`whereis_user`)
Choose strong, unique passwords for each.

## Steps

### 1. Get the Code
```bash
git clone https://github.com/eagle1-sys/whereis-api-v0
cd whereis-api-v0
git checkout jduan00-easy-deployment
```

### 2. Configure Environment
First, generate default config files by running `make start`. This command also brings up the `pg-whereis` container in the background.
```bash
make help # Optional: to see available make commands
make start # Generates .env and docker-compose.yaml, starts pg-whereis
```
Next, update the placeholder passwords in the following files. Replace `_CHANGEME_` with your chosen passwords.

```
docker-compose.yaml:
	POSTGRES_PASSWORD: <YOUR_POSTGRES_ADMIN_PASSWORD>

.env:
	DB_PASSWORD=<YOUR_WHEREIS_DB_PASSWORD>

whereis-db-init.sql:
				CREATE USER whereis_user WITH PASSWORD '<YOUR_WHEREIS_DB_PASSWORD>';
```
*Note: The `whereis_user` password must match in both `.env` and `whereis-db-init.sql`.*

### 3. Initialize Database and Start API
After the `pg-whereis` container is up (from `make start`), initialize the database schema and data:
```bash
psql -h localhost -U postgres -f whereis-db-init.sql whereis
```
Then, build and start the `whereis-api` container:
```bash
make local
```

Verify both containers are running and healthy:
```bash
docker ps
```
Look for `whereis-api-v0` and `pg-whereis` with `(healthy)` status.

### 4. Test Local Deployment
#### Resource Monitoring
Check container resource usage:
```bash
docker stats
```

#### API Health & Sample Calls
Verify the API is responsive:
```bash
curl -I http://localhost:8037/app-health
curl http://localhost:8037/v0/status/fdx-012301230123
curl "http://localhost:8037/v0/status/sfex-SF0123012301230?phonenum=0123"
```

#### Performance Benchmark (Optional)
Test API performance using ApacheBench:
```bash
ab -n 1000 -c200 localhost:8037/v0/status/fdx-012301230123
```

### 5. Post-Deployment Configuration
After initial setup, you might need to configure external API keys:

*   Edit `.env` to set up `FDX` and `SFEX` API keys.
*   After changing `.env`, redeploy the API to apply changes:
				```bash
				make local
				```

Run Deno tests:
```bash
deno task test
```