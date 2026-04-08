# Dockerapp Wiki

Welcome to the **dockerapp** wiki! This project is a containerized Python web application built with Flask and Redis, demonstrating Docker orchestration, CI/CD pipelines, and basic key-value storage patterns.

## Table of Contents

- [[Home]] - This page
- [[Getting Started]] - How to set up and run the project
- [[Architecture Overview]] - System design and component interactions
- [[Application Code]] - Flask application and Redis integration details
- [[Docker Configuration]] - Dockerfile and container setup
- [[Docker Compose]] - Local development and production orchestration
- [[CI/CD Pipeline]] - CircleCI automated build, test, and deploy
- [[Testing]] - Unit tests and testing strategy
- [[API Reference]] - Web endpoints and form actions
- [[Troubleshooting]] - Common issues and solutions

## Project Overview

**dockerapp** is an educational reference implementation that demonstrates:

- Building a Python web application with Flask
- Using Redis as a key-value cache/store
- Containerizing applications with Docker
- Orchestrating multi-container setups with Docker Compose
- Automating CI/CD with CircleCI
- Container security best practices (non-root user)

## Quick Links

| Resource | Description |
|----------|-------------|
| [Dockerfile](../blob/master/Dockerfile) | Container build specification |
| [docker-compose.yml](../blob/master/docker-compose.yml) | Local dev orchestration |
| [app/app.py](../blob/master/app/app.py) | Main Flask application |
| [.circleci/config.yml](../blob/master/.circleci/config.yml) | CI/CD pipeline |

## Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| Python | 3.5 | Application runtime |
| Flask | 0.11.1 | Web framework |
| Redis | 3.2.0 | Key-value data store |
| Docker | - | Containerization |
| Docker Compose | 3.0 | Multi-container orchestration |
| CircleCI | 2 | CI/CD automation |
