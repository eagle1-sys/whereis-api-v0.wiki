# Deployment Process (DEV - Local with Docker)
This step-by-step howto guide provides instructions on how to set up a local DEV environment using Docker. This process is what Eagle1 team uses. It is specifically designed for Mac and Linux users who have Docker installed.

## Overview
We use Docker to run the the following two containers. It just works, with minimal configuration changes.

**Example result:**
```
local/whereis-api-v0:dev    Up 47 seconds (healthy)   0.0.0.0:8037->8037/tcp  whereis-api-v0
postgres:latest             Up 4 minutes (healthy)    0.0.0.0:5432->5432/tcp  pg-whereis
```

### This process will
- Initiate a new postgres database using the standard port `5432` and administrator user `postgress`
- Create a table named `whereis` with access enabled for `whereis_user`
- Set up a `wereis-api-v0` service using port `8037`
- Create two test tracking numbers with demo data: `fdx-012301230123` and `sfex-SF0123012301230&phonenum=0123`

---

## Key Configurations
You'll only need to set up 2 strong and unique passwords for

1. Postgres admin user: `postgres`
2. Database user: `whereis_user`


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

---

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

curl http://localhost:8037/v0/whereis/fdx-012301230123 \
  --header 'Authorization: Bearer eagle1' | jq

curl 'http://localhost:8037/v0/whereis/sfex-SF0123012301230?phonenum=0123' \
  --header 'Authorization: Bearer eagle1' | jq

```

#### Performance Benchmark (Optional)
Test API performance using ApacheBench:
```bash
ab -n 1000 -c200 localhost:8037/v0/status/fdx-012301230123
```

Example

```
Requests per second:    3346.18 [#/sec] (mean)
Time per request:       149.424 [ms] (mean)
Time per request:       0.299 [ms] (mean, across all concurrent requests)
Transfer rate:          1212.34 [Kbytes/sec] received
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

To change the standard application port 8037 to something else, modify:
```
docker-compose.yaml
    - 8037:8037

Dockerfile
   CMD ["serve", "--parallel", "--port", "8037", "--allow-net", "--allow-env", "--allow-read", "main/main.ts"]
```