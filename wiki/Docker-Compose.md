# Docker Compose

The project uses Docker Compose for multi-container orchestration with two configuration files: one for development and one for production.

## Development Configuration (`docker-compose.yml`)

```yaml
version: "3.0"
services:
  dockerapp:
    build: .
    ports:
      - "5000:5000"
    depends_on:
      - redis
  redis:
    image: redis:3.2.0
```

### Services

#### `dockerapp` Service

| Property | Value | Description |
|----------|-------|-------------|
| `build` | `.` | Builds the image from the Dockerfile in the current directory |
| `ports` | `5000:5000` | Maps host port 5000 to container port 5000 |
| `depends_on` | `redis` | Ensures Redis starts before the application |

#### `redis` Service

| Property | Value | Description |
|----------|-------|-------------|
| `image` | `redis:3.2.0` | Uses the official Redis 3.2.0 image from Docker Hub |

### Usage

```bash
# Start in detached mode
docker-compose up -d

# Start with build (rebuild images)
docker-compose up -d --build

# View logs
docker-compose logs -f

# Stop and remove containers
docker-compose down

# Stop, remove containers, and remove volumes
docker-compose down -v
```

## Production Configuration (`prod.yml`)

```yaml
version: "3.0"
services:
  dockerapp:
    image: jleetutorial/dockerapp
    ports:
      - "5000:5000"
    depends_on:
      - redis
  redis:
    image: redis:3.2.0
```

### Differences from Development

| Aspect | Development | Production |
|--------|------------|------------|
| Image Source | `build: .` (local build) | `image: jleetutorial/dockerapp` (pre-built from registry) |
| Use Case | Local development and testing | Deployment to servers |

### Usage

```bash
# Start production stack
docker-compose -f prod.yml up -d

# Stop production stack
docker-compose -f prod.yml down
```

## Networking

Docker Compose automatically creates a default network for the services. Both `dockerapp` and `redis` are connected to this network, allowing them to communicate using their service names as hostnames.

```
dockerapp  ──(redis:6379)──>  redis
```

The Flask application connects to Redis using `host='redis'`, which Docker's internal DNS resolves to the Redis container's IP address.

## `depends_on` Behavior

The `depends_on` directive ensures that the `redis` container is **started** before `dockerapp`. However, it does **not** wait for Redis to be "ready" (accepting connections). In most cases, Redis starts quickly enough that this is not an issue.

> **Tip:** For more robust startup ordering, consider adding a health check or using a wait script (e.g., [wait-for-it](https://github.com/vishnubob/wait-for-it)).

## Compose Version

Both files use Compose file format version `3.0`, which is compatible with Docker Engine 1.13.0+ and supports Docker Swarm mode features.
