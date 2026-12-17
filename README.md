# Kubernetes Multi-Website Deployment with Traefik Ingress

## Project Overview

This project demonstrates deploying two independent static websites inside a KIND Kubernetes cluster and exposing both through a single EC2 public IP using Traefik Ingress and path-based routing.

### Architecture

```text
                  Internet / Browser
                         |
                    EC2 Public IP
                      Port 80
                         |
                    KIND Cluster
                         |
                Traefik Ingress Controller
                         |
                 Ingress Routing Rules
                    /          \
                   /            \
             /website1        /website2
                 |                |
          StripPrefix         StripPrefix
                 |                |
          website1-service  website2-service
                 |                |
          Website 1 Pod      Website 2 Pod
              (Nginx)            (Nginx)
```

## Technologies Used

- AWS EC2 – Hosting environment
- Ubuntu – Operating system
- Docker – Containerization
- KIND – Local Kubernetes cluster
- Kubernetes – Container orchestration
- kubectl – Kubernetes management
- Helm – Package management
- Traefik – Ingress Controller
- Nginx – Web server

## Project Structure

```text
k8s-ingress-project/
├── website1/
│   ├── Dockerfile
│   └── index.html
├── website2/
│   ├── Dockerfile
│   └── index.html
├── kind-config.yaml
├── website1-deployment.yaml
├── website2-deployment.yaml
├── website1-service.yaml
├── website2-service.yaml
├── traefik-values.yaml
├── middleware.yaml
├── ingress.yaml
└── README.md
```

## Implementation Steps

### 1. Create KIND Cluster

```bash
kind create cluster --name k8s-ingress-lab --config kind-config.yaml
```

### 2. Build Docker Images

```bash
docker build -t website1:v1 ./website1
docker build -t website2:v1 ./website2
```

### 3. Load Images into KIND

```bash
kind load docker-image website1:v1 --name k8s-ingress-lab
kind load docker-image website2:v1 --name k8s-ingress-lab
```

### 4. Deploy Applications

```bash
kubectl apply -f website1-deployment.yaml
kubectl apply -f website2-deployment.yaml
```

### 5. Create Services

```bash
kubectl apply -f website1-service.yaml
kubectl apply -f website2-service.yaml
```

### 6. Install Traefik Using Helm

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update

helm install traefik traefik/traefik \
  --version 43.3.0 \
  --namespace traefik \
  --create-namespace \
  -f traefik-values.yaml
```

### 7. Configure Middleware

```bash
kubectl apply -f middleware.yaml
```

The StripPrefix Middleware removes `/website1` or `/website2` from incoming requests before forwarding them to the respective Nginx application.

### 8. Configure Ingress

```bash
kubectl apply -f ingress.yaml
```

Ingress routes incoming requests to the appropriate Kubernetes Service based on URL paths.

## Application Access

After configuring the AWS Security Group to allow HTTP traffic on port 80:

```text
http://EC2-PUBLIC-IP/website1
http://EC2-PUBLIC-IP/website2
```

## Verification Commands

```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments
kubectl get services
kubectl get ingress
kubectl get middlewares
kubectl get ingressclass
```

Test locally:

```bash
curl -i http://localhost/website1
curl -i http://localhost/website2
```

Both applications should return HTTP 200 OK.

## Key Learning Outcomes

- Docker image creation and containerization

