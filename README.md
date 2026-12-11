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

## Stage 3: Docker Compose Deployment
**Status: Completed**

The application was deployed as a multi-container environment using Docker Compose.
The Compose configuration is located at:
docker-compose/docker-compose.yml

### Services
The Docker Compose deployment contains five services:

| Service |       Image        |          Purpose          |
|---------|--------------------|---------------------------|
|  vote   |  voting-vote:1.0   |  Voting web application   |
|  result | voting-result:1.0  |  Results web application  |
|  worker | voting-worker:1.0  | Background vote processor |
|  redis  |   redis:7-alpine   |    Temporary vote queue   |
|   db    | postgres:16-alpine | Persistent vote database  |

The three application images are built from the Dockerfiles in the `docker/` directory.

### Network Architecture
Two Docker networks are configured:
**Public Network**
Connected services:
- Vote
- Result
**Private Network**
Connected services:
- Vote
- Result
- Worker
- Redis
- PostgreSQL

Vote and Result are connected to both networks. Worker, Redis, and PostgreSQL are connected only to the private network.
This separates the application entry points from the internal processing and database services.

### Port Mapping

|   Service  | Container Port |   Host Port   |       Access URL      |
|------------|----------------|---------------|-----------------------|
|    Vote    |       80       |      8080     | http://localhost:8080 |
|   Result   |      4000      |      8081     | http://localhost:8081 |
|   Worker   |                |               |   Background service  |
|   Redis    |      6379      | Not published |    Internal network   |
| PostgreSQL |      5432      | Not published |    Internal network   |

Redis and PostgreSQL are not exposed directly on the host.

### Run the Application
Run commands from the repository root.
**Build and Start All Services**
docker compose -f docker-compose/docker-compose.yml up -d --build
**Check Running Services**
docker compose -f docker-compose/docker-compose.yml ps
**View Logs**
docker compose -f docker-compose/docker-compose.yml logs
**Follow Logs**
docker compose -f docker-compose/docker-compose.yml logs -f
**Stop and Remove Containers and Networks**
docker compose -f docker-compose/docker-compose.yml down
**To remove the PostgreSQL named volume as well**
docker compose -f docker-compose/docker-compose.yml down -v
**Warning:** down -v deletes the Compose-managed database volume and its persisted data.

### Access the Applications
After the services are running:
- Vote: http://localhost:8080
- Result: http://localhost:8081
Submit votes through the Vote application and observe the results in the Result application.
