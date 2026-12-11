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

## Project Status
**Current Stage:** Initial Application Source
The repository currently contains the application source code only.
