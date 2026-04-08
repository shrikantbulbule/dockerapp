# Getting Started

This guide walks you through setting up and running the dockerapp project on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

- [Docker](https://docs.docker.com/get-docker/) (17.05+ recommended)
- [Docker Compose](https://docs.docker.com/compose/install/) (1.15+ recommended)
- [Git](https://git-scm.com/downloads)

## Clone the Repository

```bash
git clone https://github.com/shrikantbulbule/dockerapp.git
cd dockerapp
```

## Running with Docker Compose (Development)

The easiest way to get the application running is with Docker Compose:

```bash
docker-compose up -d
```

This command will:
1. Build the Docker image for the Flask application
2. Pull the Redis 3.2.0 image
3. Start both containers with proper networking
4. Expose the application on port **5000**

### Access the Application

Open your browser and navigate to:

```
http://localhost:5000
```

You should see the key-value lookup service UI with two text fields and two buttons (load/save).

## Running in Production Mode

For production deployments, use the production compose file:

```bash
docker-compose -f prod.yml up -d
```

> **Note:** The production configuration uses a pre-built image (`jleetutorial/dockerapp`) instead of building from the local Dockerfile.

## Stopping the Application

```bash
docker-compose down
```

## Building the Docker Image Manually

If you want to build the image separately:

```bash
docker build -t dockerapp .
```

## Running Without Docker Compose

You can also run the containers individually:

```bash
# Start Redis
docker run -d --name redis redis:3.2.0

# Build and start the app (linked to Redis)
docker build -t dockerapp .
docker run -d --name dockerapp --link redis:redis -p 5000:5000 dockerapp
```

## Next Steps

- Learn about the [[Architecture Overview]]
- Understand the [[Application Code]]
- Explore the [[Docker Configuration]]
