# Todo App - DevOps Assignment (Opstree Solutions)

## Architecture Overview
GitHub -> Jenkins CI/CD Pipeline -> Docker Build -> Kubernetes (Minikube) -> Prometheus + Grafana

## Tech Stack
- Backend: Python FastAPI
- Database: SQLite
- Container: Docker multi-stage non-root user optimized 88MB
- Orchestration: Kubernetes on Minikube
- CI/CD: Jenkins WAR file
- Monitoring: Prometheus + Grafana kube-prometheus-stack

## Project Structure
- app/main.py - FastAPI application
- app/requirements.txt - Python dependencies
- app/tests/test_main.py - Pytest test suite
- k8s/configmap.yaml - Environment config
- k8s/deployment.yaml - K8s deployment 2 replicas
- k8s/service.yaml - NodePort service
- Dockerfile - Multi-stage Docker build
- Jenkinsfile - CI/CD pipeline

## API Endpoints
- GET    /              Root app status
- GET    /health        Health check
- GET    /todos         Get all todos
- POST   /todos         Create a todo
- PATCH  /todos/id      Mark complete
- DELETE /todos/id      Delete a todo

## Setup Steps

Prerequisites: Windows WSL2 Ubuntu 24.04, Docker, kubectl, Minikube, Java 21, Python 3.12, Helm

1. Clone the repository
   git clone https://github.com/HaRsHYaDaV51/todo-app.git
   cd todo-app

2. Run locally
   cd app
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   uvicorn main:app --host 0.0.0.0 --port 8000
   Visit http://localhost:8000/docs

## Deployment Steps

1. Start Minikube
   minikube start --driver=docker
   eval $(minikube docker-env)

2. Build Docker image
   docker build -t todo-app:latest .

3. Deploy to Kubernetes
   kubectl apply -f k8s/configmap.yaml
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   kubectl get pods

4. Access the app
   minikube service todo-service --url

5. Start Jenkins
   java -jar ~/jenkins/jenkins.war --httpPort=9090
   Visit http://localhost:9090

6. Setup Monitoring
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm repo update
   helm install monitoring prometheus-community/kube-prometheus-stack --namespace monitoring --set grafana.adminPassword=admin123
   kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
   Visit http://localhost:3000 with admin/admin123

## Docker Features
- Multi-stage build: Builder stage + Final slim stage
- Non-root user: appuser not root
- Optimized image: python:3.12-slim 88MB final size
- Health check on /health endpoint
- Environment variables via ENV and ConfigMap

## Kubernetes Resources
- Deployment: 2 replicas with rolling update
- Service: NodePort on port 30080
- ConfigMap: DATABASE_URL APP_ENV
- CPU Request/Limit: 250m / 500m
- Memory Request/Limit: 64Mi / 128Mi
- Readiness Probe: GET /health every 10s
- Liveness Probe: GET /health every 20s

## CI/CD Pipeline Stages
1. Checkout - Pull latest code from GitHub
2. Install Dependencies - Setup Python venv
3. Run Tests - Execute pytest test suite
4. Build Docker Image - Build and tag image
5. Deploy to Kubernetes - Apply all k8s manifests
6. Verify Deployment - Confirm pods are healthy

Rollback Strategy: On failure post block runs kubectl rollout undo deployment/todo-deployment

## Monitoring
- Prometheus scrapes metrics from Kubernetes components
- Grafana dashboard Kubernetes / Compute Resources / Pod
- Todo pod CPU: 0.250 requests / 0.500 limits
- Todo pod Memory: 64Mi requests / 128Mi limits
- Note: kube-controller-manager and kube-etcd show DOWN - known Minikube limitation

## Challenges Faced
1. Jenkins GPG key error - Manually imported correct key ID
2. Docker uvicorn module not found - Fixed by copying site-packages from builder stage
3. WSL2 instead of native Linux - Adapted all commands for WSL2
4. venv accidentally committed to git - Fixed using git rm --cached app/venv/
5. kube-controller-manager DOWN in Prometheus - Known Minikube limitation

## Assumptions Made
1. Single node Minikube cluster sufficient for local development
2. SQLite used instead of PostgreSQL for simplicity
3. Jenkins runs as WAR file due to GPG key issues with apt repo
4. Docker images built locally inside Minikube daemon

## Future Improvements
1. Push Docker image to DockerHub or AWS ECR
2. Replace SQLite with PostgreSQL with persistent volumes
3. Add Horizontal Pod Autoscaler HPA
4. Add Nginx Ingress controller
5. Add Helm chart for deployment
6. Set up Prometheus alerting rules
7. Add GitHub Actions as parallel CI/CD option
