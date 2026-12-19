# Jenkins CI/CD Pipeline for Example Voting App
## Project Overview
The project uses the Example Voting App, a microservices-based application, to demonstrate automated application building, containerization, image publishing, and deployment to a Kubernetes cluster.

The main goal is to automate the software delivery process and reduce manual deployment tasks.

## Architecture
The application consists of the following services:

|   Service  |    Technology     |          Purpose         |
|------------|-------------------|--------------------------|
|    Vote    |   Python / Flask  |   Collects user votes    |
|    Redis   |       Redis       |   Stores incoming votes  |
|   Worker   |     C# / .NET     |     Processes votes      |
| PostgreSQL |    PostgreSQL     | Stores processed results |
|   Result   | Node.js / Express |  Displays voting results |

## Technologies Used
- **Jenkins:** CI/CD automation.
- **Git & GitHub:** Source code management.
- **Docker:** Application containerization.
- **Docker Hub:** Container image registry.
- **Kubernetes:** Container orchestration.
- **Minikube:** Local Kubernetes cluster.
- **Linux & Bash:** Pipeline execution and automation.

## CI/CD Pipeline
The Jenkins pipeline automates the application delivery process through the following stages:

### 1. Checkout
- Clones the source code from GitHub.
- Retrieves the latest commit.
- Generates a Docker image tag based on the Git commit hash.

### 2. Validate
- Checks the required project files.
- Validates the repository changes using git diff --check.
- Validates Kubernetes manifests using kubectl apply --dry-run=client.

### 3. Build Images
Builds Docker images for the three application services:
- Vote
- Result
- Worker

Each image is built using its corresponding Dockerfile.

### 4. Push Images
- Authenticates with Docker Hub using Jenkins Credentials.
- Tags images using the Git commit hash.
- Pushes the application images to Docker Hub.
- Logs out after completing the push operation.

Docker Hub repositories:
- ziadelmelegy/voting-vote
- ziadelmelegy/voting-result
- ziadelmelegy/voting-worker

### 5. Deploy to Kubernetes
- Updates the application deployments in the Kubernetes cluster.
- Deploys the newly built images.
- Uses the voting-app namespace.
- Updates the Vote, Result, and Worker deployments.

### 6. Verify Deployment
- Checks Kubernetes rollout status.
- Verifies that application deployments are ready.
- Checks the running Pods and Kubernetes Services.

## Improvements
- Configure GitHub Webhooks for event-driven pipeline execution.

**Repository:** [jenkins-project](https://github.com/ziad-elmelegy/jenkins-project)