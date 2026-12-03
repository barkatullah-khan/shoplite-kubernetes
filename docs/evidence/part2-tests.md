# ShopLite Part 2 - Test Evidence

## 1. Traefik LoadBalancer
NAME      TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)                      AGE
traefik   LoadBalancer   10.108.168.52   192.168.49.200   80:32679/TCP,443:30873/TCP   17m

## 2. Ingress
NAME               CLASS     HOSTS           ADDRESS          PORTS   AGE
shoplite-ingress   traefik   shoplite.test   192.168.49.200   80      15m

## 3. ShopLite Services
NAME        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
catalog     ClusterIP   10.109.140.62    <none>        3000/TCP   2d10h
frontend    ClusterIP   10.104.230.85    <none>        8080/TCP   2d10h
inventory   ClusterIP   10.100.189.169   <none>        8081/TCP   2d10h
orders      ClusterIP   10.106.102.219   <none>        8082/TCP   2d10h
postgres    ClusterIP   10.109.124.177   <none>        5432/TCP   2d10h

## 4. Resource Metrics
NAME                         CPU(cores)   MEMORY(bytes)   
catalog-6c4f747c74-6crh2     1m           22Mi            
catalog-6c4f747c74-vb8nw     1m           26Mi            
frontend-7f9d99f84d-7s5dz    1m           4Mi             
frontend-7f9d99f84d-f8wjr    1m           3Mi             
inventory-6999d558f4-tpg4k   1m           3Mi             
inventory-6999d558f4-xnfb7   1m           3Mi             
orders-74868f788b-8fn76      3m           145Mi           
orders-74868f788b-lmx56      2m           147Mi           
postgres-0                   384m         121Mi           

## 5. Horizontal Pod Autoscalers
NAME        REFERENCE              TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
catalog     Deployment/catalog     cpu: 1%/60%          2         5         2          13m
frontend    Deployment/frontend    cpu: <unknown>/60%   2         5         2          13m
inventory   Deployment/inventory   cpu: 2%/60%          2         5         2          13m
orders      Deployment/orders      cpu: 1%/60%          2         5         2          13m

## 6. Backup CronJob and PVC
NAME                      SCHEDULE    TIMEZONE       SUSPEND   ACTIVE   LAST SCHEDULE   AGE
cronjob.batch/db-backup   0 2 * * *   Asia/Karachi   False     0        <none>          5m37s

NAME                                                STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/db-backups                    Bound    pvc-b026aa94-5a78-4308-a5fb-3a512570851c   1Gi        RWO            standard       <unset>                 5m37s
persistentvolumeclaim/postgres-storage-postgres-0   Bound    pvc-344aff8a-1aa2-4781-8d04-e23d703466bd   1Gi        RWO            standard       <unset>                 2d10h

## 7. Restore Test
Restoring: /backups/shopdb-2026-12-03-0221.dump
NOTICE:  database "restore_check" does not exist, skipping
Original database order count:
0
Restored database order count:
0
RESTORE TEST COMPLETED

## 8. Traffic Test Through Traefik

Command: 50 HTTP requests sent to the Traefik LoadBalancer with Host header shoplite.test.

Result:
- 50 requests returned HTTP 200.
- Frontend access logs showed requests reaching both frontend replicas.
- Ingress and Traefik routing verified successfully.

Note: This confirms both replicas received traffic; it does not establish an equal distribution ratio.

## 9. HPA Load Test

- Four HPAs configured with minimum 2 and maximum 5 replicas.
- CPU target: 60%.
- Scale-up was not demonstrated during the load test; observed CPU utilization remained low.
- Frontend HPA reported unknown CPU metrics during the test.

## 8. Traffic Test Through Traefik

Command: 50 HTTP requests sent to the Traefik LoadBalancer with Host header shoplite.test.

Result:
- 50 requests returned HTTP 200.
- Frontend access logs showed requests reaching both frontend replicas.
- Ingress and Traefik routing verified successfully.

Note: This confirms both replicas received traffic; it does not establish an equal distribution ratio.

## 9. HPA Load Test

- Four HPAs configured with minimum 2 and maximum 5 replicas.
- CPU target: 60%.
- Scale-up was not demonstrated during the load test; observed CPU utilization remained low.
- Frontend HPA reported unknown CPU metrics during the test.

## 8. Traffic Test Through Traefik

Command: 50 HTTP requests sent to the Traefik LoadBalancer with Host header shoplite.test.

Result:
- 50 requests returned HTTP 200.
- Frontend access logs showed requests reaching both frontend replicas.
- Ingress and Traefik routing verified successfully.

Note: This confirms both replicas received traffic; it does not establish an equal distribution ratio.

## 9. HPA Load Test

- Four HPAs configured with minimum 2 and maximum 5 replicas.
- CPU target: 60%.
- Scale-up was not demonstrated during the load test; observed CPU utilization remained low.
- Frontend HPA reported unknown CPU metrics during the test.

## 10. HPA Metrics Recovery

- Removed the obsolete frontend-test Pod, which had no CPU request.
- Metrics Server now provides valid CPU metrics for all four HPAs.
- Frontend: 2% CPU.
- Catalog: 1% CPU.
- Inventory: 2% CPU.
- Orders: 0% CPU.
- All four HPAs report ScalingActive=True.
- Each Deployment remains at its minimum of 2 replicas.

## 11. Concurrent Request Test

- Sent 1,000 requests through Traefik to the catalog API.
- HPA CPU readings remained low after the test.
- All Deployments remained at 2 replicas.
- HPA scale-up was not observed during this short test.
