# Architecture Overview

## System Architecture

The dockerapp project follows a simple two-tier architecture with a web frontend and a Redis backend data store.

```
┌──────────────────────────────────────────────────┐
│                  Docker Network                   │
│                                                   │
│  ┌─────────────────────┐  ┌────────────────────┐ │
│  │   dockerapp (Flask)  │  │   redis (Redis)    │ │
│  │                      │  │                    │ │
│  │  - Python 3.5        │  │  - Redis 3.2.0     │ │
│  │  - Flask 0.11.1      │  │  - Port 6379       │ │
│  │  - Port 5000         │──│  - In-memory store │ │
│  │  - Jinja2 templates  │  │                    │ │
│  │  - Non-root user     │  │                    │ │
│  └──────────┬───────────┘  └────────────────────┘ │
│             │                                     │
└─────────────┼─────────────────────────────────────┘
              │
              │ Port 5000
              ▼
        ┌───────────┐
        │  Browser   │
        │  (Client)  │
        └───────────┘
```

## Components

### 1. Flask Web Application (`dockerapp`)

The primary service that handles HTTP requests and renders the UI.

- **Runtime:** Python 3.5 on Alpine Linux base
- **Framework:** Flask 0.11.1
- **Port:** 5000 (mapped to host)
- **User:** Runs as non-root `admin` user for security
- **Responsibilities:**
  - Serve the HTML form interface
  - Handle GET and POST requests
  - Interact with Redis for data storage and retrieval

### 2. Redis Data Store (`redis`)

The backend key-value store used for caching and persistence.

- **Image:** Official Redis 3.2.0
- **Port:** 6379 (internal only, not exposed to host)
- **Responsibilities:**
  - Store key-value pairs
  - Provide fast in-memory data access
  - Initialize with a default key (`1` → `"one"`)

## Data Flow

### Save Operation
```
Browser → POST /  →  Flask app  →  Redis SET(key, value)
                        ↓
                  Render template
                        ↓
                  HTML response → Browser
```

### Load Operation
```
Browser → POST /  →  Flask app  →  Redis GET(key)
                        ↓
                  Render template with cached value
                        ↓
                  HTML response → Browser
```

## Networking

Docker Compose creates an internal network that allows the `dockerapp` service to communicate with the `redis` service using the hostname `redis`. The Flask application connects to Redis at `redis:6379`.

Only port 5000 is exposed to the host machine, keeping Redis isolated within the Docker network.

## Security Considerations

- The application runs as a non-root `admin` user inside the container
- Redis is not exposed to the host network (only accessible within Docker's internal network)
- The container follows the principle of least privilege
