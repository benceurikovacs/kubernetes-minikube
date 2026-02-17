# Kubernetes Minikube Demo

Node.js API + PostgreSQL + NGINX on Kubernetes.

## Tech Stack
Kubernetes Minikube
NGINX
Node.js + PostgreSQL

## Local Run
minikube start
kubectl apply -f *.yaml
kubectl port-forward svc/nginx-service 80:80

http://localhost/
