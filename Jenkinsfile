pipeline {
    agent any

    environment {
        IMAGE_NAME = "sujeetsinghdevops/three-tier-frontend"
        IMAGE_TAG = "v${BUILD_NUMBER}"
        K8S_NAMESPACE = "three-tier-app"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling source code...'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t $IMAGE_NAME:$IMAGE_TAG .
                docker tag $IMAGE_NAME:$IMAGE_TAG $IMAGE_NAME:latest
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                sh '''
                docker push $IMAGE_NAME:$IMAGE_TAG
                docker push $IMAGE_NAME:latest
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                kubectl set image deployment/frontend frontend=$IMAGE_NAME:$IMAGE_TAG -n $K8S_NAMESPACE
                kubectl rollout status deployment/frontend -n $K8S_NAMESPACE
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                kubectl get pods -n $K8S_NAMESPACE
                curl -s http://172.16.106.38:31567
                '''
            }
        }
    }
}
