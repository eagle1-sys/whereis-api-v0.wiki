# Overview
This step-by-step guide outlines how to set up a local development (DEV) environment for the `whereis-api-v0` project using Docker. Tailored for Mac and Linux users with Docker installed, this guide focuses on a fresh deployment and requires minimal initial configuration.

**Resulting two running containers**
```
local/whereis-api-v0:dev    Up 47 seconds (healthy)   0.0.0.0:8037->8037/tcp  whereis-api-v0
postgres:latest             Up 4 minutes (healthy)    0.0.0.0:5432->5432/tcp  pg-whereis
```

### This process will
- Start the `pg-whereis` database container on port `5432`.
- Initialize the `whereis` database with `whereis_user` access.
- Start the `whereis-api-v0` container on port `8037`.
- Populate the database with two test tracking numbers: `fdx-012301230123` and `sfex-SF0123012301230&phonenum=0123`.

## Step 1: Setup two containers
### 1a) Get the code
```bash
git clone https://github.com/eagle1-sys/whereis-api-v0

cd whereis-api-v0
```

### 1b) Generate default config files
```bash
make help      # Optional: to see available make commands
make start     # Generates config files
```

### 1c) Initialize `pg-whereis` postgress container, and to create a database `whereis`
Note: default passwords are set as `_CHANGEME_`
```bash
docker compose up pg-whereis -d

psql -h localhost -U postgres -f whereis-db-init.sql whereis
Password for user postgres: `_CHANGEME_`
```

### 1d) Build and start the `whereis-api-v0` container
```bash
make local
```

### Verify both containers are running with `(healthy)` status.
```bash
docker ps
```

---

## Step 2: Test Local Deployment

```bash
curl -I http://localhost:8037/app-health

curl http://localhost:8037/v0/status/fdx-012301230123

curl http://localhost:8037/v0/whereis/fdx-012301230123 \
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

## Step 3: Post-Deployment Configuration

### Change passwords 

The default password is `_CHANGEME_`. Please pick two passwords:
- postgress admin password for user `postgress`: admin_password
- database `whereis` user password for user `whereis_user`: whereis_password

For example:
- postgress: admin0123
- whereis_user: whereis0123

```bash
psql -h localhost -U postgres -c "ALTER USER postgres WITH PASSWORD 'admin0123';"
Password for user postgres: _CHANGEME_

psql -h localhost -U postgres -c "ALTER USER whereis_user WITH PASSWORD 'whereis0123';"
Password for user postgres: admin0123

```

Edit .env and docker-compose.yaml to reflect the new passwords.
*   After changing `.env`, redeploy the API to apply changes:
```bash
make local
```



### Configure external API keys

*   Edit `.env` to set up `FDX` and `SFEX` API keys.
*   After changing `.env`, redeploy the API to apply changes:
```bash
make local
```

Run Deno tests:
```bash
deno task test
```

###  To change the standard application port 8037
Modify these files, then `make local`
```
docker-compose.yaml
    - 8037:8037

Dockerfile
   CMD ["serve", "--parallel", "--port", "8037", "--allow-net", "--allow-env", "--allow-read", "main/main.ts"]
```
