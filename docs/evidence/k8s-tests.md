# ShopLite Kubernetes — Assignment Test Verification

Date: 2 December 2026

## Test 1 — Verify all Kubernetes resources

**Command:**
```bash
kubectl get pods,svc,pvc,networkpolicy -n shoplite
```

**Result: PASSED**

- All 9 application Pods were Running and Ready.
- Frontend, Catalog, Inventory, Orders, and PostgreSQL Services were present.
- PostgreSQL PVC was Bound.
- All 6 NetworkPolicies were present.

## Test 2 — Verify application access through NodePort

**Command:**
```bash
export FRONTEND="$(minikube ip -p shoplite):30080"

curl -I -H "Host: shoplite.test" http://$FRONTEND
```

**Result: PASSED**

The frontend returned HTTP 200 OK through NodePort 30080.

## Test 3 — Verify Catalog API through the frontend

**Command:**
```bash
curl -H "Host: shoplite.test" \
  http://$FRONTEND/api/catalog/products
```

**Result: PASSED**

The API returned the three seeded products:

- Keyboard — 4500
- Mouse — 1800
- Monitor — 32000

## Test 4 — Verify order API

**Command:**
```bash
curl -s -H "Host: shoplite.test" \
  http://$FRONTEND/api/orders/orders
```

**Result: PASSED**

The existing order was returned successfully:

- Order ID: 1
- Product ID: 1
- Quantity: 2
- Total: 9000

The original order creation test had returned HTTP 201 Created.

## Test 5 — Verify only the frontend is exposed

**Command:**
```bash
kubectl get svc -A | grep NodePort
```

**Result: PASSED**

Only the frontend Service was exposed through NodePort 30080. The other application Services remained ClusterIP Services.

## Test 6 — Verify unauthorized Pods cannot access the Catalog

A temporary BusyBox Pod without an authorized application label attempted to access the Catalog health endpoint.

**Command:**
```bash
kubectl run test-denied -n shoplite \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sh -c \
  "wget -T 3 -qO- http://catalog:3000/health"
```

**Result: PASSED**

The unauthorized Pod could not reach the Catalog Service. The temporary test Pod was deleted after testing.

## Test 7 — Verify the frontend can access the Catalog

A temporary BusyBox Pod with the frontend label attempted to access the Catalog health endpoint.

**Command:**
```bash
kubectl run test-frontend -n shoplite \
  --image=busybox:1.36 \
  --labels="app=frontend" \
  --restart=Never \
  --command -- sh -c \
  "wget -T 5 -qO- http://catalog:3000/health"
```

**Result: PASSED**

The Catalog returned:

```json
{"status":"ok"}
```

The frontend-labeled Pod could reach the Catalog Service.

## Test 8 — Verify the frontend cannot access PostgreSQL

A temporary frontend-labeled Pod attempted to connect to PostgreSQL on port 5432.

**Command:**
```bash
kubectl run test-db-block -n shoplite \
  --image=busybox:1.36 \
  --labels="app=frontend" \
  --restart=Never \
  --command -- sh -c \
  "nc -z -w 3 postgres 5432"
```

**Result: PASSED**

The connection was blocked by the NetworkPolicy.

## Test 9 — Verify PostgreSQL has no internet access

A temporary Pod with the PostgreSQL label attempted to connect to an external IP address.

**Command:**
```bash
kubectl run test-postgres-egress -n shoplite \
  --image=busybox:1.36 \
  --labels="app=postgres" \
  --restart=Never \
  --command -- sh -c \
  "nc -z -w 3 1.1.1.1 443"
```

**Result: PASSED**

The external connection was blocked by the PostgreSQL egress NetworkPolicy.

## Test 10 — Verify Kubernetes self-healing

**Commands:**
```bash
CATALOG_POD=$(kubectl get pods -n shoplite \
  -l app=catalog -o jsonpath='{.items[0].metadata.name}')

kubectl delete pod "$CATALOG_POD" -n shoplite

kubectl rollout status deployment/catalog -n shoplite \
  --timeout=120s
```

**Result: PASSED**

A Catalog Pod was manually deleted. Kubernetes automatically created a replacement, and the Catalog Deployment returned to 2/2 available replicas.

The Catalog API continued working.

## Test 11 — Verify PostgreSQL data persistence

**Commands:**
```bash
kubectl delete pod postgres-0 -n shoplite

kubectl wait --for=condition=Ready pod/postgres-0 \
  -n shoplite --timeout=180s

curl -s -H "Host: shoplite.test" \
  http://$FRONTEND/api/orders/orders
```

**Result: PASSED**

PostgreSQL Pod `postgres-0` was deleted and recreated.

The existing order remained in the database after the Pod restarted, confirming persistent storage.

## Test 12 — Verify rollout restart and rollback

**Commands:**
```bash
kubectl rollout restart deployment/frontend -n shoplite

kubectl rollout status deployment/frontend -n shoplite \
  --timeout=180s

kubectl rollout undo deployment/frontend -n shoplite

kubectl rollout status deployment/frontend -n shoplite \
  --timeout=180s
```

**Result: PASSED**

- Frontend Deployment rollout restart completed successfully.
- Rollback to the previous Deployment revision completed successfully.
- The Deployment returned to a successful rollout state.

Note: This verified revision rollback. Rollback from a different application image version was not tested.

## Final Result

All 12 assignment verification tests were completed successfully.

The tests verified application access, API functionality, Kubernetes Services, NetworkPolicies, self-healing, PostgreSQL persistence, and Deployment rollout and rollback.

