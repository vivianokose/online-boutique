# Online Boutique: Full GitOps & DevOps Deployment on AWS EKS

A production-grade DevOps and GitOps deployment of Google's [microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo), an 11-service polyglot e-commerce platform deployed onto Amazon EKS with Terraform, GitHub Actions, ArgoCD, Helm, Prometheus, and Grafana.

Built by [Vivian Chiamaka Okose](https://github.com/vivianokose) as part of an end-to-end cloud engineering simulation at [Pawsible Cloud](https://github.com/pawsible-cloud).

![Online Boutique live on AWS](assets/screenshots/site%20deployed%20online%20via%20alb.png)

---

## Problem Statement

Operating an 11-service microservices application (Go, Python, Java, C#, Node.js) on Kubernetes requires coordinated cloud provisioning, parallel image builds, drift-free deployment reconciliation, and full-stack observability. Manual `kubectl apply` workflows create configuration drift, slow releases, and inconsistent security boundaries.

**Goal:** Provision a multi-AZ AWS EKS environment with Terraform and automate image builds, GitOps reconciliation, and live cluster monitoring from commit to production.

---

## What This Project Does

* **Infrastructure as Code (`Terraform`):** Provisions a custom multi-AZ VPC, public and private subnets, NAT Gateway, Amazon EKS cluster (`Kubernetes 1.30`), managed worker node groups, and IAM security boundaries.
* **Continuous Integration (`GitHub Actions` + `Amazon ECR`):** Builds all 11 microservice Docker images in parallel on every push to `main` and updates `helm-chart/values.yaml` in a single atomic downstream job to prevent Git race conditions.
* **Continuous Delivery (`ArgoCD` + `Helm`):** Continuously monitors the repository and reconciles Helm chart updates onto Amazon EKS with automated sync, self-healing, and pruning.
* **Observability (`Prometheus` + `Grafana`):** Scrapes cluster, node, and pod metrics across namespaces to surface resource limits, pod health, and traffic behavior.

---

## Architecture

### Application Microservices Topology

    Browser
      │
      ▼
    frontend (Go, HTTP :80)
      ├── productcatalogservice  (Go, gRPC :3550)
      ├── currencyservice        (Node.js, gRPC :7000)
      ├── cartservice            (C#, gRPC :7070)  ──► Redis
      ├── recommendationservice  (Python, gRPC :8080)
      ├── adservice              (Java, gRPC :9555)
      └── checkoutservice        (Go, gRPC :5050)
             ├── cartservice
             ├── productcatalogservice
             ├── currencyservice
             ├── shippingservice   (Go, gRPC :50051)
             ├── emailservice      (Python, gRPC :8080)
             └── paymentservice    (Node.js, gRPC :50051)

    loadgenerator (Python/Locust) -> simulates real user traffic

### GitOps CI/CD & Observability Flow

    Developer pushes code
           │
           ▼
    GitHub Actions (CI)
      - docker build per service (11 parallel jobs)
      - docker push to Amazon ECR
      - Single downstream job updates Helm values with new image tags
           │
           ▼
    ArgoCD detects Git change (CD)
      - Syncs Helm chart to EKS cluster automatically
           │
           ▼
    EKS Cluster (Kubernetes)
      - 11 services running as pods
      - Prometheus scrapes cluster metrics
      - Grafana displays dashboards

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Docker | Build and containerise each microservice |
| Kubernetes (EKS) | Managed container orchestration on AWS |
| Helm | Package and version Kubernetes manifests |
| Terraform | Provision VPC, EKS cluster, node groups, and IAM |
| GitHub Actions | CI pipeline: parallel builds, ECR push, atomic tag updates |
| ArgoCD | GitOps CD: reconciles Git state to the EKS cluster |
| Amazon ECR | Private container image registry |
| Prometheus | Metrics collection and alerting rules |
| Grafana | Metrics visualisation and cluster dashboards |

---

## Repository Structure

    online-boutique-platform/
    ├── src/                        # Source code for all 11 microservices
    ├── helm-chart/                 # Helm chart for Kubernetes deployment
    │   ├── Chart.yaml
    │   ├── values.yaml             # Image tags updated automatically by CI
    │   └── templates/              # Kubernetes resource templates
    ├── terraform/                  # AWS infrastructure as code
    │   ├── main.tf                 # Provider config and S3 backend
    │   ├── vpc.tf                  # VPC, subnets, NAT gateway
    │   ├── eks.tf                  # EKS cluster and managed node groups
    │   ├── variables.tf
    │   └── outputs.tf
    ├── .github/
    │   └── workflows/
    │       └── ci.yaml             # GitHub Actions CI pipeline
    ├── argocd/
    │   └── application.yaml        # ArgoCD Application definition
    └── monitoring/
        ├── servicemonitor.yaml     # Prometheus ServiceMonitor
        └── alertrules.yaml         # PrometheusRule alert definitions

---

## Security & Reliability Decisions

* **Private Worker Nodes:** All EKS worker nodes run inside private subnets across two Availability Zones with outbound internet traffic routed through a NAT Gateway.
* **Atomic Manifest Updates:** Separating parallel image builds from a single downstream Helm tag update eliminates concurrent Git push conflicts and ensures every ArgoCD sync represents a complete, verified release.
* **Declarative Drift Prevention:** Enabling ArgoCD `selfHeal` and `prune` ensures manual cluster changes cannot drift from version-controlled manifests.
* **Least-Privilege IAM & Security Groups:** Scoped IAM roles and node security groups isolate node-to-node communication and ECR image pulls.

---

## Infrastructure Provisioning

Provisioned with Terraform using the official AWS EKS and VPC modules:

* VPC with public and private subnets across 2 Availability Zones
* EKS cluster (`Kubernetes 1.30`) with managed node groups
* EC2 worker nodes (`t3.medium`) with auto-scaling configured
* NAT Gateway for private subnet egress
* IAM roles and security groups for node-to-node and node-to-ECR access

    cd terraform
    terraform init
    terraform plan
    terraform apply

![Terraform init](assets/screenshots/terraform%20init%20II.png)

![Terraform apply complete](assets/screenshots/terraform%20apply.png)

After `terraform apply`, connect `kubectl`:

    aws eks update-kubeconfig \
      --name online-boutique-cluster \
      --region us-east-1

---

## CI Pipeline

GitHub Actions runs on every push to `main` or `vivian` branches. Eleven build jobs run in parallel (one per microservice), building each Docker image and pushing it to Amazon ECR. A single downstream job runs after all builds succeed and updates `helm-chart/values.yaml` with all new image tags in one commit, preventing race conditions.

![CI pipeline with all 11 jobs green](assets/screenshots/CI%20ran%20successfully.png)

![Full workflow history showing debugging journey](assets/screenshots/succcessful%20workflows%20and%20failed%20workflows.png)

![ECR repositories for all 11 services](assets/screenshots/ecr%20repositories.png)

### Required GitHub Secrets

| Secret | Value |
|---|---|
| `AWS_ACCESS_KEY_ID` | IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | IAM user secret key |
| `AWS_REGION` | AWS deployment region (e.g. `us-east-1`) |
| `AWS_ACCOUNT_ID` | 12-digit AWS account number |

---

## GitOps with ArgoCD

ArgoCD is installed on the cluster and watches the `main` branch. Any change merged to `main`, including automated image tag commits from CI, triggers a declarative sync to the cluster.

![ArgoCD with all services synced and healthy](assets/screenshots/argocd%20up%20and%20active.png)

![ArgoCD network view showing load balancer to pods](assets/screenshots/argocd%20application%20details.png)

Install ArgoCD and apply the Application manifest:

    kubectl create namespace argocd
    kubectl apply -n argocd -f \
      https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

    kubectl apply -f argocd/application.yaml

The application deploys to the `online-boutique` namespace with automated sync, self-healing, and pruning enabled.

---

## Monitoring

Prometheus and Grafana are installed via the `kube-prometheus-stack` Helm chart:

    helm repo add prometheus-community \
      https://prometheus-community.github.io/helm-charts
    helm repo update

    helm install prometheus prometheus-community/kube-prometheus-stack \
      --namespace monitoring \
      --create-namespace \
      --set grafana.adminPassword=admin123 \
      --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false

![Grafana dashboard showing node metrics](assets/screenshots/grafana%201.png)

![Prometheus targets scraping](assets/screenshots/prometheus%20data%20scrapping.png)

Access Grafana locally:

    kubectl port-forward svc/prometheus-grafana -n monitoring 3000:80

Open `http://localhost:3000` (username `admin`, password `admin123`). Recommended dashboard imports: `315` (cluster), `6417` (pods), `1860` (nodes).

---

## Real Production Problems Solved

This deployment surfaced real operational failure modes. Here is what broke, why it happened, and how it was resolved:

1. **`ImagePullBackOff` on two services:** Image references lacked a full registry path and tag, leaving Kubernetes unable to resolve the container registry. Fixed by updating the Helm values to use full Amazon ECR URIs.
2. **CI push rejections from parallel jobs:** Eleven parallel jobs writing to `values.yaml` simultaneously caused Git merge conflicts and rejected pushes. Fixed by separating the Helm update into a single downstream job that commits all 11 image tags atomically after all builds pass.
3. **Pod scheduling bottlenecks (`ENI` IP capacity limits):** AWS `t3.medium` nodes enforce an 11-pod limit based on network interface IP capacity rather than CPU or memory alone. With ArgoCD and Prometheus controllers running alongside the application, several pods remained unscheduled.

Before fix (cart service unreachable due to unscheduled pods):

![500 error before pod scheduling fix](assets/screenshots/alb%20not%20working.png)

After fix (all 11 services healthy and reachable via ALB):

![Live site working on AWS ELB](assets/screenshots/site%20deployed%20online%20via%20alb.png)

4. **EKS authentication failure:** `kubectl` returned credential errors after cluster recreation. Fixed by refreshing the local context via `aws eks update-kubeconfig`.
5. **Kubernetes version mismatch in Terraform:** Terraform attempted to downgrade the cluster from `1.30` to `1.29` due to a stale variable default. Fixed by aligning the Terraform cluster version variable with the live control plane version.
6. **ArgoCD CLI binary corruption:** Download interruption produced a segfaulting binary. Reinstalled using the `--http1.1` flag to bypass an HTTP/2 transfer error.

---

## Local Development

Run the full application locally with Docker Compose before deploying to EKS:

    docker compose up

Open `http://localhost:8080`.

Run on local Kubernetes with Minikube:

    minikube start --cpus=4 --memory=8192 --driver=docker
    kubectl apply -f ./release/kubernetes-manifests.yaml
    minikube service frontend-external

---

## Cost Notes & Cleanup

Amazon EKS incurs hourly control plane and EC2 worker node charges (roughly $140/month if left running 24/7 with `t3.medium` nodes). Tear down the environment when not actively testing:

    kubectl delete -f argocd/application.yaml
    helm uninstall prometheus -n monitoring
    cd terraform && terraform destroy

![Terraform destroy complete with 54 resources deleted](assets/screenshots/terraform%20destroy%20completed.png)

Delete Amazon ECR repositories manually if no longer needed.

---

## About

Built by **Vivian Chiamaka Okose**, DevOps & Cloud Infrastructure Engineer.

Background in Biochemistry and Biotechnology before transitioning into cloud-native infrastructure, container orchestration, and GitOps automation.

* **GitHub:** [github.com/vivianokose](https://github.com/vivianokose)
* **LinkedIn:** [linkedin.com/in/okosechiamaka](https://www.linkedin.com/in/okosechiamaka/)
* **Dev.to:** [dev.to/vivian_okose](https://dev.to/vivian_okose)
* **Hashnode:** [hashnode.com/@vivianokose](https://hashnode.com/@vivianokose)
* **Medium:** [medium.com/@vivianokose](https://medium.com/@vivianokose)
