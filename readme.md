# Kubernetes HPA + k3s (k3d) + Grafana — Início Rápido (Sem Código)

Este guia resume os passos que seguimos para fazer o **autoescalonamento (HPA)** funcionar em um cluster **k3s** local (via **k3d**) e para visualizar tudo com **Grafana + Prometheus** — sem precisar de código.

> TL;DR: Crie um cluster k3d, implante uma aplicação NGINX com requisições de recursos, adicione um HPA, instale o kube‑prometheus‑stack e abra os dashboards de Kubernetes já inclusos no Grafana.

-----

## 1\) Crie um cluster k3s com k3d (com porta mapeada para os serviços)

```bash
# Instale o k3d se necessário
# macOS:   brew install k3d
# Linux:   curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# Crie o cluster "aula" e mapeie host:30080 -> cluster LB:80
k3d cluster create aula \
  --agents 1 \
  -p "30080:80@loadbalancer"
```

Verifique o acesso e as métricas:

```bash
kubectl cluster-info
kubectl get nodes
kubectl top nodes            # o metrics-server já vem com o k3s; se der erro, espere um pouco
```

-----

## 2\) Manifestos da aplicação (namespace, config, deployment, service)

Salve o conteúdo a seguir como **`k8s.yaml`** e aplique com `kubectl apply -f k8s.yaml`.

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
          # O HPA compara o uso com as requisições (requests) — mantenha valores realistas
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
# Use LoadBalancer (k3s ServiceLB) — exposto pelo mapeamento de porta do k3d no host:30080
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

Aplique e teste:

```bash
kubectl apply -f k8s.yaml
kubectl -n aula-k8s get deploy,svc,pods
curl http://localhost:30080
```

> **Dica:** Se preferir usar `NodePort`, mude `type: NodePort` e defina `nodePort: 30080` — mas com k3d é mais limpo manter `LoadBalancer` e mapear as portas na criação do cluster.

-----

## 3\) Horizontal Pod Autoscaler (HPA)

Salve como **`web-hpa.yaml`** e aplique com `kubectl apply -f web-hpa.yaml`.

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

Verifique o HPA:

```bash
kubectl -n aula-k8s get hpa web-hpa
kubectl -n aula-k8s top pods
```

> O HPA escalona com base no **uso vs. requisições (requests)**. Se o escalonamento não for acionado, diminua o `averageUtilization` (ex: para 30) ou aumente o tráfego.

-----

## 4\) Gere carga (dentro do cluster)

```bash
kubectl -n aula-k8s run load --image=busybox:1.36 --restart=Never \
  -- /bin/sh -c 'while true; do wget -qO- http://web-svc.aula-k8s.svc.cluster.local > /dev/null; done'

# Observe o escalonamento
kubectl -n aula-k8s get hpa -w
kubectl -n aula-k8s get deploy web -w

# Pare a carga depois
kubectl -n aula-k8s delete pod load
```

-----

## 5\) Instale o Grafana + Prometheus (kube-prometheus-stack)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
```

Obtenha a senha do Grafana e abra a interface:

```bash
kubectl -n monitoring get secret monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d; echo

kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
# abra: http://localhost:3000   (usuário: admin, senha: a que foi gerada acima)
```

(Opcional) Exponha com LoadBalancer em vez de port-forward:

```bash
kubectl -n monitoring patch svc monitoring-grafana -p '{"spec":{"type":"LoadBalancer"}}'
kubectl -n monitoring get svc monitoring-grafana
```

-----

## 6\) Use o Grafana (nenhuma configuração necessária)

**Dashboards → Browse**, procure por **“Kubernetes / Compute Resources”**:

  - **Cluster** — visão geral
  - **Namespace (Pods)** — defina **Namespace = `aula-k8s`**
  - **Workload** — defina **Namespace = `aula-k8s`**, **Workload = `web`**
  - **Pod** — detalhe os pods `web-...` individuais

Defina o intervalo de tempo para **Last 15 minutes** e a atualização para **5s** para observar o HPA escalonar em tempo real.

### Explore (consultas ad-hoc, Prometheus)

  - **Réplicas atuais do HPA**
    ```promql
    kube_horizontalpodautoscaler_status_current_replicas{namespace="aula-k8s",horizontalpodautoscaler="web-hpa"}
    ```
  - **Réplicas desejadas pelo HPA**
    ```promql
    kube_horizontalpodautoscaler_status_desired_replicas{namespace="aula-k8s",horizontalpodautoscaler="web-hpa"}
    ```
  - **Uso de CPU (cores) por pod web**
    ```promql
    sum by(pod) (rate(container_cpu_usage_seconds_total{namespace="aula-k8s",pod=~"web-.*",container!="POD"}[2m]))
    ```
  - **Memória (bytes) por pod web**
    ```promql
    sum by(pod) (container_memory_working_set_bytes{namespace="aula-k8s",pod=~"web-.*",container!="POD"})
    ```

### Crie um mini dashboard “Visão Geral do HPA” (apenas na interface)

1.  **Dashboards → New → New dashboard → Add visualization**
2.  Painel “Réplicas atuais vs. desejadas do HPA” (Time series): use as duas consultas de HPA acima.
3.  Painel “CPU dos pods web (cores)” (Time series): use a consulta de CPU acima.
4.  Painel “Memória dos pods web (bytes)” (Time series): use a consulta de Memória acima.
    Salve como **HPA Overview**.

-----

## 7\) Solução de problemas rápidos

  - **`kubectl` não consegue conectar (servidor de API / porta errada)**
    Verifique se o contexto do k3d está ativo:

    ```bash
    kubectl config current-context
    # deve ser k3d-aula
    ```

  - **`kubectl top` falha**: o metrics-server não está pronto → espere 30-60s e tente novamente.

  - **Pod travado em `ContainerCreating` (lentidão para baixar a imagem)**
    Faça o pull da imagem e importe para o k3d:

    ```bash
    IMG=$(kubectl -n kubernetes-dashboard get deploy kdash-kubernetes-dashboard-web \
      -o jsonpath='{.spec.template.spec.containers[0].image}')
    docker pull "$IMG"
    k3d image import "$IMG" -c aula
    ```

  - **Serviço mostra `ERR_SSL_PROTOCOL_ERROR`**
    Use **HTTP** (ex: `http://localhost:3000` para o Grafana).

  - **HPA nunca escalona**
    Diminua o alvo de CPU (ex: 30%), gere mais carga ou aumente o uso de CPU do contêiner (carga de trabalho mais pesada). Garanta que o Deployment tenha **resources.requests**.

-----

## 8\) Limpeza

```bash
# Aplicação + HPA
kubectl delete ns aula-k8s

# Stack de monitoramento
helm uninstall monitoring -n monitoring
kubectl delete ns monitoring

# Cluster k3d
k3d cluster delete aula
```

-----

### Apêndice: Início rápido em um arquivo

```bash
# 1) Crie o cluster
k3d cluster create aula --agents 1 -p "30080:80@loadbalancer"

# 2) Aplique a app + svc
kubectl apply -f k8s.yaml

# 3) Aplique o HPA
kubectl apply -f web-hpa.yaml

# 4) Instale o Grafana + Prometheus
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace

# 5) Abra o Grafana
kubectl -n monitoring get secret monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
# http://localhost:3000  (usuário: admin, senha: a que foi gerada acima)
```
