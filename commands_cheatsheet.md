## GitHub Actions — CI/CD

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: python -m pytest
```

Workflows live in `.github/workflows/` and trigger on events.

## Nginx Basics

Nginx is a high-performance web server and reverse proxy.

### Basic config
```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        root /var/www/html;
        index index.html;
    }

    location /api {
        proxy_pass http://localhost:3000;
    }
}
```

```bash
sudo nginx -t           # Test config
sudo systemctl reload nginx  # Reload
```

## Docker Compose

Define multi-container apps in a single YAML file.

```yaml
# docker-compose.yml
version: '3.8'
services:
  web:
    build: .
    ports:
      - '8080:8080'
    depends_on:
      - db
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```

```bash
docker compose up -d
docker compose logs -f
docker compose down
```


<!-- formatting -->

## Docker Container Lifecycle

```
Created → Running → Paused → Stopped → Removed
```

```bash
docker create --name myapp nginx     # Create
docker start myapp                   # Start
docker pause myapp                   # Pause
docker unpause myapp                 # Unpause
docker stop myapp                    # Stop (SIGTERM)
docker kill myapp                    # Kill (SIGKILL)
docker rm myapp                      # Remove
```

Use `docker exec -it myapp bash` to get a shell inside a running container.

## Docker Networking

### Network drivers
- **bridge** (default) — isolated network on host
- **host** — shares host's network stack
- **none** — no networking
- **overlay** — multi-host (Swarm)

```bash
docker network create mynet
docker run --network mynet --name app1 nginx
docker run --network mynet --name app2 alpine ping app1
```

Containers on the same user-defined bridge can resolve each other by name.

## Essential Linux Commands

```bash
# File operations
ls -la                  # List all with details
cp -r src/ dest/        # Copy directory
mv old.txt new.txt      # Rename/move
rm -rf dir/             # Remove directory
find . -name '*.py'     # Find files

# Text processing
cat file.txt            # Display file
grep -r 'pattern' .     # Search recursively
wc -l file.txt          # Count lines
head -20 file.txt       # First 20 lines
tail -f log.txt         # Follow log file

# System
ps aux                  # List processes
top                     # Process monitor
df -h                   # Disk usage
chmod 755 script.sh     # Set permissions
```

## Docker Images

Images are read-only templates used to create containers.

### Dockerfile example
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

```bash
docker build -t my-app:1.0 .
docker run -p 8080:8080 my-app:1.0
```

Each instruction creates a layer — order matters for cache efficiency.
