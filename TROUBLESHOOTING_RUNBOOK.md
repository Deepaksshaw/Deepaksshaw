# Master DevOps Engineering Runbook: 15 Live Projects, Architectures & Troubleshooting Guide

## Phase 1: CI/CD & Container Engineering

### Project 1: Multi-Stage & Multi-Arch Container Pipeline
* **Repository:** `devops-multi-arch-ci`
* **Architecture:**
```text
[Node.js Source] ─► [Stage 1: Builder (node:20-alpine)] ─► [Stage 2: Runtime (USER node)]
                                                                 │
                                                     (Docker Buildx + QEMU)
                                                      ┌──────────┴──────────┐
                                                      ▼                     ▼
                                               [linux/amd64]         [linux/arm64]
                                                      └──────────┬──────────┘
                                                                 ▼
                                                   [Docker Hub OCI Index]
```
* **Errors Faced & Troubleshooting:**
  1. **`unknown flag: --name` on `docker buildx create`:**
     * *Root Cause:* `docker-buildx` CLI plugin was missing on Linux Mint, causing Docker to interpret `buildx` as a flag.
     * *Fix:* Installed `sudo apt install -y docker-buildx` and registered QEMU emulators via `docker run --privileged --rm tonistiigi/binfmt --install all`.
  2. **`lookup Deepaksshaw: no such host` during `docker buildx build --push`:**
     * *Root Cause:* Docker requires repository names to be all lowercase; uppercase characters cause Docker to parse the username as a registry hostname.
     * *Fix:* Changed image tag from `Deepaksshaw/multi-arch-demo:v1.0` to `deepaksshaw/multi-arch-demo:v1.0`.

---

### Project 2: Automated DevSecOps CI with GitHub Actions
* **Repository:** `devops-multi-arch-ci`
* **Architecture:**
```text
[git push main] ─► [Job 1: npm test + Trivy Scan (CRITICAL gate)] ─► [Job 2: Buildx Multi-Arch Push]
```
* **Errors Faced & Troubleshooting:**
  1. **Trivy Scanner failed with `Total: 2 (CRITICAL: 2)` (`cross-spawn` and `tar`):**
     * *Root Cause:* The base `node:20-alpine` runtime image bundled global `npm` and `yarn` CLI tools containing transitive CVEs.
     * *Fix:* Hardened the runtime stage in `Dockerfile` by stripping unused package managers (`RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /opt/yarn*`), passing Trivy with 0 critical CVEs.

---

### Project 3: Self-Hosted Jenkins CI/CD Pipeline (DooD)
* **Repository:** `devops-jenkins-cicd-pipeline`
* **Architecture:**
```text
[GitHub SCM] ─► [custom-jenkins:lts + /var/run/docker.sock] ─► [Build] ─► [Container IP Smoke Test] ─► [Docker Hub]
```
* **Errors Faced & Troubleshooting:**
  1. **`apt-get update` failed with `404 Not Found` during Jenkins image build:**
     * *Root Cause:* The Docker apt repository URL was truncated.
     * *Fix:* Replaced apt installation with multi-stage binary copy (`COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker`) and passed `--group-add ${DOCKER_GID}` at runtime for socket permissions.
  2. **`curl: (7) Failed to connect to localhost port 3005` in Test Stage:**
     * *Root Cause:* Inside a Docker-outside-of-Docker (DooD) container, `localhost` refers to Jenkins itself rather than the host network where port `3005` was mapped.
     * *Fix:* Queried the ephemeral test container's bridge IP directly (`docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'`) and ran `curl` against `http://${CONTAINER_IP}:3000/`.

---

### Project 4: Private Container Registry & Web UI
* **Repository:** `devops-private-registry`
* **Architecture:**
```text
[Docker Client] ─► [private-registry (registry:2, Port 5000, htpasswd auth)] ◄─ [private-registry-ui (Port 8081)]
```
* **Errors Faced & Troubleshooting:**
  1. **`unknown shorthand flag: 'd' in -d` on `docker compose up -d`:**
     * *Root Cause:* Docker Compose V2 plugin was missing.
     * *Fix:* Installed `docker-compose-v2` and generated bcrypt credentials via `httpd:2-alpine` (`htpasswd -Bbn`).

---

## Phase 2: Infrastructure as Code & Configuration Management

### Project 5: Server Provisioning & CIS Hardening with Ansible
* **Repository:** `devops-ansible-hardening`
* **Architecture:**
```text
[Ansible Control Node] ─(SSH Key + become: yes)─► [Managed Node: Ubuntu 24.04]
                                                    ├─ Creates 'devops' sudo user
                                                    ├─ Disables PermitRootLogin & PasswordAuth
                                                    └─ Deploys Jinja2 Nginx + Handlers
```
* **Verification & Idempotency:**
  * Run 1 (`ansible_user=root`): `ok=11, changed=9, failed=0`.
  * Run 2 (`ansible_user=devops` after root SSH lockdown): `ok=9, changed=0, failed=0`.

---

### Project 6: Three-Tier AWS Cloud Infrastructure with Terraform
* **Repository:** `devops-terraform-3tier-aws`
* **Architecture:**
```text
[AWS VPC 10.0.0.0/16]
 ├─ Public Web Subnet (10.0.1.0/24) ─► Internet Gateway + Security Group (80/22) + EC2 Web Tier
 ├─ Private App Subnet (10.0.2.0/24)
 └─ Private DB Subnet (10.0.3.0/24)
```
* **Errors Faced & Troubleshooting:**
  1. **HashiCorp download `429 Too Many Requests` & `LocalStack Exited (55)`:**
     * *Root Cause:* HashiCorp rate-limited direct CLI downloads, and LocalStack required an auth token.
     * *Fix:* Extracted the Terraform binary from `hashicorp/terraform:1.10.5` Docker image and switched the local AWS emulator to open-source **Moto Server** (`motoserver/moto:latest`) on port `4566`.
  2. **`dial tcp [::1]:4566: connect: connection refused`:**
     * *Root Cause:* `terraform apply` ran before `moto-aws` was started.
     * *Fix:* Started `moto-aws` container and provisioned all 9 AWS resources cleanly.

---

### Project 7: Terraform Remote State & IaC CI Automation
* **Repository:** `devops-terraform-3tier-aws`
* **Architecture:**
```text
[GitHub Actions CI] ─► terraform fmt -check + validate
[terraform apply]   ─► [DynamoDB: terraform-state-locks] + [S3: devops-tfstate-deepak (Versioned)]
```
* **Key Execution Steps:**
  * Bootstrapped S3 bucket with versioning and DynamoDB table (`LockID`), configured `backend "s3"`, ran `terraform init -migrate-state -force-copy`, deleted local `.tfstate`, and verified state retrieval from S3 via `terraform state list`.

---

## Phase 3: Kubernetes & Red Hat OpenShift Orchestration

### Project 8: Production Multi-Tier Kubernetes Deployment
* **Repository:** `devops-k8s-multitier-app`
* **Architecture:**
```text
[NodePort 30080] ─► [backend-api Deployment (2 Replicas + Probes)] ─► [ConfigMap + Secret]
                                                                             │
                                                         [redis StatefulSet + 1Gi local-path PVC]
```
* **Errors Faced & Troubleshooting:**
  1. **`ImagePullBackOff` & `ctr: content digest not found` on `k3d image import`:**
     * *Root Cause:* Multi-arch OCI indexes caused missing platform blobs when saved without specifying architecture, and `:latest` forced `Always` pull policy.
     * *Fix:* Exported single-platform tarballs (`docker save --platform linux/amd64 <image> | docker exec -i k3d-devops-k8s-server-0 ctr --namespace k8s.io images import -`) and patched `imagePullPolicy: IfNotPresent`.

---

### Project 9: Helm v3 Chart Packaging & Release Management
* **Repository:** `devops-helm-multitier-chart`
* **Architecture:**
```text
[Helm Chart: multi-tier-app]
 ├─ values-dev.yaml  ─► [Release: app-dev (ns: dev, 1 replica, NodePort 30081)]
 └─ values-prod.yaml ─► [Release: app-staging (ns: staging, 2 replicas, NodePort 30082)]
```
* **Key Execution Steps:**
  * Extracted Helm v3 from `alpine/helm:latest`, parameterized templates using `{{ .Release.Name }}` and `{{ .Values.* }}`, validated with `helm lint`, and deployed isolated releases via `helm upgrade --install`.

---

### Project 10: GitOps Continuous Delivery with ArgoCD
* **Repository:** `devops-argocd-gitops`
* **Architecture:**
```text
[GitHub: devops-helm-multitier-chart] ◄─(Polls)─ [ArgoCD Controller] ─(Reconciles)─► [ns: gitops-prod]
```
* **Errors Faced & Troubleshooting:**
  1. **Clipboard URL path truncation during `helm repo add`:**
     * *Root Cause:* Browser/clipboard stripped subdomains/paths from `https://` URLs.
     * *Fix:* Installed ArgoCD directly via OCI registry (`oci://ghcr.io/argoproj/argo-helm/argo-cd`) and constructed `repoURL` via concatenated shell variables. Verified `selfHeal: true` by deleting live pods and confirming automatic recreation.

---

### Project 11: Red Hat OpenShift S2I & TLS Edge Routing
* **Repository:** `devops-openshift-s2i-cicd`
* **Architecture:**
```text
[GitHub Repo] ─► [OpenShift S2I BuildConfig (nodejs:20-ubi9)] ─► [ImageStream] ─► [Deployment (PORT=8080)] ─► [TLS Edge Route]
```
* **Errors Faced & Troubleshooting:**
  1. **`login: unrecognized option '--token'` when running `oc` container:**
     * *Root Cause:* `quay.io/openshift/origin-cli:latest` defaulted to `/bin/sh`, invoking Linux `/bin/login`.
     * *Fix:* Added `--entrypoint /usr/bin/oc` to the Docker alias function.
  2. **OpenShift Route returned `Application is not available`:**
     * *Root Cause:* OpenShift's S2I Service routed traffic to port `8080`, while `server.js` defaulted to port `3000`.
     * *Fix:* Ran `oc set env deployment/s2i-node-demo PORT=8080` to align ports and serve live JSON over HTTPS.

---

### Project 12: Zero-Downtime Blue/Green & Canary Deployments
* **Repository:** `devops-k8s-blue-green-canary`
* **Architecture:**
```text
[Traefik IngressRoute] ─┬─ 80% Weight ─► [svc-blue-v1 (Stable)]
                        └─ 20% Weight ─► [svc-green-v2 (Canary)] ─► Cutover to 100% Green
```
* **Errors Faced & Troubleshooting:**
  1. **`404 page not found` using `TraefikService` & `weight: 0` still routing traffic:**
     * *Root Cause:* Traefik v3.6 blocks cross-namespace `TraefikService` references by default and keeps `weight: 0` backends in rotation unless removed.
     * *Fix:* Defined weighted services directly inside `IngressRoute` (`80/20` split) and removed `svc-blue-v1` from the route definition for a clean `100%` Green cutover.

---

## Phase 4: Observability, SRE & DevSecOps

### Project 13: Full-Stack Monitoring with Prometheus & Grafana
* **Repository:** `devops-k8s-prometheus-grafana`
* **Architecture:**
```text
[Kubelet + kube-state-metrics] ─► [Prometheus Server (ns: monitoring)] ─► [Grafana Dashboards (Port 3000)]
```
* **Errors Faced & Troubleshooting:**
  1. **Grafana pod stuck at `2/3 Running` & `context deadline exceeded` on `/metrics`:**
     * *Root Cause:* `256Mi` memory limit was too tight for Grafana + two dashboard sidecars.
     * *Fix:* Increased Grafana memory limit to `512Mi` in `values-lite.yaml` and ran `helm upgrade`.
  2. **`Login failed: Unknown error occurred` in Grafana UI:**
     * *Root Cause:* SQLite `grafana.db` lock / secret mismatch after pod restart.
     * *Fix:* Deleted the Grafana pod to initialize a clean `emptyDir` database with `admin` / `DevOpsGrafana2026` and restarted port-forwarding.

---

### Project 14: Centralized Kubernetes Logging with Grafana Loki
* **Repository:** `devops-k8s-loki-logging`
* **Architecture:**
```text
[/var/log/pods] ─► [Promtail DaemonSet] ─► [Grafana Loki (Port 3100)] ─► [Grafana Explore (LogQL)]
```
* **Errors Faced & Troubleshooting:**
  1. **`parse error at line 1, col 1: syntax error: unexpected IDENTIFIER` in Grafana Explore:**
     * *Root Cause:* LogQL requires curly-brace label selectors rather than empty/plain-text queries.
     * *Fix:* Queried `{namespace="default"}` in Code mode and streamed live Nginx access logs from `demo-monitored-app`.

---

### Project 15: DevSecOps Secret Scanning & Kyverno CEL Policies
* **Repository:** `devops-k8s-devsecops-kyverno`
* **Architecture:**
```text
[Staged Git Commit] ─► [Gitleaks Scan] ─► [kubectl apply] ─► [Kyverno v1.20 CEL ValidatingPolicy]
                                                                ├─ ❌ Denies root pods / missing limits
                                                                └─ ✅ Admits hardened non-root pods
```
* **Errors Faced & Troubleshooting:**
  1. **`admission webhook "validate-policy.kyverno.svc" denied the request: kyverno.io/v1 ClusterPolicy removed in v1.20`:**
     * *Root Cause:* Kyverno v1.20 deprecated and removed legacy `ClusterPolicy` creation in favor of CEL-based policies.
     * *Fix:* Migrated policy to `apiVersion: policies.kyverno.io/v1`, `kind: ValidatingPolicy` using Common Expression Language (`object.spec.containers.all(...)`), blocking `insecure-root-pod` while admitting `secure-compliant-app`.
