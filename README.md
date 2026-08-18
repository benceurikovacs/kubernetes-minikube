# Kubernetes Minikube Demo

Simple Node.js backend application running on Kubernetes with PostgreSQL and NGINX.

This is a local DevOps practice project built with Minikube. The goal was to learn how Kubernetes Deployments, Services, ConfigMaps, Secrets and StatefulSets work together.

## Technologies Used

- Kubernetes
- Minikube
- Docker
- Node.js
- PostgreSQL
- NGINX

## Architecture

```text
Browser
   ↓
kubectl port-forward
   ↓
NGINX Service
   ↓
NGINX Pod
   ↓
Backend Service
   ↓
Node.js Backend Pods
   ↓
PostgreSQL
```

## Kubernetes Resources

- `backend` Deployment with 2 replicas
- `backend-service`
- `nginx` Deployment with 2 replicas
- `nginx-service`
- PostgreSQL StatefulSet
- PostgreSQL Service
- ConfigMap for NGINX configuration
- Secret for PostgreSQL credentials

## Run the Project

Start Minikube:

```bash
minikube start
```

Build the images:

```bash
docker build -t backend:latest ./backend
docker build -t nginx:latest ./nginx
```

Load the images into Minikube:

```bash
minikube image load backend:latest
minikube image load nginx:latest
```

Apply the Kubernetes YAML files:

```bash
kubectl apply -f *.yaml
```

Check if the Pods are running:

```bash
kubectl get pods
```

You should see two backend Pods, two NGINX Pods and one PostgreSQL Pod running.

## Open the Application

Run this command:

```bash
kubectl port-forward svc/nginx-service 8080:80
```

Then open:

```text
http://localhost:8080
```

Expected response:

```json
{
  "message": "Hello from Backend!"
}
```

## Useful Commands

```bash
kubectl get pods
kubectl get services
kubectl logs deployment/backend
kubectl logs deployment/nginx
```

## What I Learned

- How to deploy an application with Kubernetes Deployments.
- How to use Services for communication between Pods.
- How to run multiple replicas of an application.
- How to use a StatefulSet for PostgreSQL.
- How to store configuration in a ConfigMap.
- How to store sensitive values in a Kubernetes Secret.
- How to access a local Kubernetes Service with `kubectl port-forward`.
- How to solve local image issues with Minikube image loading.

## Author

Bence Uri-Kovács
