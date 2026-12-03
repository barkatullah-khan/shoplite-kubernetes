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

## Part 2 - Load Balancing, Autoscaling and Backups

### Load Balancing
- MetalLB provides a LoadBalancer IP for the cluster.
- Traefik handles incoming HTTP traffic.
- Ingress routes `shoplite.test` traffic to the frontend Service.
- Frontend uses ClusterIP rather than NodePort.
- NetworkPolicy restricts frontend ingress to Traefik.

### Autoscaling
- Metrics Server provides CPU metrics.
- Frontend, catalog, inventory and orders have HorizontalPodAutoscalers.
- Minimum replicas: 2.
- Maximum replicas: 5.
- CPU utilization target: 60%.
- Scale-down stabilization: 60 seconds.
- PostgreSQL is not autoscaled.

### Load Generator
The load generator is deployed with zero replicas by default.

Start it:
```bash
kubectl scale deployment/loadgen -n shoplite --replicas=1```

## Helm Bonus Demonstration

A separate Nginx demo application demonstrates Helm installation, upgrades, and rollback without changing the main ShopLite application or PostgreSQL database.

Chart location: `helm/shoplite-demo`

### Validate the chart

    helm lint helm/shoplite-demo

### Preview Kubernetes resources

    helm template shoplite-helm-demo helm/shoplite-demo -n shoplite

### Install the chart (first installation only)

    helm install shoplite-helm-demo ./helm/shoplite-demo -n shoplite

### Upgrade to two replicas

    helm upgrade shoplite-helm-demo ./helm/shoplite-demo -n shoplite --set replicaCount=2

### Check release history

    helm history shoplite-helm-demo -n shoplite

### Roll back to revision 1

    helm rollback shoplite-helm-demo 1 -n shoplite

### Verify deployment

    kubectl get deployment shoplite-helm-demo -n shoplite
    kubectl get pods -n shoplite -l app=shoplite-helm-demo

The Helm demonstration successfully completed installation, upgrade, and rollback.
