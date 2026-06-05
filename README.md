# DevSecOps Retail Store on AWS EKS

> An end-to-end DevSecOps reference implementation: 5 microservices deployed to AWS EKS via pull-based GitOps, with full-stack observability, container vulnerability scanning, and reproducible infrastructure-as-code.

**Capstone project — NT114, University of Information Technology (UIT-VNUHCM)**

---

## TL;DR

Production-style DevSecOps platform on AWS:

- **5 microservices** (Java/Spring Boot × 3, Go/Gin × 1, TypeScript/NestJS × 1) wired into a unified CI/CD pipeline.
- **Pull-based GitOps** with ArgoCD — Jenkins has **zero** Kubernetes API permissions.
- **13 ArgoCD Applications** under an App-of-Apps root, deployed in deterministic sync-wave order.
- **Full observability stack** (Prometheus + Grafana + Loki + Promtail) managed declaratively from Git.
- **Application-level RED metrics** (Rate / Errors / Duration) for all 5 services via ServiceMonitor.
- **CI security scanning** with Trivy — both filesystem and container image scans on every commit.
- **Reproducible from scratch** in ~25 minutes: `terraform apply` → `bootstrap.sh` → cluster ready.

---

## Repositories

This is the project hub. Source code, manifests, and infrastructure are split across **three repositories** for clear separation of concerns:

| Repository | Role | Tech |
|------------|------|------|
| 🏗️ **[retail-store-infrastructure](https://github.com/tranduyloc895/retail-store-infrastructure)** | AWS infrastructure as code: VPC, EKS, Jenkins, ECR, Ansible playbooks. | Terraform, Ansible, Helm |
| 🧩 **[retail-store-microservices](https://github.com/tranduyloc895/retail-store-microservices)** | Source code for the 5 microservices + per-service Jenkinsfile (build → scan → push → update GitOps). | Java 21, Go, TypeScript/NestJS |
| 🚢 **[retail-store-gitops](https://github.com/tranduyloc895/retail-store-gitops)** | Kubernetes manifests + ArgoCD Application definitions. **Source of truth** for the cluster. | YAML, Kustomize |

---

## Architecture

```
                  GitHub                                    AWS ap-southeast-1
                  ──────                                   ─────────────────────────────────────────
   ┌───────────────────────────────┐
   │ retail-store-microservices    │  ──push──►   Jenkins Master + Agent (private subnet)
   │  ├─ src/ui/      Java         │                  │
   │  ├─ src/catalog/ Go           │                  │ Pipeline (3 stages):
   │  ├─ src/cart/    Java         │                  │   1. Trivy fs scan (source + deps)
   │  ├─ src/orders/  Java         │                  │   2. Build image + Trivy image scan
   │  └─ src/checkout/ TypeScript  │                  │   3. Push ECR + commit GitOps manifest
   └───────────────────────────────┘                  │
                                                      ▼
   ┌───────────────────────────────┐                ECR (5 repos, scan-on-push, 5-image lifecycle)
   │ retail-store-gitops           │  ◄──commit────  │
   │  ├─ apps/                     │                 │
   │  │   ├─ ui/                   │                 ▼
   │  │   ├─ catalog/              │           ArgoCD (in-cluster, polls every 3 min)
   │  │   ├─ cart/                 │                 │
   │  │   ├─ orders/               │                 │ kubectl apply
   │  │   └─ checkout/             │                 ▼
   │  ├─ platform/monitoring/      │           ┌────────────────────────────────────────┐
   │  │   ├─ values-*.yaml         │           │  EKS Cluster (1.31, 2× t3.large)       │
   │  │   └─ dashboards/           │           │                                        │
   │  ├─ argocd/                   │           │  ns: retail-store    (5 microservices) │
   │  │   ├─ root-application.yml  │           │  ns: argocd          (GitOps control)  │
   │  │   ├─ retail-store-*.yml    │           │  ns: monitoring      (KPS, Loki, ...)  │
   │  │   └─ platform-*.yml        │           │  ns: kube-system     (EBS CSI, ...)    │
   │  └─ scripts/bootstrap.sh      │           └────────────────────────────────────────┘
   └───────────────────────────────┘
                                                       ▲
   ┌───────────────────────────────┐                  │ port-forward
   │ retail-store-infrastructure   │                  │
   │  ├─ 01-network/   VPC         │                  │
   │  ├─ 02-cluster-eks/  EKS+ArgoCD                  ▼
   │  ├─ 03-jenkins-server/  EC2                Developer (Grafana, ArgoCD UI, kubectl)
   │  ├─ 04-ansible-config/                     │
   │  └─ 05-ecr/  Container registry            │
   └───────────────────────────────┘
```

---

## Pipeline flow (single commit, end-to-end)

```
[1] git push   ──►  retail-store-microservices/main
                              │
                              ▼
[2] Jenkins Agent: Trivy fs scan (HIGH/CRITICAL surfaced, --exit-code 0)
                              │
                              ▼
[3] Jenkins Agent: docker build → tag = git SHA (7 chars)
                              │
                              ▼
[4] Jenkins Agent: Trivy image scan (vulnerabilities reported in console)
                              │
                              ▼
[5] Jenkins Agent: docker push → ECR (retail-store/<service>:<sha>)
                              │
                              ▼
[6] Jenkins Agent: clone retail-store-gitops, sed-update image tag in
                   apps/<service>/values.yaml, git commit + push
                              │
                              ▼
[7] ArgoCD detects new commit (polls every 3 min)
                              │
                              ▼
[8] ArgoCD applies updated manifest → rolling pod update on EKS
                              │
                              ▼
[9] Prometheus ServiceMonitor scrapes /metrics → Grafana dashboards reflect new version
```

**Total wall time per commit:** ~3–5 minutes (depending on service).

---

## What this project demonstrates

### Pull-based GitOps with strong separation of duties

Jenkins **never** runs `kubectl`. Its IAM role grants ECR push and SSM access only — explicitly **no EKS access entry**. Cluster mutations are exclusively the responsibility of ArgoCD, pulling from `retail-store-gitops`. This means:

- A leaked Jenkins credential cannot directly modify cluster state.
- Every cluster change has a Git commit (who, what, when).
- Rollback is `git revert` + ArgoCD auto-sync — no image rebuild.

### App-of-Apps with sync-wave ordering

A single root ArgoCD Application bootstraps the entire platform. Sync-wave annotations enforce dependency order:

| Wave | Application | Purpose |
|------|-------------|---------|
| -10 | `platform-namespace` | Create `monitoring` namespace |
| -5  | `platform-storageclass` | gp3 default StorageClass (CSI, encrypted) |
|  0  | `platform-kube-prometheus-stack` | Prometheus + Grafana + Alertmanager |
|  5  | `platform-loki` | Log aggregation (SingleBinary) |
| 10  | `platform-promtail` | Log shipper (DaemonSet) |
| 15  | `platform-dashboards` | 4 community + 3 custom dashboards |
| -10 | `retail-store-namespace` | Create `retail-store` namespace |
|  *  | `retail-store-*` (×5) | Microservices (Helm chart + per-service values, multi-source) |

A fresh cluster reaches a fully-running state with **one** `kubectl apply -f argocd/root-application.yml`.

### Full-stack observability under GitOps

Prometheus, Grafana, Loki, and Promtail are not installed via `helm install`. They are managed by ArgoCD using the **multi-source pattern** — the upstream Helm chart is referenced directly while `values-*.yaml` files live in the GitOps repo:

```yaml
sources:
  - repoURL: https://prometheus-community.github.io/helm-charts
    chart: kube-prometheus-stack
    targetRevision: 58.0.0
    helm:
      valueFiles:
        - $values/platform/monitoring/values-kube-prometheus-stack.yaml
  - repoURL: https://github.com/tranduyloc895/retail-store-gitops.git
    targetRevision: main
    ref: values
```

Result: chart values are version-controlled in Git without re-packaging the chart.

### RED metrics for every microservice

ServiceMonitors expose request rate, error rate (5xx %), and latency percentiles (p50/p95/p99) for all 5 services:

| Service | Stack | Endpoint | Library |
|---------|-------|----------|---------|
| ui, cart, orders | Spring Boot | `/actuator/prometheus` | `micrometer-registry-prometheus` |
| catalog | Go/Gin | `/metrics` | `go-gin-prometheus` |
| checkout | NestJS | `/metrics` | `@willsoto/nestjs-prometheus` |

Three Grafana dashboards (one per stack family) visualize RED metrics, with `$service` template variables for instance switching.

### Container security in CI

Every Jenkins pipeline runs Trivy twice:

1. **Filesystem scan** before build — catches accidentally committed secrets (`.env`, AWS keys), vulnerable dependencies in `pom.xml` / `package.json` / `go.sum`.
2. **Image scan** after build — catches CVEs in the base image and OS packages.

Reports are written to the Jenkins console for every build. Configured as `--exit-code 0` (report-only — does not block deploy) to match the project's intern-scope acceptance criteria. Promoting to a hard gate is a documented next step.

### Kubernetes Secret encryption at rest

The EKS control plane is configured with **KMS envelope encryption** for Kubernetes Secrets — Terraform creates a dedicated KMS key, EKS encrypts every Secret in etcd. Verified with the `cluster_encryption_config` module input.

---

## Tech stack

**Languages & frameworks**
- Java 21 + Spring Boot 3 (UI, Cart, Orders)
- Go 1.22 + Gin (Catalog)
- TypeScript + NestJS (Checkout)

**Infrastructure**
- Terraform 1.5+ (5 modules with isolated state)
- Ansible 2.14 (Jenkins provisioning, SSM-based SSH)
- Helm 3 (managed by ArgoCD, not run directly)

**AWS Services**
- EKS 1.31, EC2 (t3.large nodes, t3.medium Jenkins), ECR, VPC, NAT Gateway, IAM (IRSA for EBS CSI), KMS, S3 (Terraform remote state), SSM Session Manager

**CI/CD**
- Jenkins (Master + Agent on EC2 in private subnets)
- ArgoCD 5.51 (Helm release in `argocd` namespace)
- Trivy (filesystem + image scanning)

**Observability**
- kube-prometheus-stack 58.0.0 (Prometheus 2.51 + Grafana 10.4 + Alertmanager 0.27)
- Loki 6.6 (SingleBinary, filesystem storage, 7-day retention)
- Promtail 6.16 (DaemonSet log shipper)

---

## Repository structure summary

### `retail-store-infrastructure`

```
infrastructure/
├── 01-network/          VPC, subnets (2 AZs), NAT GW
├── 02-cluster-eks/      EKS, ArgoCD, EBS CSI driver (IRSA), KMS encryption
├── 03-jenkins-server/   Jenkins Master + Agent (private subnets, SSM-only access)
├── 04-ansible-config/   Playbooks: Java, Docker, Jenkins, AWS CLI, Trivy
├── 05-ecr/              5 ECR repositories with lifecycle policies
└── 06-monitoring/       (archived — migrated to GitOps)
```

### `retail-store-microservices`

```
src/
├── ui/         Java/Spring Boot — storefront + API gateway pattern
├── catalog/    Go/Gin — product catalog
├── cart/       Java/Spring Boot — shopping cart
├── orders/     Java/Spring Boot — order processing
└── checkout/   TypeScript/NestJS — checkout flow

Each service has:
  - Dockerfile (multi-stage, non-root user, distroless or slim base)
  - Jenkinsfile (Trivy fs → build → Trivy image → ECR push → GitOps update)
  - Application metrics already instrumented at the source level
```

### `retail-store-gitops`

```
├── charts/microservice/           Shared Helm chart for all 5 services
│   ├── Chart.yaml
│   ├── values.yaml                (chart defaults)
│   └── templates/                 (deployment, service, servicemonitor)
├── apps/                          Per-service config (diff vs chart defaults)
│   ├── namespace/namespace.yml    (retail-store ns — own Application, wave -10)
│   └── <service>/values.yaml      (image tag updated by Jenkins)
├── platform/monitoring/           Observability stack
│   ├── namespace.yml
│   ├── storageclass-gp3.yaml
│   ├── values-*.yaml              (kps, loki, promtail)
│   └── dashboards/                (Kustomize configMapGenerator)
├── argocd/
│   ├── root-application.yml       (App-of-Apps root)
│   ├── retail-store-*.yml         (×5 services, multi-source + namespace App)
│   └── platform-*.yml             (×6 platform components)
└── scripts/bootstrap.sh           (one-shot fresh-cluster setup)
```

---

## Reproducing the project

Prerequisites: AWS account, Terraform 1.5+, AWS CLI v2, kubectl 1.31, Ansible 2.14.

```bash
# 1. Clone all three repositories side by side
git clone https://github.com/tranduyloc895/retail-store-infrastructure.git
git clone https://github.com/tranduyloc895/retail-store-microservices.git
git clone https://github.com/tranduyloc895/retail-store-gitops.git

# 2. Provision infrastructure (~25 minutes)
cd retail-store-infrastructure
cd 01-network         && terraform init && terraform apply
cd ../05-ecr          && terraform init && terraform apply
cd ../03-jenkins-server && terraform init && terraform apply
cd ../04-ansible-config && ansible-playbook site.yaml
cd ../02-cluster-eks  && terraform init && terraform apply

# 3. Bootstrap GitOps + monitoring (~5 minutes)
aws eks update-kubeconfig --name ecommerce-cluster --region ap-southeast-1
cd ../../retail-store-gitops
bash scripts/bootstrap.sh

# 4. Verify (all 13 Applications Synced/Healthy)
kubectl get applications -n argocd

# 5. Configure Jenkins UI (one-time):
#    - Add credentials (SSH key, AWS Account ID, GitHub PAT)
#    - Register Agent node
#    - Create 5 Pipeline jobs (one per service)

# 6. Trigger a build → watch the full GitOps loop in ArgoCD UI
```

Detailed instructions are in each repository's README.

---

## Key design decisions

| Decision | Trade-off | Why |
|----------|-----------|-----|
| Pull-based GitOps (ArgoCD) over push-based CI | Adds an extra component vs. simple `kubectl apply` | Smaller blast radius; cluster credentials never leave the cluster |
| 5 separate Jenkinsfiles (one per service) | Some duplication | Per-service ownership, parallel pipeline runs, isolated failure domains |
| App-of-Apps + sync-wave | More files than a single mega-app | Visible dependency graph, deterministic bootstrap order |
| Loki SingleBinary mode | Doesn't scale beyond ~100 GB/day | Project log volume is far below that; SimpleScalable adds 4 components |
| Trivy in report-only mode | Doesn't block CVE-laden builds | Project scope is intern-level; promoting to a hard gate is documented Phase 6 |
| Single NAT Gateway | Single AZ failure point | Cost optimization; production would use one NAT per AZ |

---

## Out of scope (acknowledged)

These are real gaps against a production-ready DevSecOps stack. They are **deliberately deferred** to keep scope manageable at intern/fresher level:

- **Hard CI security gate:** Trivy runs but does not fail builds on HIGH/CRITICAL CVEs.
- **NetworkPolicy:** all pods in `retail-store` namespace can reach each other.
- **Pod Security Standards:** not enforced at namespace level (relies on Dockerfile `USER` directives).
- **External Secrets Operator:** Kubernetes Secrets only (protected at rest by KMS envelope encryption).
- **ArgoCD webhook:** sync uses 3-minute polling.
- **Distributed tracing:** logs and metrics only (no Tempo/Jaeger).
- **Multi-environment:** single `dev` environment via the `retail-store` namespace.
- **Image signing:** no Cosign/Sigstore.

Each is a concrete next-step talking point.

---

## Cost (AWS, ap-southeast-1)

| Component | Estimated cost (running) |
|-----------|--------------------------|
| EKS control plane | $0.10/hr ≈ $73/month |
| 2× t3.large worker nodes | ~$120/month |
| 2× t3.medium Jenkins (Master + Agent) | ~$60/month |
| NAT Gateway | $32/month + data transfer |
| EBS gp3 (~40 GB) | ~$3/month |
| LoadBalancer (UI) | $18/month |
| ECR storage | <$1/month (lifecycle policy) |
| **Idle baseline** | **~$300/month if left running 24/7** |

Operating model: provisioned for lab sessions only and torn down between sessions. A typical lab run (~3 hours) costs **~$1.50**.

---

## Acknowledgments

Built on the [AWS Retail Store Sample](https://github.com/aws-containers/retail-store-sample-app) microservices architecture, which provided the 5 reference services. All infrastructure, CI/CD pipelines, GitOps manifests, observability stack, and security tooling are project work.

> *Course project — not affiliated with AWS. Use at your own risk.*
