# Server Docker compose file

```yaml
---
services:
  mysql:
    container_name: monitoring-mysql
    image: mysql:latest
    restart: always
    environment:
      TZ: ${TZ:-UTC}
      MYSQL_ROOT_PASSWORD: ${MYSQL_PASSWORD:-RootPassword}
    volumes:
      - ./mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysql", "-h", "127.0.0.1", "-u", "root", "--password=${MYSQL_ROOT_PASSWORD}", "-e", "show databases;"]
      start_period: 10s
      interval: 5s
      timeout: 5s
      retries: 55
    
  memcached:
    container_name: "monitoring-memcached"
    image: memcached
    restart: always
    environment:
      TZ: ${TZ:-UTC}
    command:
      - --conn-limit=1024
      - --memory-limit=32
      - --threads=4
    
  server:
    container_name: "monitoring-server"
    image: "akeb/monitoring:latest"
    restart: always
    environment:
      TZ: ${TZ:-UTC}
      NGINX_PORT: ${NGINX_PORT:-80}
      MYSQL_HOST: mysql
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:-RootPassword}
      MEMCACHED_HOST: ${MEMCACHED_HOST:-memcached}
      PASSWORD_SALT: ${PASSWORD_SALT:-bHchLzC3B99Ss1213127fdw876EDghc2gkDdtg}
    volumes:
      - ./logs/php/:/var/log/php/:rw
      - ./logs/nginx/:/var/log/nginx/:rw
    ports:
      - "${NGINX_PORT:-80}:80"
    depends_on:
      mysql:
        condition: service_healthy
      memcached:
        condition: service_started

```

# Worker docker compose

```yaml
---
services:
    worker:
    container_name: "monitoring-worker"
    image: "akeb/monitoring-worker-go:latest"
    restart: always
    cap_add:
        - NET_RAW
        - NET_ADMIN
    environment:
        - TZ=${TZ:-UTC} # UTC
        - SERVER_HOST=${SERVER_HOST} # Server host https://monitoring.example.com/
        - WORKER_KEY_HASH=${WORKER_KEY_HASH} # Worker hash. Get it from your server
        - DEBUG=${DEBUG:-false} # Debug mode
        - WORKER_THREADS=${WORKER_THREADS:-10} # Worker threads count
        - JOBS_GET_TIMEOUT=${JOBS_GET_TIMEOUT:-10} # How often to request new data from the server (in seconds)
        - PROXY_HOST=${PROXY_HOST:-} # Proxy host
        - PROXY_TYPE=${PROXY_TYPE:-} # Proxy type
        - LOOP_TIMEOUT=${LOOP_TIMEOUT:-200000} # Delay in the processing loop (in milliseconds)
        - RESPONSE_SEND_TIMEOUT=${RESPONSE_SEND_TIMEOUT:-10} # How often to send data to the server (in seconds)
        - LOGS_WRITE_TIMEOUT=${LOGS_WRITE_TIMEOUT:-10} # How often to write logs to the file (in seconds)
```