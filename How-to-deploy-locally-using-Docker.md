# Overview
This guide details how to establish a local development (DEV) environment for the `whereis-api-v0` project using Docker containers. Designed for developers using Mac and Linux with Docker already installed, this guide focuses on a fresh deployment, requiring minimal initial setup. It just works.

Upon successful completion, your local environment will feature two healthy Docker containers:
```
local/whereis-api-v0:dev    Up 47 seconds (healthy)   0.0.0.0:8037->8037/tcp  whereis-api-v0
postgres:latest             Up 4 minutes (healthy)    0.0.0.0:5432->5432/tcp  pg-whereis
```

### This process will
- Start the `pg-whereis` database container on port `5432`.
- Initialize the `whereis` database with `whereis_user` access.
- Start the `whereis-api-v0` container on port `8037`.
- Populate the database with two test tracking numbers:
  - `fdx-012301230123`
  - `sfex-SF0123012301230&phonenum=0123`

## Step 1: Setup
### 1. Get the Code
```bash
git clone https://github.com/eagle1-sys/whereis-api-v0
cd whereis-api-v0
```

### 2. Generate Configuration
```bash
make start # Generates default .env and docker-compose.yaml
```

### 3. Initialize Database Container
Starts `pg-whereis` and creates the `whereis` database (default password: `_CHANGEME_`).
```bash
docker compose up pg-whereis -d

psql -h localhost -U postgres -f whereis-db-init.sql whereis
# Enter '_CHANGEME_' when prompted for password
```

### 4. Build and Start API Container
```bash
make local
```

### 5. Verify Containers
Confirm both containers are `(healthy)`.
```bash
docker ps
```

---

## Step 2: Test Local Deployment

Verify the API is running and serving data with these commands:

```bash
curl -I http://localhost:8037/app-health

curl http://localhost:8037/v0/status/fdx-012301230123

curl http://localhost:8037/v0/whereis/fdx-012301230123 --header 'Authorization: Bearer eagle1'
```

#### Performance Benchmark (Optional)
Benchmark API performance using ApacheBench:
```bash
ab -n 1000 -c200 localhost:8037/v0/status/fdx-012301230123
```

Example Output:
```
Requests per second:    3346.18 [#/sec] (mean)
Time per request:       149.424 [ms] (mean)
Time per request:       0.299 [ms] (mean, across all concurrent requests)
Transfer rate:          1212.34 [Kbytes/sec] received
```

## Step 3: Post-Deployment Configuration

### Secure Passwords
Change the default database passwords (`_CHANGEME_`) for enhanced security.

1.  **Update Database Passwords:**
    Execute these commands, replacing placeholders with your chosen strong passwords.
    ```bash
    # Change postgres admin user password
    psql -h localhost -U postgres -c "ALTER USER postgres WITH PASSWORD 'YOUR_ADMIN_PASSWORD';"
    # Enter '_CHANGEME_' when prompted for password

    # Change whereis_user password (requires YOUR_ADMIN_PASSWORD when prompted)
    psql -h localhost -U postgres -c "ALTER USER whereis_user WITH PASSWORD 'YOUR_WHEREIS_PASSWORD';"
    ```

2.  **Update .env:**
    Modify `.env` and `docker-compose.yaml` to reflect these new `POSTGRES_PASSWORD` and `WHEREIS_DB_PASSWORD` values.

3.  **Redeploy whereis-api-v0 container:**
    Apply changes by restarting the API container:
    ```bash
    make local
    ```

### Configure External API Keys
Edit the `.env` file to set your `FDX` and `SFEX` API keys.
After modification, redeploy the API:
```bash
make local
```

### Run Tests
Execute Deno tests:
```bash
deno task test
```

### Change Application Port
To modify the default application port (8037):

1.  **Edit `docker-compose.yaml`:** Update the port mapping for the `whereis-api-v0` service (e.g., `- <NEW_PORT>:<NEW_PORT>`).
2.  **Edit `Dockerfile`:** Change the `--port` argument in the `CMD` instruction (e.g., `"--port", "<NEW_PORT>"`) to match.
3.  **Redeploy:** Apply changes:
    ```bash
    make local
    ```
