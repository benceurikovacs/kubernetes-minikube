# Kubernetes Minikube Demo

> A local Kubernetes deployment of a Node.js API, PostgreSQL database, and NGINX reverse proxy — built with Minikube.

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Minikube](https://img.shields.io/badge/Minikube-Local%20Cluster-2F4F4F)](https://minikube.sigs.k8s.io/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![NGINX](https://img.shields.io/badge/NGINX-009639?logo=nginx&logoColor=white)](https://nginx.org/)

## Overview

This project demonstrates how to deploy a simple multi-tier application to a local Kubernetes cluster using Minikube.

The application contains:

- A Node.js backend API.
- NGINX as a reverse proxy and application entry point.
- PostgreSQL as a stateful database.
- Kubernetes Deployments for the stateless services.
- A Kubernetes StatefulSet for PostgreSQL.
- Services for internal communication between components.
- A ConfigMap for NGINX configuration.
- A Secret for PostgreSQL credentials.

The project demonstrates practical Kubernetes concepts including deployments, scaling with replicas, service discovery, configuration management, secrets, stateful workloads, and local service access.

## Architecture

```text
                    ┌──────────────────────────┐
                    │     Browser / Client      │
                    │ http://localhost:8080     │
                    └────────────┬─────────────┘
                                 │
                    kubectl port-forward 8080:80
                                 │
                    ┌────────────▼─────────────┐
                    │      nginx-service        │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │   NGINX Deployment        │
                    │       2 replicas          │
                    └────────────┬─────────────┘
                                 │
                          Reverse Proxy
                                 │
                    ┌────────────▼─────────────┐
                    │     backend-service       │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │  Backend Deployment       │
                    │       2 replicas          │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │ PostgreSQL StatefulSet    │
                    │        postgres-0         │
                    └──────────────────────────┘
```

## Tech Stack

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration platform |
| Minikube | Local Kubernetes cluster |
| Docker | Container image creation and runtime |
| Node.js | Backend REST API |
| PostgreSQL | Relational database |
| NGINX | Reverse proxy for backend traffic |
| kubectl | Kubernetes command-line tool |

## Kubernetes Resources

| Resource | Purpose |
|---|---|
| `backend` Deployment | Runs the Node.js API with 2 replicas |
| `backend-service` | Provides stable internal access to the backend Pods |
| `nginx` Deployment | Runs the NGINX reverse proxy with 2 replicas |
| `nginx-service` | Exposes NGINX within the cluster for port forwarding |
| `postgres` StatefulSet | Runs PostgreSQL with stable Pod identity |
| `postgres-service` | Provides internal access to PostgreSQL |
| ConfigMap | Stores the NGINX reverse-proxy configuration |
| Secret | Stores PostgreSQL credentials |

## Project Structure

```text
.
├── backend/                    # Node.js backend application
├── nginx/                      # NGINX configuration and Dockerfile
├── backend-deployment.yaml
├── backend-service.yaml
├── nginx-deployment.yaml
├── nginx-service.yaml
├── postgres-statefulset.yaml
├── postgres-service.yaml
├── postgres-secret.yaml
├── nginx-configmap.yaml
└── README.md
```

> The exact YAML filenames may differ slightly depending on the repository structure.

## Prerequisites

Before starting, install the following tools:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) — must be running.
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

Verify the installation:

```bash
minikube version
kubectl version --client
```

## Getting Started

### 1. Start the Minikube Cluster

```bash
minikube start
```

Verify that the Kubernetes node is ready:

```bash
kubectl get nodes
```

Expected result:

```text
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   ...   ...
```

### 2. Build and Load Local Images

If the Kubernetes manifests use locally built images, build the Docker images first:

```bash
docker build -t backend:latest ./backend
docker build -t nginx:latest ./nginx
```

Load them into Minikube:

```bash
minikube image load backend:latest
minikube image load nginx:latest
```

### 3. Deploy the Application

Apply all Kubernetes manifest files:

```bash
kubectl apply -f *.yaml
```

Check the Pod status:

```bash
kubectl get pods
```

Expected result:

```text
NAME                       READY   STATUS    RESTARTS   AGE
backend-xxxxxxxxxx-xxxxx   1/1     Running   0          ...
backend-xxxxxxxxxx-xxxxx   1/1     Running   0          ...
nginx-xxxxxxxxxx-xxxxx     1/1     Running   0          ...
nginx-xxxxxxxxxx-xxxxx     1/1     Running   0          ...
postgres-0                 1/1     Running   0          ...
```

Check the created Services:

```bash
kubectl get services
```

### 4. Access the Application

Forward local port `8080` to the NGINX Service:

```bash
kubectl port-forward svc/nginx-service 8080:80
```

Keep this terminal open while testing the application.

Open the following URL in a browser:

```text
http://localhost:8080
```

Expected response:

```json
{
  "time": "2026-08-18T16:20:44.552Z",
  "message": "Hello from Backend!"
}
```

The timestamp will be different on every request.

## Verification

The project is working correctly if all of the following conditions are true:

- Both backend Pods have the `Running` status.
- Both NGINX Pods have the `Running` status.
- The `postgres-0` Pod has the `Running` status.
- Kubernetes Services exist for the backend, NGINX, and PostgreSQL components.
- Opening `http://localhost:8080` returns the JSON response from the backend.

A successful browser response verifies this request path:

```text
Browser
→ kubectl port-forward
→ nginx-service
→ NGINX reverse proxy
→ backend-service
→ Node.js backend
```

## Useful Commands

```bash
# Show all Pods
kubectl get pods

# Show Services
kubectl get services

# Follow backend logs
kubectl logs deployment/backend --follow

# Follow NGINX logs
kubectl logs deployment/nginx --follow

# Inspect a Pod when debugging
kubectl describe pod <pod-name>

# Show the logs of a specific Pod
kubectl logs <pod-name>

# Restart backend Pods after an image update
kubectl rollout restart deployment/backend

# Check rollout status
kubectl rollout status deployment/backend

# Delete all deployed Kubernetes resources
kubectl delete -f *.yaml

# Stop the Minikube cluster
minikube stop

# Delete the Minikube cluster completely
minikube delete
```

## Troubleshooting

### Pods show `ErrImageNeverPull`

The image is not available inside Minikube. Load the local image and restart the Deployment:

```bash
minikube image load backend:latest
kubectl rollout restart deployment/backend
```

For the custom NGINX image:

```bash
minikube image load nginx:latest
kubectl rollout restart deployment/nginx
```

### The browser cannot open the application

Make sure the port-forward command is still active:

```bash
kubectl port-forward svc/nginx-service 8080:80
```

Then open exactly:

```text
http://localhost:8080
```

### A Pod does not reach `Running`

Inspect the Pod and its logs:

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

## What This Project Demonstrates

- Deploying a multi-tier application on Kubernetes.
- Scaling stateless workloads using Deployments and replicas.
- Internal networking through Kubernetes Services.
- Running PostgreSQL as a stateful workload using a StatefulSet.
- Separating configuration using a ConfigMap.
- Storing database credentials using a Kubernetes Secret.
- Using NGINX as a reverse proxy in Kubernetes.
- Loading locally built Docker images into Minikube.
- Accessing internal Services through `kubectl port-forward`.
- Troubleshooting image pull and rollout issues.

## Author

**Bence Uri-Kovács**

DevOps portfolio project built with Kubernetes, Minikube, Docker, Node.js, PostgreSQL, and NGINX.
