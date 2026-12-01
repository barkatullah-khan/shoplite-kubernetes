# ShopLite Kubernetes Deployment — Test Evidence

Date: 1 December 2026

## 1. Cluster

- Platform: Minikube on AWS EC2
- Kubernetes version: v1.37.0
- Nodes: 3
- Container runtime: Docker
- CNI: Calico
- Namespace: shoplite

## 2. Container Images

All four application images were built and pushed to Amazon ECR using this Git commit SHA:

589cc92308a5b02b5963104ff0551f5030bc2bcd

ECR region: ap-southeast-2

Repositories:
- shoplite/frontend
- shoplite/catalog
- shoplite/inventory
- shoplite/orders

## 3. Workloads and Services

Verified workloads:
- Frontend: 2 replicas
- Catalog: 2 replicas
- Inventory: 2 replicas
- Orders: 2 replicas
- PostgreSQL: 1 StatefulSet Pod

All 9 application Pods were Running.

Services:
- frontend: NodePort 30080
- catalog: ClusterIP 3000
- inventory: ClusterIP 8081
- orders: ClusterIP 8082
- postgres: ClusterIP 5432

## 4. Application Tests

The frontend was tested using the required Host header:

    curl -i -H "Host: shoplite.test" http://192.168.49.2:30080

The frontend returned HTTP 200.

Catalog API:

    curl -i -H "Host: shoplite.test" \
      http://192.168.49.2:30080/api/catalog/products

The catalog API returned HTTP 200 and the seeded products:
- Keyboard
- Mouse
- Monitor

Order creation:

    curl -i -X POST \
      http://192.168.49.2:30080/api/orders/orders \
      -H "Host: shoplite.test" \
      -H "Content-Type: application/json" \
      -d '{"productId":1,"quantity":2}'

The API returned HTTP 201. The created order had:
- Order ID: 1
- Product ID: 1
- Quantity: 2
- Total: 9000

The GET orders API returned the created order.

## 5. Database and Stock Verification

After placing the test order:
- Keyboard stock decreased from 20 to 18.
- Mouse stock remained 50.
- Monitor stock remained 5.

## 6. NetworkPolicy Tests

Six NetworkPolicies were applied.

Verified:
- Frontend-labeled test Pod could reach the catalog service.
- Unauthorized test Pod could not reach the catalog service.
- Temporary test Pods were deleted after testing.

## 7. Self-Healing Test

A catalog Pod was deleted manually.

Kubernetes automatically created a replacement Pod, and the catalog Deployment returned to 2/2 Running.

## 8. Persistent Storage Test

PostgreSQL uses a 1 GiB PersistentVolumeClaim.

The PostgreSQL Pod was deleted and recreated without deleting its PVC.

Verified after recreation:
- PVC remained Bound.
- Previously created order remained in the database.
- Keyboard stock remained 18.
- Mouse stock remained 50.
- Monitor stock remained 5.

This confirmed data persistence across PostgreSQL Pod recreation.

## 9. Rollout Test

The frontend Deployment was restarted using:

    kubectl rollout restart deployment/frontend -n shoplite

The rollout completed successfully.

Rollout history was checked, and a rollout undo to the previous Deployment revision completed successfully.

Note: This tested rollout restart and revision rollback, not rollback from a different application image version.

## 10. Final Result

The ShopLite application was deployed on a three-node Minikube cluster with Calico, ECR-hosted images, Kubernetes Services and Deployments, persistent PostgreSQL storage, and NetworkPolicies.

Application, database persistence, self-healing, and network access tests completed successfully.
