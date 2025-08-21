# kubedock-helm-chart

Helm chart to deploy [kubedock](https://github.com/joyrex2001/kubedock) with required RBAC and a Service.

- Upstream project: https://github.com/joyrex2001/kubedock
- This chart: https://github.com/apolovenckov/kubedock-helm-chart

## Installation

From the local `chart` directory:

```
helm upgrade --install kubedock chart \
  --namespace kubedock --create-namespace
```

From your GitHub Pages Helm repo (after you publish it):

```
helm repo add kubedock https://apolovenckov.github.io/kubedock-helm-chart
helm repo update
helm upgrade --install kubedock kubedock/kubedock \
  --namespace kubedock --create-namespace
```

## Values

Key parameters configurable via `values.yaml`:

- image: `repository`, `tag`, `pullPolicy`, `imagePullSecrets`
- replicaCount: Deployment replicas
- serviceAccount: `create`, `name`, `annotations`
- rbac: `create`, `rules` (override the full rules list)
- resources: `limits`/`requests`
- containerPort: container port
- service: `enabled`, `type`, `port`, `headless`, `annotations`, `labels`
- args: full override of container args (if empty, args are built from `config`)
- config: `timeout`, `requestCpu`, `requestMemory`, `disableDind`, `reverseProxy`, `reapmax`, `extraArgs`
- podAnnotations, podLabels, nodeSelector, tolerations, affinity, priorityClassName

Minimal example `values.yaml`:

```yaml
replicaCount: 1
image:
  repository: joyrex2001/kubedock
  tag: "0.18.1"
serviceAccount:
  create: true
rbac:
  create: true
service:
  enabled: true
  type: ClusterIP
  headless: false
  port: 2475
config:
  timeout: "20m0s"
  requestCpu: "1"
  requestMemory: "2Gi"
  disableDind: true
  reverseProxy: true
  reapmax: "60m"
```

Override container args (for full manual control):

```yaml
args:
  - "server"
  - "--namespace=my-namespace"
  - "--service-account=my-sa"
  - "--timeout=30m"
  - "--request-cpu=2"
  - "--request-memory=3Gi"
  - "--reverse-proxy"
  - "--reapmax=90m"
```

Note: values in `args` are not templated by Helm. If you need dynamic namespace/SA, leave `args` empty and use `config` — the template injects `.Release.Namespace` and the ServiceAccount name.

### Headless Service

- Enable headless mode via `service.headless: true`. This sets `clusterIP: None` on the Service. When `headless` is true, the `type` field is ignored.

## Chart Contents

- ServiceAccount (optional)
- Role + RoleBinding (optional)
- Deployment
- Service (optional)

## Compatibility

- Kubernetes: 1.20+
- Helm 3 required

## License and Credits

- kubedock project and license: https://github.com/joyrex2001/kubedock
- This chart is maintained at: https://github.com/apolovenckov/kubedock-helm-chart
