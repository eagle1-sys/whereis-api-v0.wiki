# Deployment Process (DEV - Local with Docker)

This guide outlines the local development deployment process using Docker, as implemented at Eagle1.

## Overview

We use Docker to run the `whereis-api` and a PostgreSQL database in separate containers with minimal configuration changes.

### Key Configurations
You'll only need to set up 2 strong and unique passwords for

1. Postgres admin user: `postgres`
2. `whereis` database user: `whereis_user`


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
make help      # Optional: to see available make commands
make start     # Generates config files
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


### 3. Initialize Database and Start whereis-api
Start the `pg-whereis` container and initialize the database schema and data:
```bash
docker compose up pg-whereis -d

psql -h localhost -U postgres -f whereis-db-init.sql whereis

docker ps | grep pg-whereis

```

Then, build and start the `whereis-api-v0` container:
```bash
make local
```

Verify both containers are running and healthy:
```bash
docker ps | grep whereis
```
Look for `whereis-api-v0` and `pg-whereis` with `(healthy)` status.

Example:
```
b74eb1ca7ef9   local/whereis-api-v0:dev    Up 47 seconds (healthy)   0.0.0.0:8037->8037/tcp  whereis-api-v0
729ce66ad727   postgres:latest             Up 4 minutes (healthy)    0.0.0.0:5432->5432/tcp  pg-whereis
```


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

Example

```
	Requests per second:    3276.28 [#/sec] (mean)
	Time per request:       152.612 [ms] (mean)
	Time per request:       0.305 [ms] (mean, across all concurrent requests)
	Transfer rate:          1187.01 [Kbytes/sec] received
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