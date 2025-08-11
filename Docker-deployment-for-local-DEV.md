# Deployment process

- Keep it simple.
- We are sharing the exact process how we at Eagle1 is doing it. 

## Deployment 1: DEV - Local with Docker

## Concepts

1. Use most defaults to start two containers. 
2. Minimal changes to the config. It just works.
```
Postgress admin
	user: postgres
	password: <pick one and remember it>

whereis database
	user: whereis_user
	pass: <pick one and remember it>
```

3. Tweak later


## Steps

### (1) Get code
```
git clone https://github.com/eagle1-sys/whereis-api-v0

cd whereis-api-v0

git checkout jduan00-easy-deployment
```


### (2) Setup config files
```
make help

make start
```

Change these files
```
docker-compose.yaml (postgres admin password)
	POSTGRES_PASSWORD: _CHANGEME_

.env (pg-whereis database password)
	DB_PASSWORD=_CHANGEME_

whereis-db-init.sql (pg-whereis database password)
    CREATE USER whereis_user WITH PASSWORD '_CHANGEME_';
```

### (3) setup pg-whereis container and initial data
```shell
docker compose up pg-whereis -d

docker ps | grep pg-whereis

psql -h localhost -U postgres -f whereis-db-init.sql whereis
```

### (4) build whereis-api container and run it
```shell
make local

docker ps | grep whereis

(both should be healthy)

b74eb1ca7ef9   local/whereis-api-v0:dev    Up 47 seconds (healthy)   0.0.0.0:8037->8037/tcp  whereis-api-v0
729ce66ad727   postgres:latest             Up 4 minutes (healthy)    0.0.0.0:5432->5432/tcp  pg-whereis
```

### (5) Test
```
docker stats

  CONTAINER ID   NAME             CPU %     MEM USAGE / LIMIT    MEM %     NET I/O           BLOCK I/O         PIDS 
  2380d6d92d72   whereis-api-v0   0.00%     61.11MiB / 3.82GiB   1.56%     24.7kB / 5.94kB   5.48MB / 36.9kB   4 
  fa87925ff3d1   pg-whereis       0.01%     47.3MiB / 3.82GiB    1.21%     46.2kB / 23.6kB   42.6MB / 60.6MB   7 
```

```shell
curl -I http://localhost:8037/app-health

curl http://localhost:8037/v0/status/fdx-012301230123

curl "http://localhost:8037/v0/status/sfex-SF0123012301230?phonenum=0123"
```

```
ab -n 1000 -c200 localhost:8037/v0/status/fdx-012301230123

	Requests per second:    3276.28 [#/sec] (mean)
	Time per request:       152.612 [ms] (mean)
	Time per request:       0.305 [ms] (mean, across all concurrent requests)
	Transfer rate:          1187.01 [Kbytes/sec] received
```


### (6) Other work
Edit `.env`
- Setup API keys for FDX and SFEX
- Need to deploy again with `make local`

Deno tests
```
deno task test
```