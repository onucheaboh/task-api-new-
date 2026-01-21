# Task API

Simple REST API for task management with Kubernetes deployment automation.

## Features
- CRUD REST API
- Containerized with Docker
- Kubernetes Deployment, Service, Ingress
- CI/CD with GitHub Actions

## Run Locally
docker build -t task-api .
docker run -p 8000:8000 task-api

## Kubernetes
kubectl apply -f k8s/