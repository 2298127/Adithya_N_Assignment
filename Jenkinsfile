pipeline {
  agent any
  environment {
    REGISTRY            = "docker.io/adithyan2298127"
    IMAGE_NAME          = "hello-web"
    K8S_NAMESPACE       = "staging"
    DEPLOYMENT_NAME     = "hello-web"
    DOCKER_CREDENTIALS  = "DOCKERHUB_CRED"
    KUBECONFIG_CRED     = "KUBECONFIG_STAGING"
  }
  options { timestamps(); ansiColor('xterm') }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build image') {
      steps {
        sh '''
          set -euxo pipefail
          docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} \
                       -t ${REGISTRY}/${IMAGE_NAME}:latest .
        '''
      }
    }

    stage('Smoke Test') {
      steps {
        sh '''
          set -euxo pipefail
          cid=$(docker run -d --rm -p 18080:8080 ${REGISTRY}/${IMAGE_NAME}:latest)
          trap 'docker ps -q --filter id=$cid | xargs -r docker stop' EXIT
          for i in $(seq 1 10); do
            if curl -fsS http://localhost:18080/ | grep -q "Hello, World!"; then
              echo "Smoke test passed"; break;
            fi
            sleep 2
          done
        '''
      }
    }

    stage('Push image') {
      steps {
        withCredentials([usernamePassword(credentialsId: env.DOCKER_CREDENTIALS, usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh '''
            set -euxo pipefail
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
            docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
            docker push ${REGISTRY}/${IMAGE_NAME}:latest
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        withCredentials([file(credentialsId: env.KUBECONFIG_CRED, variable: 'KUBECONFIG')]) {
          sh '''
            set -euxo pipefail
            kubectl apply -f k8s/namespace.yaml
            kubectl -n ${K8S_NAMESPACE} apply -f k8s/service.yaml
            kubectl -n ${K8S_NAMESPACE} apply -f k8s/deployment.yaml
            kubectl -n ${K8S_NAMESPACE} set image deployment/${DEPLOYMENT_NAME} ${DEPLOYMENT_NAME}=${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
            kubectl -n ${K8S_NAMESPACE} rollout status deployment/${DEPLOYMENT_NAME} --timeout=120s
          '''
        }
      }
    }
  }

  post {
    failure {
      script {
        echo 'Deploy failed — rolling back...'
        withCredentials([file(credentialsId: env.KUBECONFIG_CRED, variable: 'KUBECONFIG')]) {
          sh 'kubectl -n ${K8S_NAMESPACE} rollout undo deployment/${DEPLOYMENT_NAME} || true'
        }
      }
    }
    always {
      sh 'docker logout || true'
    }
  }
}