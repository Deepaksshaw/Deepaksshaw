# Hi, I'm Deepak Shaw 👋

**DevOps & Cloud Infrastructure Engineer** specializing in **Containerization, CI/CD Automation, Infrastructure as Code (Terraform & Ansible), Kubernetes, Red Hat OpenShift, Observability, and DevSecOps**.

Below is an end-to-end **15-Project DevOps Engineering Portfolio** featuring production-grade architectures, automated security gates, GitOps delivery, and full-stack observability—all built, tested, and documented with working code.

---

## 🛠️ Core Tech Stack
* **Containers & Orchestration:** Docker, Docker Buildx (Multi-Arch), Kubernetes (`k3d`/`k3s`), Helm v3, Red Hat OpenShift (S2I & Routes), Traefik Ingress
* **CI/CD & GitOps:** GitHub Actions, Jenkins (Docker-outside-of-Docker), ArgoCD, Private OCI Registry (`registry:2`)
* **Infrastructure as Code (IaC) & Config Management:** Terraform (AWS, S3 Remote State, DynamoDB Locking), Ansible (Idempotent Roles & CIS Hardening)
* **Observability & SRE:** Prometheus, Grafana, `kube-state-metrics`, Grafana Loki, Promtail (LogQL)
* **DevSecOps & Policy-as-Code:** Trivy (CVE Scanning), Gitleaks (Secret Detection), Kyverno v1.20 (CEL Admission Control)

---

## 🚀 15-Project End-to-End DevOps Portfolio

### Phase 1: CI/CD & Container Engineering

| # | Project | Architecture & Engineering Highlights | Repository |
| :--- | :--- | :--- | :--- |
| **01** | **Multi-Stage & Multi-Arch Container Pipeline** | Built a hardened multi-stage Node.js Alpine image running as an unprivileged `node` user and published unified `linux/amd64` + `linux/arm64` OCI manifests with provenance attestations via Docker Buildx & QEMU. | [devops-multi-arch-ci](https://github.com) |
| **02** | **Automated DevSecOps CI with GitHub Actions** | Automated testing, Trivy container vulnerability scanning (`CRITICAL` CVE gate), and multi-arch pushes; remediated transitive `cross-spawn` & `tar` CVEs by stripping unused package managers from runtime. | [devops-multi-arch-ci](https://github.com) |
| **03** | **Self-Hosted Jenkins CI/CD Pipeline** | Built a custom Jenkins LTS image with Docker CLI, configured least-privilege `/var/run/docker.sock` group access, and authored a 4-stage declarative `Jenkinsfile` with container-IP smoke testing. | [devops-jenkins-cicd-pipeline](https://github.com) |
| **04** | **Private Container Registry & Web UI** | Deployed an authenticated OCI Registry (`registry:2`) protected by bcrypt `htpasswd` credentials and a web dashboard (`docker-registry-ui`) using Docker Compose V2 with persistent volumes. | [devops-private-registry](https://github.com) |

---

### Phase 2: Infrastructure as Code (IaC) & Configuration Management

| # | Project | Architecture & Engineering Highlights | Repository |
| :--- | :--- | :--- | :--- |
| **05** | **Server Provisioning & CIS Hardening with Ansible** | Authored a modular, idempotent Ansible Role (`webserver_hardening`) to create a `devops` sudo user, disable root/password SSH logins, deploy Jinja2-templated Nginx configs, and verify `changed=0` idempotency. | [devops-ansible-hardening](https://github.com) |
| **06** | **Three-Tier AWS Cloud Infrastructure with Terraform** | Provisioned a modular AWS VPC (`10.0.0.0/16`), public web & private app/DB subnets across Availability Zones, Internet Gateway, Security Groups, and EC2 compute via Terraform HCL. | [devops-terraform-3tier-aws](https://github.com) |
| **07** | **Terraform Remote State & IaC CI Automation** | Migrated local state to an encrypted, versioned Amazon S3 remote backend with DynamoDB (`LockID`) concurrency locking, and automated `terraform fmt` & `validate` checks via GitHub Actions. | [devops-terraform-3tier-aws](https://github.com) |

---

### Phase 3: Kubernetes & Red Hat OpenShift Orchestration

| # | Project | Architecture & Engineering Highlights | Repository |
| :--- | :--- | :--- | :--- |
| **08** | **Production Multi-Tier Kubernetes Deployment** | Deployed a namespace-isolated multi-tier stack (`production`) featuring a stateful Redis `StatefulSet` backed by a `1Gi` `PersistentVolumeClaim`, externalized `ConfigMap`/`Secret`, and a replicated API `Deployment` with health probes. | [devops-k8s-multitier-app](https://github.com) |
| **09** | **Helm v3 Chart Packaging & Release Management** | Packaged the multi-tier workload into a DRY, Go-templated Helm Chart (`multi-tier-app`) supporting isolated `dev` and `staging`/`prod` releases via layered `values-*.yaml` overrides. | [devops-helm-multitier-chart](https://github.com) |
| **10** | **GitOps Continuous Delivery with ArgoCD** | Deployed ArgoCD via OCI Helm chart and configured a declarative `Application` CRD with `prune: true` and `selfHeal: true`, verifying automatic drift recovery when live pods are deleted. | [devops-argocd-gitops](https://github.com) |
| **11** | **Red Hat OpenShift S2I & TLS Edge Routing** | Built and deployed directly from Git on Red Hat OpenShift using Source-to-Image (`nodejs:20-ubi9`), aligned unprivileged `8080` service ports, and exposed an edge-terminated HTTPS `Route`. | [devops-openshift-s2i-cicd](https://github.com) |
| **12** | **Zero-Downtime Blue/Green & Canary Deployments** | Implemented progressive delivery on Kubernetes using Traefik `IngressRoute` weighted traffic splitting (80% Blue `v1` / 20% Green `v2` canary phase) followed by a zero-downtime 100% Green cutover. | [devops-k8s-blue-green-canary](https://github.com) |

---

### Phase 4: Observability, SRE & DevSecOps

| # | Project | Architecture & Engineering Highlights | Repository |
| :--- | :--- | :--- | :--- |
| **13** | **Full-Stack Monitoring with Prometheus & Grafana** | Deployed resource-tuned `kube-prometheus-stack` (Prometheus Operator, Prometheus TSDB, `kube-state-metrics`, and Grafana) to scrape cluster telemetry and visualize live pod CPU/memory dashboards. | [devops-k8s-prometheus-grafana](https://github.com) |
| **14** | **Centralized Kubernetes Logging with Grafana Loki** | Deployed Grafana Loki and Promtail (`DaemonSet`) to tail `/var/log/pods`, enrich streams with Kubernetes metadata labels, and query live container logs via LogQL inside Grafana Explore. | [devops-k8s-loki-logging](https://github.com) |
| **15** | **DevSecOps Secret Scanning & Kyverno CEL Policies** | Combined shift-left secret scanning (**Gitleaks**) with **Kyverno v1.20** CEL `ValidatingPolicy` admission webhooks (`policies.kyverno.io/v1`) to block root containers and pods missing CPU/memory limits at the API server. | [devops-k8s-devsecops-kyverno](https://github.com) |

---

## 🏗️ End-to-End Architecture Snapshot
```text
[Code & Secrets] ──► Gitleaks + GitHub Actions / Jenkins ──► Trivy CVE Gate
                                                                   │
                                                                   ▼
[Terraform IaC (S3 + DynamoDB)] ──► [Kubernetes / OpenShift] ◄── ArgoCD GitOps
                                        │          │
                      ┌─────────────────┘          └─────────────────┐
                      ▼                                              ▼
      [Kyverno CEL Admission Control]              [Prometheus + Grafana + Loki]
       (Enforces Non-Root & Limits)                 (Unified Metrics & LogQL)
```
