# ShopLite — Kubernetes Deployment

A microservices-based ShopLite application deployed on a three-node Kubernetes cluster using Minikube and Calico.

## Application Architecture

- Frontend: React/Vite served by Nginx
- Catalog: Node.js / Express
- Inventory: Go
- Orders: Java / Spring Boot
- Database: PostgreSQL

## Kubernetes Environment

- Kubernetes: v1.37.0
- Cluster: Minikube, 3 nodes
- Container runtime: Docker
- CNI: Calico
- Container registry: Amazon ECR
- Namespace: shoplite

## Deployment Features

- Kubernetes Deployments and Services
- PostgreSQL StatefulSet and persistent storage
- ConfigMaps and Kubernetes Secrets
- Amazon ECR images tagged with Git commit SHA
- NetworkPolicies for traffic isolation
- Health probes and resource requests/limits
- NodePort frontend access
- Self-healing and rollout management

## Repository Structure

- k8s/: Kubernetes deployment manifests
- docs/KUBERNETES.md: Deployment guide
- docs/secrets.example.yaml: Secret template
- docs/evidence/k8s-tests.md: Test evidence
- Root YAML files: Earlier deployment manifests

## Deployment

Follow the instructions in [Kubernetes Deployment Guide](docs/KUBERNETES.md).

## Test Evidence

See [Kubernetes Test Evidence](docs/evidence/k8s-tests.md).

## Security

- Never commit real passwords, private keys, or ECR tokens.
- ECR authentication tokens expire and must be refreshed.
- Backend services use internal ClusterIP services.
- NetworkPolicies restrict application communication.

## Author

Barkatullah Khan

GitHub: https://github.com/barkatullah-khan
