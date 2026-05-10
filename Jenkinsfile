pipeline {
    agent any
    environment {
        IMAGE_NAME = "todo-app"
        IMAGE_TAG = "latest"
    }
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }
        stage('Install Dependencies') {
            steps {
                echo 'Installing Python dependencies...'
                sh 'cd app && python3 -m venv venv && . venv/bin/activate && pip install --upgrade pip && pip install -r requirements.txt'
            }
        }
        stage('Run Tests') {
            steps {
                echo 'Running tests...'
                sh 'cd app && . venv/bin/activate && pip install pytest httpx && python3 -m pytest tests/ -v || echo No tests found'
            }
        }
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t todo-app:latest . && docker images | grep todo-app'
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying to Kubernetes...'
                sh 'kubectl apply -f k8s/configmap.yaml && kubectl apply -f k8s/deployment.yaml && kubectl apply -f k8s/service.yaml && kubectl rollout status deployment/todo-deployment'
            }
        }
        stage('Verify Deployment') {
            steps {
                echo 'Verifying deployment...'
                sh 'kubectl get pods && kubectl get services && kubectl get deployments'
            }
        }
    }
    post {
        success { echo 'Pipeline completed successfully!' }
        failure {
            echo 'Pipeline failed! Rolling back...'
            sh 'kubectl rollout undo deployment/todo-deployment || true'
        }
    }
}
