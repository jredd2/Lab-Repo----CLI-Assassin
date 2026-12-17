# Kubernetes Multi-App Deployment & Observability Platform on Rancher Desktop

A production-grade, local DevSecOps sandbox simulating a high-availability, resource-constrained environment. This project demonstrates deploying containerized applications, configuring service-level ingress with `LoadBalancer` types, orchestrating zero-downtime rolling upgrades, and establishing an enterprise-grade observability stack with Prometheus and Grafana.

---

## 🏗️ Architecture & Core Networking Concepts

To expose running pods to the outside world, Kubernetes provides several Service types. This sandbox explores and implements these patterns:

### Kubernetes Service Types Explained

#### 1. ClusterIP (Default)
Exposes the Service on a cluster-internal IP. This service is **only** reachable from within the cluster.
```
  [ Traffic ] ───✖───> [ ClusterIP Service ] ───> [ Pods (Isolated) ]
```

#### 2. NodePort
Exposes the Service on each Node's IP at a static port (between 30000-32767). It is accessible externally via `<NodeIP>:<NodePort>`.
```
  [ Traffic ] ─────────> [ Node IP : NodePort ]
                                  │
                                  ▼
                         [ NodePort Service ] ───> [ Pods ]
```

#### 3. LoadBalancer (Used in this Project)
Exposes the Service externally using a cloud provider's load balancer (or a local controller like Klipper in K3s/Rancher Desktop). It automatically provisions a public/external IP and maps it directly to the service.
```
  [ Traffic ] ─────────> [ External LoadBalancer ]
                                  │
                                  ▼
                        [ LoadBalancer Service ] ───> [ Pods ]
```

#### 4. ExternalName
Maps a Service to a predefined external DNS name (DNS `CNAME` record) instead of utilizing pod selectors.
```
  [ ExternalName Service ] ───> [ external-db.example.com ]
```

---

## 🛠️ Prerequisites & Local Environment

- **Rancher Desktop** (with K3s / Kubernetes enabled)
- **WSL2 / Lima** (Backend VM environment)
- **kubectl** CLI
- **Helm v3** (Kubernetes Package Manager)
- **curl** (for API validation)

---

## 🚀 Step-by-Step Implementation

### Step 1: Deploying the Core Application (Mealie)

#### 1. Namespace Creation
Isolate all application resources inside a dedicated logical namespace:
```bash
kubectl create namespace mealie
```

#### 2. Bootstrap the Deployment YAML (Dry-Run Developer Technique)
To ensure syntactical correctness and adhere to declarative Infrastructure-as-Code (IaC) best practices, generate the baseline deployment manifest programmatically:
```bash
kubectl create deploy mealie --image=nginx --dry-run=client -o yaml | sudo tee mealie-deploy.yaml
```

#### 3. Configure the Declarative Manifest
Modify the generated file to target the official **GitHub Container Registry (GHCR)** image, specify the port, target namespace, and limit the deployment replica count for resource conservation:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: mealie
  name: mealie
  namespace: mealie
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mealie
  template:
    metadata:
      labels:
        app: mealie
    spec:
      containers:
      - image: ghcr.io/mealie-recipes/mealie:v3.28.0
        name: mealie
        ports:
        - containerPort: 9000
```

Apply the deployment configuration:
```bash
kubectl apply -f mealie-deploy.yaml
```

Verify that the Pod successfully schedules and transitions to the `Running` state:
```bash
kubectl get pods -n mealie
```
**Output:**
```text
NAME                      READY   STATUS    RESTARTS   AGE
mealie-678bfc9f47-lt9pt   1/1     Running   0          42m
```

---

### Step 2: Exposing the Application via LoadBalancer Service

Rather than relying on temporary port-forwarding, expose the deployment using a **LoadBalancer Service** to route external host traffic to the cluster:

```bash
kubectl expose deployment mealie --port=9000 --type=LoadBalancer --name=mealie-service -n mealie
```

#### Service Verification:
```bash
kubectl get svc -n mealie
```
**Output:**
```text
NAME             TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
mealie-service   LoadBalancer   10.43.218.175   127.0.0.1     9000:30756/TCP   10s
```
*Note: In Rancher Desktop, the integrated Klipper load balancer automatically binds the service's `EXTERNAL-IP` to localhost/`127.0.0.1`.*

#### Verify External Routing:
Validate that the web server is responsive on port `9000` via your host machine's browser or CLI:
```bash
curl http://localhost:9000
```

---

### Step 3: Managing the Application Lifecycle (Zero-Downtime Rollouts)

Perform a rolling upgrade to transition the application image from `v3.28.0` to `v3.33.0`:

```bash
kubectl set image deployment/mealie mealie=ghcr.io/mealie-recipes/mealie:v3.33.0 -n mealie
```

#### Monitor Live Cluster Rollout Events:
Track how the Kubernetes scheduler performs the rolling upgrade, ensuring zero downtime by scaling up the new ReplicaSet before terminating the old pods:

```bash
kubectl get events -n mealie --sort-by='.metadata.creationTimestamp'
```
**Kubernetes Event Streams Log:**
```text
LAST SEEN   TYPE     REASON             OBJECT                       MESSAGE
17m         Normal   Scheduled          pod/mealie-678bfc9f47-1t9pt  Successfully assigned mealie/mealie-678bfc9f47-1t9pt to lima-rancher-desktop
17m         Normal   Pulling            pod/mealie-678bfc9f47-1t9pt  Pulling image "ghcr.io/mealie-recipes/mealie:v3.28.0"
16m         Normal   Pulled             pod/mealie-678bfc9f47-1t9pt  Successfully pulled image "ghcr.io/mealie-recipes/mealie:v3.28.0" in 58.82s
16m         Normal   Created            pod/mealie-678bfc9f47-1t9pt  Container created
16m         Normal   Started            pod/mealie-678bfc9f47-1t9pt  Container started
...
2m15s       Normal   Scheduled          pod/mealie-7488f46fbc-ddjqh  Successfully assigned mealie/mealie-7488f46fbc-ddjqh to lima-rancher-desktop
2m50s       Normal   Pulling            pod/mealie-7488f46fbc-ddjqh  Pulling image "ghcr.io/mealie-recipes/mealie:v3.33.0"
109s        Normal   Pulled             pod/mealie-7488f46fbc-ddjqh  Successfully pulled image "ghcr.io/mealie-recipes/mealie:v3.33.0" in 1m1.46s
108s        Normal   Created            pod/mealie-7488f46fbc-ddjqh  Container created
107s        Normal   Started            pod/mealie-7488f46fbc-ddjqh  Container started
105s        Normal   Killing            pod/mealie-678bfc9f47-1t9pt  Stopping container mealie
2m52s       Normal   SuccessfulCreate   replicaset/mealie-7488f46fbc Created pod: mealie-7488f46fbc-ddjqh
17m         Normal   ScalingReplicaSet  deployment/mealie            Scaled up replica set mealie-678bfc9f47 from 0 to 1
2m52s       Normal   ScalingReplicaSet  deployment/mealie            Scaled up replica set mealie-7488f46fbc from 0 to 1
106s        Normal   ScalingReplicaSet  deployment/mealie            Scaled down replica set mealie-678bfc9f47 from 1 to 0
```

---

## 📊 Step 4: Cluster Observability with Prometheus & Grafana

To monitor node metrics, CPU allocation, memory usage, and active pod deployment states, set up a centralized observability pipeline.

### 1. Install kube-prometheus-stack via Helm
Deploy the official Prometheus operator, Grafana, Node Exporters, and state metric collectors into a dedicated monitoring namespace:

```bash
# Add the Prometheus Community helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install the stack
helm install prometheus prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

Verify that all monitoring components are successfully running and scheduled:
```bash
kubectl get pods -n monitoring
```
**Output:**
```text
NAME                                                     READY   STATUS    RESTARTS   AGE
alertmanager-prometheus-kube-prometheus-alertmanager-0   2/2     Running   0          5m
prometheus-grafana-7ff67f8bc6-6mshd                      3/3     Running   0          5m
prometheus-kube-prometheus-operator-76c7c4f5bd-gkgv4     1/1     Running   0          5m
prometheus-kube-state-metrics-757c9c9f74-q8xwl           1/1     Running   0          5m
prometheus-prometheus-node-exporter-2lts8                1/1     Running   0          5m
prometheus-prometheus-kube-prometheus-prometheus-0       2/2     Running   0          5m
```

### 2. Expose the Grafana Dashboard using LoadBalancer
By default, the Grafana service is exposed as `ClusterIP` (internal only). Patch the service configuration dynamically to utilize the local Rancher Desktop load balancer:

```bash
kubectl patch svc prometheus-grafana -n monitoring -p '{"spec": {"type": "LoadBalancer"}}'
```

Verify the service status and locate the external entry point:
```bash
kubectl get svc -n monitoring | grep prometheus-grafana
```
**Output:**
```text
prometheus-grafana    LoadBalancer   10.43.120.45   127.0.0.1   80:31254/TCP   6m
```

### 3. Access and Utilize Grafana
1. Open your web browser and navigate to `http://localhost:80` (or the mapped HTTP port).
2. **Default Credentials:** 
   - **Username:** `admin`
   - **Password:** `prom-operator`
3. Navigate to **Dashboards** -> Select **Kubernetes / Compute Resources / Cluster** to view real-time node memory profiles, CPU ceilings, and active pod health indicators.

---

## 💡 Core Takeaways & DevSecOps Insights

- **IaC Automation:** Utilizing declarative YAML specifications is the industry standard for managing infrastructure state. Programmatic bootstrapping using `kubectl --dry-run` protects against manual human errors.
- **Resource Constraints Handling:** Operating a single-replica strategy in a local homelab environment simulates resource budget management in strict/restricted production nodes.
- **Zero Downtime Verification:** By analyzing `kubectl get events`, we can visually track how the scheduler safely balances traffic using rolling updates.
- **Real-Time Observability:** Combining Prometheus metric scrapers with Grafana visualizers gives platform administrators the necessary observability to detect performance degradations, pod crashes, or resource exhaustion.
