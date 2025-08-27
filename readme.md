# Kubernetes HPA + k3s (k3d) + Grafana — Quickstart (Zero-Code)

This guide summarizes the steps we covered to get **autoscaling (HPA)** working on a local **k3s** cluster (via **k3d**) and to visualize everything with **Grafana + Prometheus** — no coding required.

> TL;DR: Create a k3d cluster, deploy an NGINX app with resource requests, add an HPA, install kube‑prometheus‑stack, and open Grafana’s built-in Kubernetes dashboards.

---

## 1) Create a k3s cluster with k3d (port mapped for services)

```bash
# Install k3d if needed
# macOS:  brew install k3d
# Linux:  curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# Create cluster "aula" and map host:30080 -> cluster LB:80
k3d cluster create aula \
  --agents 1 \
  -p "30080:80@loadbalancer"
```

Verify access & metrics:
```bash
kubectl cluster-info
kubectl get nodes
kubectl top nodes            # metrics-server is bundled with k3s; if it errors, wait a bit
```

---

## 2) App manifests (namespace, config, deployment, service)

Save the following as **`k8s.yaml`** and apply with `kubectl apply -f k8s.yaml`.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: aula-k8s
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-cm
  namespace: aula-k8s
data:
  index.html: |
    <h1>Olá, Kubernetes (k3s)!</h1>
    <p>Servido via ConfigMap.</p>
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: aula-k8s
data:
  DATABASE_URL: "mysql://user:password@mysql:3306/dbname"
  API_KEY: "1234567890abcdef"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: aula-k8s
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          env:
            - name: DATABASE_URL
              valueFrom:
                configMapKeyRef: { name: app-config, key: DATABASE_URL }
            - name: API_KEY
              valueFrom:
                configMapKeyRef: { name: app-config, key: API_KEY }
          volumeMounts:
            - name: html
              mountPath: /usr/share/nginx/html
              readOnly: true
          # HPA compares usage vs requests — keep realistic values
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          readinessProbe:
            httpGet: { path: "/", port: 80 }
            initialDelaySeconds: 2
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: "/", port: 80 }
            initialDelaySeconds: 5
            periodSeconds: 10
      volumes:
        - name: html
          configMap: { name: web-cm }
---
# Use LoadBalancer (k3s ServiceLB) — exposed via k3d port mapping on host:30080
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  namespace: aula-k8s
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: 80
```

Apply & test:
```bash
kubectl apply -f k8s.yaml
kubectl -n aula-k8s get deploy,svc,pods
curl http://localhost:30080
```

> **Tip:** If you prefer NodePort instead, change `type: NodePort` and set `nodePort: 30080` — but with k3d it’s cleaner to keep `LoadBalancer` and map ports at cluster creation.

---

## 3) Horizontal Pod Autoscaler (HPA)

Save as **`web-hpa.yaml`** and apply with `kubectl apply -f web-hpa.yaml`.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
  namespace: aula-k8s
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
    - type: Resource
      resource:
        name: memory
        target:
          type: AverageValue
          averageValue: 200Mi
```

Check HPA:
```bash
kubectl -n aula-k8s get hpa web-hpa
kubectl -n aula-k8s top pods
```

> HPA scales based on **usage vs requests**. If scaling doesn’t trigger, lower `averageUtilization` (e.g., 30) or increase traffic.

---

## 4) Generate load (inside the cluster)

```bash
kubectl -n aula-k8s run load --image=busybox:1.36 --restart=Never \
  -- /bin/sh -c 'while true; do wget -qO- http://web-svc.aula-k8s.svc.cluster.local > /dev/null; done'

# Watch scaling
kubectl -n aula-k8s get hpa -w
kubectl -n aula-k8s get deploy web -w

# Stop load later
kubectl -n aula-k8s delete pod load
```

---

## 5) Install Grafana + Prometheus (kube-prometheus-stack)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
```

Get the Grafana password & open UI:
```bash
kubectl -n monitoring get secret monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d; echo

kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
# open: http://localhost:3000   (user: admin, pass: above)
```

(Optional) Expose with LoadBalancer instead of port-forward:
```bash
kubectl -n monitoring patch svc monitoring-grafana -p '{"spec":{"type":"LoadBalancer"}}'
kubectl -n monitoring get svc monitoring-grafana
```

---

## 6) Use Grafana (no config needed)

**Dashboards → Browse**, search **“Kubernetes / Compute Resources”**:
- **Cluster** — overall view
- **Namespace (Pods)** — set **Namespace = `aula-k8s`**
- **Workload** — set **Namespace = `aula-k8s`**, **Workload = `web`**
- **Pod** — drill into individual `web-...` pods

Set time range to **Last 15 minutes** and refresh to **5s** to watch HPA scale in real time.

### Explore (ad-hoc queries, Prometheus)
- **HPA current replicas**  
  ```promql
  kube_horizontalpodautoscaler_status_current_replicas{namespace="aula-k8s",horizontalpodautoscaler="web-hpa"}
  ```
- **HPA desired replicas**  
  ```promql
  kube_horizontalpodautoscaler_status_desired_replicas{namespace="aula-k8s",horizontalpodautoscaler="web-hpa"}
  ```
- **Pod CPU usage (cores) per web pod**  
  ```promql
  sum by(pod) (rate(container_cpu_usage_seconds_total{namespace="aula-k8s",pod=~"web-.*",container!="POD"}[2m]))
  ```
- **Pod Memory (bytes) per web pod**  
  ```promql
  sum by(pod) (container_memory_working_set_bytes{namespace="aula-k8s",pod=~"web-.*",container!="POD"})
  ```

### Create a mini “HPA Overview” dashboard (UI-only)
1. **Dashboards → New → New dashboard → Add visualization**
2. Panel “HPA current vs desired replicas” (Time series): use the two HPA queries above.
3. Panel “Web pods CPU (cores)” (Time series): use CPU query above.
4. Panel “Web pods Memory (bytes)” (Time series): use Memory query above.  
Save as **HPA Overview**.

---

## 7) Troubleshooting quick hits

- **kubectl fails to connect (wrong API server / port)**  
  Make sure k3d context is active:
  ```bash
  kubectl config current-context
  # should be k3d-aula
  ```

- **`kubectl top` fails**: metrics-server not ready → wait 30–60s and retry.

- **Pod stuck in `ContainerCreating` (image pull slowness)**  
  Pre-pull and import into k3d:
  ```bash
  IMG=$(kubectl -n kubernetes-dashboard get deploy kdash-kubernetes-dashboard-web \
    -o jsonpath='{.spec.template.spec.containers[0].image}')
  docker pull "$IMG"
  k3d image import "$IMG" -c aula
  ```

- **Service shows ERR_SSL_PROTOCOL_ERROR**  
  Use **HTTP** (e.g., `http://localhost:3000` for Grafana).

- **HPA never scales**  
  Lower CPU target (e.g., 30%), generate more load, or raise container CPU usage (heavier workload). Ensure Deployment has **resources.requests**.

---

## 8) Clean up

```bash
# App + HPA
kubectl delete ns aula-k8s

# Monitoring stack
helm uninstall monitoring -n monitoring
kubectl delete ns monitoring

# k3d cluster
k3d cluster delete aula
```

---

### Appendix: One-file quickstart

```bash
# 1) Create cluster
k3d cluster create aula --agents 1 -p "30080:80@loadbalancer"

# 2) Apply app + svc
kubectl apply -f k8s.yaml

# 3) Apply HPA
kubectl apply -f web-hpa.yaml

# 4) Install Grafana + Prometheus
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace

# 5) Open Grafana
kubectl -n monitoring get secret monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
# http://localhost:3000  (user: admin, pass: above)
```
