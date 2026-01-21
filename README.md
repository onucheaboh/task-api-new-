# Task API

Simple REST API for managing tasks.

## Run locally
docker build -t task-api .
docker run -p 8000:8000 task-api

## Kubernetes
kubectl apply -f k8s/
