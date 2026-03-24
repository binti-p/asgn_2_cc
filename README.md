# Cloud Computing and Big Data Systems — Spring 2026

## Assignment 2: Deploying a Web Application on Kubernetes

**Team Members:**
- Yash Jain — NetID: yj3335
- Binti Padaliya — NetID: bap9626

---

## Part 1: Creating the Application

The application is a simple To-Do web application built with Flask (Python) and MongoDB. The source code was provided as part of the assignment.

### Application Architecture

The app consists of a Flask web server that connects to a MongoDB database. Flask handles HTTP requests and renders HTML templates, while MongoDB stores task data.

### Bug Fixes Applied to Source Code

Several bugs were discovered and fixed in the provided source code before containerization:

**Bug 1 — `search()`: Undefined Variable**

The variable `a2` was referenced in error render calls but never defined in the `search()` function scope, causing a `NameError`. Fixed by adding `a2 = "active"` at the top of the function.

**Bug 2 — `search()`: Cursor Always Truthy**

The check `if not todos_l` never triggered because a PyMongo cursor object is always truthy, even when empty. Fixed by converting cursor to list: `todos_l = list(todos.find(...))`.

**Bug 3 — `search()`: Variable Used Before Assignment**

If `ObjectId(key)` raised `InvalidId`, the except block referenced `todos_l` which had not been assigned yet. Fixed by passing `todos=[]` directly in the except block.

**Template Fix — Added Unique ID Column**

The search form had a "Unique ID" search option, but the MongoDB `_id` was never displayed in the UI. Added a Unique ID column to the task table header and rows in `index.html`.

---

## Part 2: Containerizing the Application on Docker

### Step 1: Dockerfile

A Dockerfile was created for the Flask application:

```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### Step 2: docker-compose.yml

A docker-compose file was created defining both the Flask app and MongoDB services with a persistent volume:

```yaml
services:
  flask-app:
    build: .
    ports:
      - "5000:5000"
    depends_on:
      - mongo
    environment:
      - MONGO_HOST=mongo
      - MONGO_PORT=27017

  mongo:
    image: mongo:6.0
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

`MONGO_HOST` is set to `mongo` (the service name) so Flask can resolve the MongoDB container via Docker's internal DNS. The `mongo-data` volume persists database data across container restarts.

### Step 3: Build and Test

```bash
docker-compose up --build
# App accessible at http://localhost:5000
```

![docker hub](./screenshots/dockerHub.jpeg)

### Step 4: Push to Docker Hub

```bash
docker login
docker tag cloud-assignment2files-flask-app yashjain0112/todo-flask-app:v1
docker push yashjain0112/todo-flask-app:v1
```

![Docker App](./screenshots/dockerApp.jpeg)


---

## Part 3: Deploying the Application on Minikube

### Step 1: Start Minikube

```bash
minikube start
kubectl get nodes
```

### Step 2: Create PersistentVolumeClaim for MongoDB

File: `mongo-pvc.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongo-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

### Step 3: Deploy MongoDB

File: `mongo-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo
  template:
    metadata:
      labels:
        app: mongo
    spec:
      containers:
        - name: mongo
          image: mongo:6.0
          ports:
            - containerPort: 27017
          volumeMounts:
            - name: mongo-storage
              mountPath: /data/db
      volumes:
        - name: mongo-storage
          persistentVolumeClaim:
            claimName: mongo-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: mongo
spec:
  selector:
    app: mongo
  ports:
    - port: 27017
      targetPort: 27017
```

### Step 4: Deploy Flask Application

File: `flask-deployment.yaml` (NodePort for Minikube)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: flask-app
  template:
    metadata:
      labels:
        app: flask-app
    spec:
      containers:
        - name: flask-app
          image: yashjain0112/todo-flask-app:v1
          ports:
            - containerPort: 5000
          env:
            - name: MONGO_HOST
              value: "mongo"
            - name: MONGO_PORT
              value: "27017"
---
apiVersion: v1
kind: Service
metadata:
  name: flask-app-service
spec:
  type: NodePort
  selector:
    app: flask-app
  ports:
    - port: 5000
      targetPort: 5000
```

### Step 5: Apply and Verify

```bash
kubectl apply -f mongo-pvc.yaml
kubectl apply -f mongo-deployment.yaml
kubectl apply -f flask-deployment.yaml

kubectl get pods
kubectl get services
kubectl get pvc
```

### Step 6: Access the Application

```bash
minikube service flask-app-service
```

![Screenshot](./screenshots/minikube.png)
![Screenshot](./screenshots/minikubeApp.png)

---

## Part 4: Deploying the Application on AWS EKS

### Step 1: Create EKS Cluster

```bash
eksctl create cluster --name todo-cluster --region us-east-1 --nodes 1 --node-type t3.micro --managed
```

### Step 2: Fix — Node Pod Limit

**Problem:** `t3.micro` instances have a hard limit of 4 pods per node (AWS ENI networking limit: 2 ENIs × 2 IPs − 1 = 4). All 4 slots were consumed by kube-system DaemonSets (`aws-node`, `kube-proxy`, `coredns`, `metrics-server`), leaving no room for application pods.

| Instance Type | ENIs | IPs per ENI | Max Pods |
|--------------|------|-------------|----------|
| t3.micro     | 2    | 2           | 4        |
| t3.small     | 3    | 4           | 11       |
| t3.medium    | 3    | 6           | 17       |

**Fix:** Created a new nodegroup with `t3.small` instances:

```bash
eksctl create nodegroup --cluster todo-cluster --name ng-small \
  --node-type t3.small --nodes 1 --nodes-min 1 --nodes-max 3
```

### Step 3: Fix — Install EBS CSI Driver

**Problem:** On EKS 1.23+, the in-tree EBS provisioner is deprecated. The PVC stayed Pending with error: `Waiting for a volume to be created by the external provisioner ebs.csi.aws.com`.

**Fix:**

```bash
# Install the addon
eksctl create addon --name aws-ebs-csi-driver --cluster todo-cluster --force

# Attach EBS CSI policy to node role
aws iam attach-role-policy \
  --role-name <NodeInstanceRole> \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy

# Restart CSI controller
kubectl rollout restart deployment/ebs-csi-controller -n kube-system
```

### Step 4: Fix — PVC Storage Class

**Problem:** PVC stuck in Pending because EKS did not know which storage class to use.

**Fix:** Added `storageClassName: gp2` to `mongo-pvc.yaml`:

```yaml
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp2
  resources:
    requests:
      storage: 1Gi
```

### Step 5: Update Flask Service to LoadBalancer

Changed the service type from `NodePort` to `LoadBalancer` for external access on EKS:

```yaml
spec:
  type: LoadBalancer
  selector:
    app: flask-app
  ports:
    - port: 80
      targetPort: 5000
```

### Step 7: Deploy to EKS

```bash
kubectl apply -f mongo-pvc.yaml
kubectl apply -f mongo-deployment.yaml
kubectl apply -f flask-deployment.yaml
```

App URL: `http://aa2ef7521b52a4c25bd390ad9a8971ca-1881386371.us-east-1.elb.amazonaws.com`

![Screenshot](./screenshots/AWS.png)

---

## Part 5: Deployments and ReplicaSets

### Step 1: Verify ReplicaSet

The `flask-deployment.yaml` specifies `replicas: 2`. The ReplicaSet was verified:

```bash
kubectl get deployments
# NAME        READY   UP-TO-DATE   AVAILABLE   AGE
# flask-app   2/2     2            2           36m
# mongo       1/1     1            1           111m

kubectl get rs
# NAME                  DESIRED   CURRENT   READY   AGE
# flask-app-58f559bd8   2         2         2       36m
```

> **[INSERT SCREENSHOT: kubectl get deployments and kubectl get rs]**

### Step 2: Test Self-Healing

One Flask pod was intentionally deleted to verify that Kubernetes automatically recreates it:

```bash
kubectl delete pod flask-app-58f559bd8-fw5wp
kubectl get pods -w
```

Kubernetes immediately detected the missing pod and created a replacement to maintain the desired replica count of 2.

> **[INSERT SCREENSHOT: Pod deletion and automatic recreation]**

### Step 3: Scale Up

```bash
kubectl scale deployment flask-app --replicas=4
kubectl get pods
```

The deployment scaled to 4 replicas successfully.

> **[INSERT SCREENSHOT: 4 Flask pods running after scale up]**

### Step 4: Scale Down

```bash
kubectl scale deployment flask-app --replicas=2
kubectl get pods
```

The deployment scaled back down to 2 replicas. Extra pods were terminated gracefully.

> **[INSERT SCREENSHOT: 2 Flask pods running after scale down]**

---


## Part 6: Rolling Update Strategy

### Steps Followed

#### 1. Updated `flask-deployment.yaml` with explicit rolling update strategy
Added the following strategy block to the deployment spec:
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```
- only 1 pod can be unavailable during the update
- only 1 extra pod can be created above the desired count during the update


#### 2. Applied the updated deployment
```bash
kubectl apply -f flask-deployment.yaml
```

#### 3. Triggered the rolling update
```bash
kubectl set image deployment/flask-app flask-app=yashjain0112/todo-flask-app:v2
```

#### 4. Monitored the rolling update progress
```bash
kubectl rollout status deployment/flask-app
kubectl get pods
```

Output confirmed a successful rollout:
```
Waiting for deployment "flask-app" rollout to finish: 1 of 2 updated replicas are available...
deployment "flask-app" successfully rolled out
```

#### 5. Tested rollback behavior
Built and deployed a deliberately broken v3 image to demonstrate Kubernetes protects the running version during a bad deploy:
```bash
kubectl set image deployment/flask-app flask-app=yashjain0112/todo-flask-app:v3
```
Kubernetes kept v2 running while v3 failed, then rolled back:
```bash
kubectl rollout undo deployment/flask-app
```
![Screenshot](./screenshots/rolloutStatus.png)

---

## Part 7: Health Monitoring

### Probe Configuration
Added the following probes to the `flask-deployment.yaml` container spec:

```yaml
livenessProbe:
  httpGet:
    path: /
    port: 5000
  initialDelaySeconds: 10     # Wait 10 seconds before first probe to allow app startup
  periodSeconds: 5            # Probe runs every 5 seconds
  failureThreshold: 3         # Pod must fail 3 consecutive checks before being marked unhealthy
readinessProbe:
  httpGet:
    path: /
    port: 5000
  initialDelaySeconds: 5      # Wait 5 seconds before first probe to allow app startup
  periodSeconds: 5            # Probe runs every 5 seconds
  failureThreshold: 3         # Pod must fail 3 consecutive checks before being marked unhealthy
```

- **livenessProbe** — checks if the pod is alive by hitting GET / every 5 seconds. If it fails 3 times in a row, Kubernetes restarts the pod automatically.
- **readinessProbe** — checks if the pod is ready to receive traffic. If it fails, Kubernetes removes the pod from the load balancer until it recovers.


### Steps Followed

#### 1. Applied updated deployment with probes
```bash
kubectl apply -f flask-deployment.yaml
kubectl get pods
```

#### 2. Tested health monitoring by causing a deliberate failure
Modified `app.py` to return a 500 error on the root route:
```python
@app.route("/")
@app.route("/uncompleted")
def tasks():
    abort(500)
```

Built and pushed as v3:
```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t yashjain0112/todo-flask-app:v3 \
  --push .

kubectl set image deployment/flask-app flask-app=yashjain0112/todo-flask-app:v3
kubectl get pods
```

#### 3. Observed Kubernetes restarting failing pods
The liveness probe detected the 500 errors and Kubernetes automatically restarted the pods, while keeping the healthy v2 pods running.

![Screenshot](./screenshots/restartFailed.png)

#### 4. Rolled back to stable version
```bash
kubectl rollout undo deployment/flask-app
kubectl get pods
```

![Screenshot](./screenshots/rollbackUnhealthy.png)


## Part 8: Alerting (Extra Credit)

#### 1. Installed Prometheus using Helm

Verified all components are running:
```bash
kubectl get pods | grep -E "prometheus|alertmanager"
```

#### 2. Created alert rules
Created `alert-rules.yaml` to fire when no Flask pods are ready:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: flask-app-alerts
  namespace: default
  labels:
    release: prometheus
spec:
  groups:
    - name: flask-app
      rules:
        - alert: FlaskAppDown
          expr: absent(kube_pod_status_ready{namespace="default", pod=~"flask-app.*", condition="true"})
          for: 30s
          labels:
            severity: critical
          annotations:
            summary: "Flask app is down!"
            description: "No flask-app pods are ready in the default namespace."
```

Applied it:
```bash
kubectl apply -f alert-rules.yaml
```


#### 3. Triggered the alert by scaling Flask to 0
```bash
kubectl scale deployment flask-app --replicas=0
```

#### 4. Monitored alert progression in Prometheus UI

Port-forwarded the Prometheus UI:
```bash
kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090
```

Observed the alert go through:
- **UNKNOWN** - metric not yet available
- **PENDING** - condition met, waiting 30s
- **FIRING** - alert active, sent to Alertmanager
![](./screenshots/inactive.png)
![](./screenshots/unknown.png)
![](./screenshots/pending.png)
![](./screenshots/firing.png)
#### 5. Verified alert in Alertmanager
Port-forwarded Alertmanager:
```bash
kubectl port-forward svc/prometheus-kube-prometheus-alertmanager 9093:9093
```

Confirmed FlaskAppDown alert was received by Alertmanager.

![Screenshot](./screenshots/alertManager.png)

#### 7. Restored the Flask deployment
```bash
kubectl scale deployment flask-app --replicas=2
kubectl get pods
```