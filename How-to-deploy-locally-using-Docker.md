# Overview
This guide details how to establish a local development (DEV) environment for the `whereis-api-v0` project using Docker containers. Designed for developers using Mac and Linux with Docker already installed, this guide focuses on a fresh deployment, requiring minimal initial setup. It just works.

You'll have two healthy containers:

```
local/whereis-api-v0:dev    Up 47 seconds (healthy)   0.0.0.0:8037->8037/tcp  whereis-api-v0
postgres:latest             Up 4 minutes (healthy)    0.0.0.0:5432->5432/tcp  pg-whereis
```

### This process will
- Start the `pg-whereis` database container on port `5432`.
- Initialize the `whereis` database with `whereis_user` access.
- Start the `whereis-api-v0` container on port `8037`.
- Populate the database with two _builtin_ sample tracking numbers:
  - `fdx-012301230123`
  - `sfex-SF0123012301230&phonenum=0123`

---

## Step 1: Setup two containers
### 1. Get the Code
```bash
git clone https://github.com/eagle1-sys/whereis-api-v0

cd whereis-api-v0
```

### 2. Generate Configuration
```bash
make start
```

### 3. Initialize Database Container

Starts container `pg-whereis`
```bash
docker compose up pg-whereis -d
```

Creates the database `whereis`, with default password `_CHANGEME_`
```bash
PGPASSWORD='_CHANGEME_' psql --host=localhost --username=postgres --dbname=whereis \
   -f config/create-whereis-db.sql
```

### 4. Build and Start API Container
```bash
make local
```

---

{{REWRITTEN_CODE}}
## Step 2: Verify Local Deployment

Verify application health and database connection. Expect a 200 OK status.
```bash
curl -I http://localhost:8037/app-health
```

Test the `status` API endpoint with a _builtin_ sample tracking ID.
```bash
curl http://localhost:8037/v0/status/fdx-012301230123
```

Test the `whereis` API, including an authorization header. Use test key `eagle1` to ensure authenticated requests are handled.
```bash
curl http://localhost:8037/v0/whereis/fdx-012301230123 --header 'Authorization: Bearer eagle1'
```

#### Performance Benchmark (Optional)
Benchmark API performance using ApacheBench:
```bash
ab -n1000 -c200 localhost:8037/v0/status/fdx-012301230123
```

Example Output:
```
Requests per second:    3346.18 [#/sec] (mean)
Time per request:       149.424 [ms] (mean)
Time per request:       0.299 [ms] (mean, across all concurrent requests)
Transfer rate:          1212.34 [Kbytes/sec] received
```

---

## Step 3: Post-Deployment Configuration

### Secure Passwords
Change the default database passwords (`_CHANGEME_`) for enhanced security.

1.  **Change database passwords**
    
    Change whereis_user password, replacing the placeholder with your chosen password:
    ```bash
    docker exec -it pg-whereis psql -U postgres -c "ALTER USER whereis_user WITH PASSWORD 'YOUR_DB_PASSWORD';"
    ```

    Change postgres superuser password, replacing the placeholder with your chosen password:
    ```bash
    docker exec -it pg-whereis psql -U postgres -c "ALTER USER postgres WITH PASSWORD 'YOUR_POSTGRES_PASSWORD';"
    ```

2.  **Update config files**

    Modify `.env` and `docker-compose.yaml` to reflect these new `POSTGRES_PASSWORD` and `DB_PASSWORD` values.

3.  **Redeploy both containers**

    ```bash
    make local
    ```

### Configure External API Keys
Edit the `.env` file to set your `FDX` and `SFEX` API keys.
After modification, redeploy the API:
```bash
make local
```

### Run Deno Tests

```bash
deno task test
```

### That is it. Enjoy!
