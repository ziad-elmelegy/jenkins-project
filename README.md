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
**Verify Images**
docker images

## Stage 3: Docker Compose Deployment
**Status: Completed**
The application was deployed as a multi-container environment using Docker Compose.
The Compose configuration is located at: docker-compose/docker-compose.yml

### Services
| Service |       Image        |          Purpose          |
|---------|--------------------|---------------------------|
|  vote   |  voting-vote:1.0   |  Voting web application   |
|  result | voting-result:1.0  |  Results web application  |
|  worker | voting-worker:1.0  | Background vote processor |
|  redis  |   redis:7-alpine   |    Temporary vote queue   |
|   db    | postgres:16-alpine | Persistent vote database  |

The three application images are built from the Dockerfiles in the `docker/` directory.

### Network Architecture
**Public Network**
**Private Network**
Vote and Result are connected to both networks. Worker, Redis, and PostgreSQL are connected only to the private network.
This separates the application entry points from the internal processing and database services.

### Run the Application
**Build and Start All Services** docker compose -f docker-compose/docker-compose.yml up -d --build
**Check Running Services** docker compose -f docker-compose/docker-compose.yml ps
**View Logs** docker compose -f docker-compose/docker-compose.yml logs
**Follow Logs** docker compose -f docker-compose/docker-compose.yml logs -f
**Stop and Remove Containers and Networks** docker compose -f docker-compose/docker-compose.yml down
**To remove the PostgreSQL named volume as well** docker compose -f docker-compose/docker-compose.yml down -v

### Access the Applications
- Vote: http://localhost:8080
- Result: http://localhost:8081

## Stage 3: Deploy the application on Kubernetes (Minikube)
Kubernetes manages the application containers through Deployments, Services, ConfigMaps, Secrets, and PersistentVolumeClaims.
The Secret manifest is intentionally uploaded to Github.

## Deployment Instructions
**Load Application Images**
Load the locally built application images into Minikube:
minikube image load voting-vote:1.0
minikube image load voting-worker:1.0
minikube image load voting-result:1.0

**Verify the image:** minikube image ls
**Create Namespace** kubectl apply -f kubernetes/namespace.yml
**Verify** kubectl get namespaces
**Apply ConfigMap** kubectl apply -f kubernetes/configmap.yml
**Deploy Redis** kubectl apply -f kubernetes/redis/
**Deploy PostgreSQL**
kubectl apply -f kubernetes/db/pvc.yml
kubectl apply -f kubernetes/db/deployment.yml
kubectl apply -f kubernetes/db/service.yml
**Deploy Vote Service** kubectl apply -f kubernetes/vote/
**Deploy Worker** kubectl apply -f kubernetes/worker/
**Deploy Result Service** kubectl apply -f kubernetes/result/

## Accessing the Application
minikube service vote -n voting-app --url
minikube service result -n voting-app --url
The Vote interface is exposed through NodePort `30080`, and the Result interface through NodePort `30081`.

## Verification & Testing
**Check Pods** kubectl get pods -n voting-app -o wide
**Check Deployments** kubectl get deployments -n voting-app
**Check Services** kubectl get services -n voting-app
**Check PersistentVolumeClaims** kubectl get pvc -n voting-app
**Inspect Application Logs**
kubectl logs deployment/vote -n voting-app
kubectl logs deployment/redis -n voting-app
kubectl logs deployment/worker -n voting-app
kubectl logs deployment/db -n voting-app
kubectl logs deployment/result -n voting-app
**Test Redis Connectivity**
kubectl exec deployment/redis -n voting-app -- redis-cli ping
Expected output:
PONG
**Test PostgreSQL Connectivity** kubectl exec deployment/db -n voting-app -- pg_isready -U postgres -d postgres
**Inspect Database Tables** kubectl exec deployment/db -n voting-app -- psql -U postgres -d postgres -c "\dt"
**Inspect Voting Records** kubectl exec deployment/db -n voting-app -- psql -U postgres -d postgres -c "SELECT * FROM votes;"

## Persistence Testing
PostgreSQL data is stored using a PersistentVolumeClaim.
To test persistence:
1. Submit some votes through the Vote interface.
2. Inspect the records in PostgreSQL.
3. Delete the PostgreSQL Pod:   kubectl delete pod -l app=db -n voting-app
4. Wait for Kubernetes to create a replacement Pod:  kubectl get pods -n voting-app -w
5. Query the database again: kubectl exec deployment/db -n voting-app -- psql -U postgres -d postgres -c "SELECT * FROM votes;"
The previously stored records should still exist.

## Kubernetes Cleanup
To remove the application resources:
kubectl delete namespace voting-app
