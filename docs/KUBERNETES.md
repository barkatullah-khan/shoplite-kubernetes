# ShopLite Kubernetes Deployment Guide

## Requirements

- AWS CLI with permission to pull ShopLite images from ECR
- Docker
- kubectl
- Minikube
- Three-node Minikube cluster with Calico

## Deployment

Apply the namespace and ConfigMaps:

    kubectl apply -f k8s/00-namespace.yaml
    kubectl apply -f k8s/01-config.yaml

Create the database Secret using your actual credentials:

    kubectl create secret generic shoplite-db -n shoplite \
      --from-literal=POSTGRES_USER=shoplite \
      --from-literal=POSTGRES_PASSWORD='YOUR_DATABASE_PASSWORD' \
      --from-literal=POSTGRES_DB=shopdb \
      --from-literal=DB_USER=shoplite \
      --from-literal=DB_PASSWORD='YOUR_DATABASE_PASSWORD'

Create or refresh the ECR pull Secret:

    kubectl create secret docker-registry ecr-pull -n shoplite \
      --docker-server=090072209931.dkr.ecr.ap-southeast-2.amazonaws.com \
      --docker-username=AWS \
      --docker-password="$(aws ecr get-login-password --region ap-southeast-2)" \
      --dry-run=client -o yaml | kubectl apply -f -

Deploy PostgreSQL first:

    kubectl apply -f k8s/10-postgres.yaml
    kubectl rollout status statefulset/postgres -n shoplite

Deploy the application:

    kubectl apply -f k8s/20-catalog.yaml
    kubectl apply -f k8s/21-inventory.yaml
    kubectl apply -f k8s/22-orders.yaml
    kubectl apply -f k8s/30-frontend.yaml
    kubectl apply -f k8s/50-network-policies.yaml

## Check Deployment

    kubectl get nodes -o wide
    kubectl get pods -n shoplite -o wide
    kubectl get services -n shoplite
    kubectl get pvc -n shoplite
    kubectl get networkpolicies -n shoplite

## Application Access

The frontend is exposed through NodePort 30080.

For Minikube access, use:

    minikube ip -p shoplite

The Nginx configuration uses the hostname shoplite.test. Include this Host header when testing with curl:

    curl -i -H "Host: shoplite.test" http://MINIKUBE_IP:30080

## Important Notes

- Never commit real database passwords or ECR tokens.
- ECR authentication tokens expire; refresh the ecr-pull Secret when required.
- Do not delete the PostgreSQL PVC when testing Pod recovery if you want to preserve database data.
- Backend Services are ClusterIP services and are not directly exposed externally.
- See evidence/k8s-tests.md for the completed test results.
