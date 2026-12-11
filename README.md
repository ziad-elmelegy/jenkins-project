# Example Voting App – DevOps Project
A multi-service voting application that will be used to demonstrate a DevOps project including containerization, orchestration, and monitoring.

## Project Overview
This repository contains the application source code for the Example Voting App.
The application allows users to vote between two options and displays the voting results in real time.
The project is based on the official Docker Sample:
[Docker Example Voting App](https://github.com/dockersamples/example-voting-app)

## Application Architecture
The application consists of five main components:
|  Component |   Technology   |                 Responsibility                  |
|------------|----------------|-------------------------------------------------|
|    Vote    | Python / Flask |          Provides the voting interface          |
|   Redis    |     Redis      |        Temporarily stores incoming votes        |
|   Worker   |      .NET      | Processes votes and stores them in the database |
| PostgreSQL |   PostgreSQL   |                Stores voting data               |
|   Result   |     Node.js    |           Displays the voting results           |

## Project Roadmap
The project will be developed incrementally through the following stages:
- [x] Stage 1: Add the original application source code.
- [ ] Stage 2: Containerize application services using Docker.
- [ ] Stage 3: Deploy the application using Docker Compose.
- [ ] Stage 4: Deploy the application on Kubernetes (Minikube).
- [ ] Stage 5: Implement monitoring using Prometheus.
- [ ] Stage 6: Build monitoring dashboards using Grafana.

## Project Goals
The main goal is to gain practical experience with DevOps tools and workflows by taking an existing multi-service application and progressively implementing:
- Containerization and image optimization.
- Multi-container application deployment.
- Kubernetes workloads and networking.
- Monitoring and observability.

# Implementation Stages
## Stage 1: Initial Application Source
**Status: Completed**
The original application source code was added to the repository.
Included components:
- Vote application.
- Result application.
- Worker application.
- Seed data utilities.
No custom Dockerfiles or deployment configurations were included at this stage.

## Stage 2: Dockerization
**Status: Completed**
Each application service was containerized using a dedicated Dockerfile.

### Dockerfiles
| Service|        Dockerfile        |             Base Image            |
|--------|--------------------------|-----------------------------------|
|  Vote  |  docker/vote/Dockerfile  |          python:3.12-slim         |
| Result | docker/result/Dockerfile |       node:22-bookworm-slim       |
| Worker | docker/worker/Dockerfile | .NET SDK 7.0 and .NET Runtime 7.0 |
Redis and PostgreSQL use their official Docker images. No custom Dockerfiles are required for these services.

### Build Docker Images
**Build Vote Image**
docker build -f docker/vote/Dockerfile -t voting-vote:1.0 .
**Build Result Image**
docker build -f docker/result/Dockerfile -t voting-result:1.0 .
**Build Worker Image**
docker build -f docker/worker/Dockerfile -t voting-worker:1.0 .
### Verify Images
docker images
The following application images are available locally:
- voting-vote:1.0
- voting-result:1.0
- voting-worker:1.0

### Current Containerization Design
- Vote runs on container port `80`.
- Result runs on container port `4000`.
- Worker runs as a background process without an HTTP port.
- Redis and PostgreSQL are external dependencies and will use official images.
- Application services communicate with Redis and PostgreSQL through Docker networking.

# Project Status
**Current Stage: Stage 2 – Dockerization Completed**
The three application services have dedicated Dockerfiles, and their Docker images have been built locally.