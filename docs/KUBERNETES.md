# ShopLite Kubernetes Deployment Guide

## 1. Requirements

Install and prepare the following tools:

- AWS CLI with permission to pull ShopLite images from Amazon ECR
- Docker
- kubectl
- Minikube

The deployment uses a three-node Minikube cluster with Calico CNI.

## 2. Prepare the Kubernetes Cluster

Start a three-node Minikube cluster:

```bash
minikube start --profile shoplite \
  --nodes 3 \
  --driver=docker \
  --cni=calico \
  --kubernetes-version=v1.37.0
```

Check the cluster:

```bash
kubectl get nodes
kubectl get pods -n kube-system
```

Switch to the ShopLite profile:

```bash
kubectl config use-context shoplite
```

## 3. Create the Namespace and ConfigMap

Apply the namespace and application configuration:

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-config.yaml
```

## 4. Create Kubernetes Secrets

Create the database Secret using your own database password:

```bash
kubectl create secret generic shoplite-db -n shoplite \
  --from-literal=POSTGRES_USER=shoplite \
  --from-literal=POSTGRES_PASSWORD='YOUR_DATABASE_PASSWORD' \
  --from-literal=POSTGRES_DB=shopdb \
  --from-literal=DB_USER=shoplite \
  --from-literal=DB_PASSWORD='YOUR_DATABASE_PASSWORD'
```

Create or refresh the Amazon ECR image pull Secret:

```bash
kubectl create secret docker-registry ecr-pull -n shoplite \
  --docker-server=090072209931.dkr.ecr.ap-southeast-2.amazonaws.com \
  --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region ap-southeast-2)" \
  --dry-run=client -o yaml | kubectl apply -f -
```

Never commit real passwords, tokens, or private keys to GitHub.

## 5. Deploy ShopLite

Deploy PostgreSQL first:

```bash
kubectl apply -f k8s/10-postgres.yaml
kubectl rollout status statefulset/postgres -n shoplite
```

Deploy the application services and NetworkPolicies:

```bash
kubectl apply -f k8s/20-catalog.yaml
kubectl apply -f k8s/21-inventory.yaml
kubectl apply -f k8s/22-orders.yaml
kubectl apply -f k8s/30-frontend.yaml
kubectl apply -f k8s/50-network-policies.yaml
```

## 6. Verify the Deployment

Check the cluster resources:

```bash
kubectl get nodes -o wide
kubectl get pods -n shoplite -o wide
kubectl get services -n shoplite
kubectl get pvc -n shoplite
kubectl get networkpolicies -n shoplite
```

Only the frontend Service is exposed through NodePort 30080. The backend Services use ClusterIP.

## 7. Open the Shop

Get the Minikube IP:

```bash
minikube ip -p shoplite
```

The frontend is available through NodePort 30080.

For laptop browser access, create an SSH tunnel from your laptop to the EC2 instance. Replace the placeholders with your SSH key path, Minikube IP, and EC2 public IP:

```bash
ssh -i "YOUR_KEY.pem" \
  -L 8080:MINIKUBE_IP:30080 \
  ubuntu@EC2_PUBLIC_IP
```

Keep the SSH tunnel terminal open.

Open the following address in your laptop browser:

```text
http://localhost:8080
```

For curl testing, the Nginx virtual host uses the hostname `shoplite.test`:

```bash
curl -i -H "Host: shoplite.test" http://MINIKUBE_IP:30080
```

## 8. Tear Down the Deployment

To remove all ShopLite resources from the namespace:

```bash
kubectl delete namespace shoplite
```

This removes the namespace and its namespaced resources, including application Pods, Services, Secrets, ConfigMaps, and NetworkPolicies.

To delete the complete Minikube cluster:

```bash
minikube delete -p shoplite
```

**Warning:** Deleting the namespace or cluster can delete the PostgreSQL data and persistent storage. Back up important data before teardown.

## 9. Important Notes

- Never commit real database passwords or ECR tokens.
- ECR authentication tokens expire and must be refreshed.
- Use Git commit SHA tags for application images; do not use `latest`.
- Do not delete the PostgreSQL PVC when testing Pod recovery if you want to preserve database data.
- Backend Services are ClusterIP Services and are not directly exposed externally.
- NetworkPolicies restrict communication between application components.
- See `docs/evidence/k8s-tests.md` for the Kubernetes assignment test evidence.
