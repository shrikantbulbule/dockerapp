# CI/CD Pipeline

The project uses **CircleCI** for continuous integration and continuous deployment. The pipeline automatically builds, tests, and deploys the Docker image on every commit.

## Configuration (`.circleci/config.yml`)

```yaml
version: 2
jobs:
  build:
    working_directory: /dockerapp
    docker:
      - image: docker:17.05.0-ce-git
    steps:
      - checkout
      - setup_remote_docker
      - run:
          name: Install dependencies
          command: |
            apk add --no-cache py-pip=9.0.0-r1
            pip install docker-compose==1.15.0
      - run:
          name: Run tests
          command: |
            docker-compose up -d
            docker-compose run dockerapp python test.py
      - deploy:
          name: Push application Docker image
          command: |
            docker login -e $DOCKER_HUB_EMAIL -u $DOCKER_HUB_USER_ID -p $DOCKER_HUB_PWD
            docker tag dockerapp_dockerapp $DOCKER_HUB_USER_ID/dockerapp:$CIRCLE_SHA1
            docker tag dockerapp_dockerapp $DOCKER_HUB_USER_ID/dockerapp:latest
            docker push $DOCKER_HUB_USER_ID/dockerapp:$CIRCLE_SHA1
            docker push $DOCKER_HUB_USER_ID/dockerapp:latest
```

## Pipeline Stages

### 1. Environment Setup

```yaml
working_directory: /dockerapp
docker:
  - image: docker:17.05.0-ce-git
```

- Uses the `docker:17.05.0-ce-git` image as the CI executor (Docker-in-Docker with Git support)
- Sets `/dockerapp` as the working directory

### 2. Checkout & Docker Setup

```yaml
steps:
  - checkout
  - setup_remote_docker
```

- **`checkout`**: Clones the repository into the working directory
- **`setup_remote_docker`**: Provisions an isolated Docker engine for running Docker commands (required in CircleCI for Docker builds)

### 3. Install Dependencies

```yaml
- run:
    name: Install dependencies
    command: |
      apk add --no-cache py-pip=9.0.0-r1
      pip install docker-compose==1.15.0
```

Installs `pip` and `docker-compose` inside the Alpine-based CI container so that Docker Compose commands can be used.

### 4. Run Tests

```yaml
- run:
    name: Run tests
    command: |
      docker-compose up -d
      docker-compose run dockerapp python test.py
```

1. Starts the full stack (Flask app + Redis) in detached mode
2. Runs the test suite (`test.py`) inside a new container instance of the `dockerapp` service

### 5. Deploy (Push to Docker Hub)

```yaml
- deploy:
    name: Push application Docker image
    command: |
      docker login -e $DOCKER_HUB_EMAIL -u $DOCKER_HUB_USER_ID -p $DOCKER_HUB_PWD
      docker tag dockerapp_dockerapp $DOCKER_HUB_USER_ID/dockerapp:$CIRCLE_SHA1
      docker tag dockerapp_dockerapp $DOCKER_HUB_USER_ID/dockerapp:latest
      docker push $DOCKER_HUB_USER_ID/dockerapp:$CIRCLE_SHA1
      docker push $DOCKER_HUB_USER_ID/dockerapp:latest
```

This step:
1. Logs into Docker Hub using environment variables
2. Tags the built image with **two tags**:
   - `$CIRCLE_SHA1` — the Git commit SHA (for version tracking)
   - `latest` — the most recent build
3. Pushes both tagged images to Docker Hub

### Dual-Tagging Strategy

| Tag | Purpose | Example |
|-----|---------|---------|
| `$CIRCLE_SHA1` | Immutable version identifier tied to a specific commit | `abc123def/dockerapp:a1b2c3d` |
| `latest` | Always points to the most recent build | `abc123def/dockerapp:latest` |

This allows rollbacks to specific versions while keeping a convenient `latest` tag for deployments.

## Required Environment Variables

These must be configured in the CircleCI project settings:

| Variable | Description |
|----------|-------------|
| `DOCKER_HUB_EMAIL` | Docker Hub account email |
| `DOCKER_HUB_USER_ID` | Docker Hub username |
| `DOCKER_HUB_PWD` | Docker Hub password or access token |

## Pipeline Flow Diagram

```
Git Push
   │
   ▼
┌─────────────┐
│   Checkout   │
│   + Docker   │
│    Setup     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Install    │
│   pip &      │
│   compose    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Build &    │
│   Start      │
│   Containers │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Run Tests  │
│  (test.py)   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Tag &      │
│   Push to    │
│   Docker Hub │
└─────────────┘
```
