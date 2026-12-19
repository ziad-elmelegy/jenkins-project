pipeline {

  agent any
  
  options {
    timestamps()
    disableConcurrentBuilds()
    skipDefaultCheckout(true)
  }
  
  environment {
    DOCKERHUB_USERNAME = 'ziadelmelegy'
    K8S_NAMESPACE = 'voting-app'
  }
  
  stages {
  
    stage('Checkout') {
      steps {

        checkout scm
  
        script {
          env.IMAGE_TAG = sh(
            script: 'git rev-parse --short=12 HEAD',
            returnStdout: true
          ).trim()
          echo "Building images for commit: ${env.IMAGE_TAG}"
        }
      }
    }
  
    stage('Validate') {
      steps {
        sh '''
          set -eu

          echo "Checking required files..."
          test -f docker/vote/Dockerfile
          test -f docker/result/Dockerfile
          test -f docker/worker/Dockerfile
          test -d kubernetes/

          echo "Checking Git whitespace error..."
          git diff --check

          echo "Validating Kubernetes manifests..."
          kubectl apply --dry-run=client -R -f kubernetes/

          echo "Validation completed."
        '''
      }
    }

    stage('Build Images') {
      steps {
        sh '''
          set -eu

          docker build -f docker/vote/Dockerfile -t "$DOCKERHUB_USERNAME/voting-vote:$IMAGE_TAG" .
          docker build -f docker/result/Dockerfile -t "$DOCKERHUB_USERNAME/voting-result:$IMAGE_TAG" .
          docker build -f docker/worker/Dockerfile -t "$DOCKERHUB_USERNAME/voting-worker:$IMAGE_TAG" .

          echo "Checking Docker images..."
          for image in "$DOCKERHUB_USERNAME/voting-vote:$IMAGE_TAG docker image inspect "$DOCKERHUB_USERNAME/voting-result:$IMAGE_TAG "$DOCKERHUB_USERNAME/voting-worker:$IMAGE_TAG >/dev/null
          do
            echo "Inspecting: $image"
            docker image inspect "$iamge" --format '{{.Id}}'
          done
        '''
      }
    }

    stage('Push Images') {
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: '100',
            usernameVariable: 'DOCKERHUB_USER',
            passwordVariable: 'DOCKERHUB_TOKEN'
          )
        ]) {
          sh '''
            set -eu

            if [ "$DOCKER_USER" != "$DOCKER_USERNAME" ]; then
              echo "Docker Hub username does not match Jenkins configuration."
              exit 1
            fi

            echo "$DOCKERHUB_TOKEN" | docker login --username "$DOCKERHUB_USER" --password-stdin

            docker push "$DOCKERHUB_USERNAME/voting-vote:$IMAGE_TAG"
            docker push "$DOCKERHUB_USERNAME/voting-result:$IMAGE_TAG"
            docker push "$DOCKERHUB_USERNAME/voting-worker:$IMAGE_TAG"

            docker logout
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        sh '''
          set -eu

          echo "Updating Vote deployment..."
          kubectl set image deployment/vote-deploy vote-con="${DOCKERHUB_USERNAME}/voting-vote:${IMAGE_TAG}" -n "$K8S_NAMESPACE"

          echo "Updating Result deployment..."
          kubectl set image deployment/result-deploy result-con="${DOCKERHUB_USERNAME}/voting-result:${IMAGE_TAG}" -n "$K8S_NAMESPACE"

          echo "Updating Worker deployment..."
          kubectl set image deployment/worker-deploy worker-con="${DOCKERHUB_USERNAME}/voting-worker:${IMAGE_TAG}" -n "$K8S_NAMESPACE"
        '''
      }
    }

    stage('Verify Deployment') {
      steps {
        sh '''
          set -eu

          kubectl rollout status deployment/vote-deploy -n "$K8S_NAMESPACE" --timeout=180s
          kubectl rollout status deployment/result-deploy -n "$K8S_NAMESPACE" --timeout=180s
          kubectl rollout status deployment/worker-deploy -n "$K8S_NAMESPACE" --timeout=180s

          echo "Final deployment status"
          kubectl get deployments -n "$K8S_NAMESPACE"

          echo "Final pods status"
          kubectl get pods -n "$K8S_NAMESPACE"

          echo "Final services status"
          kubectl get services -n "$K8S_NAMESPACE"
        '''
      }
    }
  }

  post {
    success {
      echo "CI/CD Pipeline completed successfully."
      echo "Deployed image tag: ${env.IMAGE_TAG}"
    }

    failure {
      echo "Pipeline failed. Check the failed stage in Jenkins Console Output."
    }

    always {
      sh 'docker logout >/dev/null 2>&1 || true'
    }
  }
}