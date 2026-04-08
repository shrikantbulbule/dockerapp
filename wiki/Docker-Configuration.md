# Docker Configuration

## Dockerfile

The `Dockerfile` defines how the application container is built.

```dockerfile
FROM python:3.5
RUN pip install Flask==0.11.1 redis==2.10.5
RUN useradd -ms /bin/bash admin
USER admin
COPY app /app
WORKDIR /app
CMD ["python", "app.py"]
```

### Layer-by-Layer Breakdown

#### Base Image

```dockerfile
FROM python:3.5
```

Uses the official Python 3.5 image as the base. This provides a full Python runtime with pip pre-installed.

#### Dependency Installation

```dockerfile
RUN pip install Flask==0.11.1 redis==2.10.5
```

Installs the exact versions of the required Python packages:

| Package | Version | Purpose |
|---------|---------|---------|
| Flask | 0.11.1 | Web framework for HTTP handling and templating |
| redis | 2.10.5 | Python client library for Redis communication |

> **Note:** Pinning exact versions ensures reproducible builds.

#### Security: Non-Root User

```dockerfile
RUN useradd -ms /bin/bash admin
USER admin
```

- Creates a system user called `admin` with a home directory (`-m`) and bash shell (`-s /bin/bash`)
- Switches to the `admin` user for all subsequent commands
- **Why?** Running containers as non-root is a Docker security best practice. It limits the potential damage if the container is compromised.

#### Application Copy

```dockerfile
COPY app /app
WORKDIR /app
```

- Copies the `app/` directory from the build context into `/app` inside the container
- Sets `/app` as the working directory for the container

#### Entry Point

```dockerfile
CMD ["python", "app.py"]
```

Defines the default command to run when the container starts. Uses the exec form (JSON array) which is preferred over the shell form for signal handling.

## Image Build

To build the image manually:

```bash
docker build -t dockerapp .
```

### Build Context

The build context includes all files in the repository root. The `COPY app /app` instruction only copies the `app/` directory, so other files (like `docker-compose.yml`, `README.md`) are not included in the final image.

## Best Practices Demonstrated

| Practice | Implementation |
|----------|---------------|
| Pinned dependencies | `Flask==0.11.1 redis==2.10.5` |
| Non-root execution | `useradd admin` + `USER admin` |
| Exec form CMD | `CMD ["python", "app.py"]` |
| Minimal COPY | Only the `app/` directory is copied |
| Explicit base image version | `python:3.5` |

## Potential Improvements

- Add a `.dockerignore` file to reduce build context size
- Use a multi-stage build for smaller final images
- Use `requirements.txt` for dependency management
- Consider using `python:3.5-slim` or `python:3.5-alpine` for a smaller base image
- Add `EXPOSE 5000` to document the exposed port
- Add health check with `HEALTHCHECK` instruction
