# GCP GKE End-to-End DevOps Project 🚀

### Google Cloud | Google Kubernetes Engine (GKE) | Terraform | Docker | Artifact Registry | Helm | Argo CD | GitOps

> Building secure, scalable, and repeatable cloud-native deployments on Google Cloud.

This repository demonstrates an end-to-end DevOps implementation on Google Cloud Platform (GCP). It covers infrastructure provisioning with Terraform, container image build and publishing, Kubernetes application deployment on Google Kubernetes Engine (GKE), GitOps-based continuous delivery, security, and monitoring.

The implementation is intended to be adapted to the application stored in this repository. Update the application build and test commands to match its actual source code; do not replace the application with a different framework or sample unless that is explicitly intended.

---

## 🏗️ Project Overview

The project follows an Infrastructure as Code (IaC), CI/CD, and GitOps approach.

- Provision GCP infrastructure using Terraform.
- Create and manage a Google Kubernetes Engine (GKE) cluster.
- Build and containerize the application using Docker.
- Store container images in Artifact Registry.
- Deploy workloads to GKE using Kubernetes and Helm.
- Automate application delivery through a CI pipeline.
- Use Argo CD to continuously reconcile the cluster with the GitOps repository.
- Manage workload permissions using Workload Identity Federation for GKE.
- Store application secrets in Secret Manager.
- Monitor cluster and application health using Cloud Monitoring and Cloud Logging.

## ☁️ GCP Architecture

### Core GCP infrastructure

| Component | Purpose |
|---|---|
| Google Cloud Project | Administrative and billing boundary for project resources |
| VPC Network | Isolated network for the GKE environment |
| Subnets | Regional subnetworks for cluster and workload networking |
| Secondary IP ranges | Pod and Service IP ranges for VPC-native clusters |
| Cloud Router | Dynamic route exchange and NAT integration where required |
| Cloud NAT | Outbound internet access for private nodes, where required |
| Google Kubernetes Engine | Managed Kubernetes control plane and cluster services |
| GKE Node Pools | Compute capacity for Kubernetes workloads |
| Artifact Registry | Private container image repository |
| Cloud Load Balancing | Routes external or internal traffic to application workloads |
| IAM | Identity and access management |
| Secret Manager | Centralized secret storage |
| Cloud Monitoring | Metrics, dashboards, and alerting |
| Cloud Logging | Centralized logs for GCP resources and workloads |

> The exact network layout, region, zones, cluster mode, node capacity, and load-balancer exposure should be selected for the target environment and budget. Avoid exposing internal nodes and services directly to the public internet.

### Architecture flow

1. A developer pushes application code to the source repository.
2. The CI pipeline checks out the code and runs the application's build and tests.
3. Code-quality and security checks run when configured.
4. Docker builds a versioned application image.
5. The pipeline authenticates to Google Cloud using Workload Identity Federation or another approved short-lived identity mechanism.
6. The image is pushed to Artifact Registry.
7. The pipeline updates the image tag or release metadata in the GitOps repository.
8. Argo CD detects the Git change.
9. Argo CD synchronizes the desired configuration to GKE.
10. Helm manages the Kubernetes application resources.
11. Google Cloud Load Balancing routes external or internal traffic to the application.
12. Cloud Monitoring and Cloud Logging collect workload and cluster telemetry.

### High-level architecture

```text
Developer
   |
   v
Source Repository
   |
   v
CI Pipeline
   |-- Build and test application
   |-- Code/security checks
   |-- Docker build
   |-- Authenticate to Google Cloud
   |-- Push image
   v
Artifact Registry
   |
   v
Update GitOps Repository (image tag / release)
   |
   v
Argo CD
   |
   v
Google Kubernetes Engine (GKE)
   |-- Kubernetes Deployments / Services
   |-- Helm-managed application
   |-- Ingress / Gateway configuration
   v
Google Cloud Load Balancing
   |
   v
End Users

Terraform --------------------> GCP project resources, VPC, GKE, IAM and Artifact Registry
Cloud Monitoring / Logging <--- GKE cluster and application telemetry
Secret Manager ---------------> Application configuration and secrets
```

## 🛠️ Technology Stack

### Cloud platform

- Google Cloud Platform (GCP)
- Google Kubernetes Engine (GKE)
- VPC Network
- Cloud Subnets and secondary IP ranges
- Cloud Router and Cloud NAT
- Artifact Registry
- Cloud Load Balancing
- Cloud IAM
- Secret Manager
- Cloud Monitoring
- Cloud Logging

### Infrastructure as Code

- Terraform
- Terraform modules
- Google Cloud Storage (GCS) remote state
- Google Cloud provider
- Infrastructure automation

### CI/CD

- GitHub Actions or the CI platform selected for this repository
- YAML pipeline definitions
- Git
- Docker
- Application build and unit tests
- Optional code-quality and container-image scanning

### Containers and Kubernetes

- Docker
- Kubernetes
- Google Kubernetes Engine
- GKE Standard or Autopilot, depending on the chosen cluster design
- Kubernetes Deployments
- Kubernetes Services
- ConfigMaps and Secrets integration
- Ingress / Gateway
- Helm

### GitOps

- Argo CD
- GitOps repository
- Declarative application configuration
- Automated or manually approved synchronization

### Security

- Google Cloud IAM least-privilege roles
- Workload Identity Federation for GKE
- Workload Identity Federation for CI/CD
- Secret Manager
- Kubernetes RBAC
- Private GKE nodes and control-plane access restrictions
- Artifact Registry vulnerability scanning, where enabled and supported
- Network policies, where supported and configured
- Encryption in transit and at rest

### Monitoring and observability

- Cloud Monitoring
- Cloud Logging
- GKE system and workload metrics
- Control-plane logging
- Application and container logs
- Metrics, dashboards, and alerting
- Optional Prometheus and Grafana integration

---

## 📂 Suggested Repository Structure

Adapt this structure to the actual application and implementation. Keep application source code separate from infrastructure and deployment configuration.

```text
gcp-gke-end-to-end/
├── application/
│   └──                         # Existing application source code
├── terraform/
│   ├── bootstrap/              # GCS backend and state prerequisites
│   ├── environments/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── prod/
│   └── modules/
│       ├── network/
│       ├── gke/
│       ├── artifact-registry/
│       ├── iam/
│       └── security/
├── .github/
│   └── workflows/
│       ├── infrastructure.yml
│       └── application-ci.yml
├── helm/
│   └── application/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
├── gitops/
│   ├── applications/
│   └── environments/
│       ├── dev/
│       ├── staging/
│       └── prod/
├── kubernetes/
│   ├── namespaces/
│   └── platform/
├── scripts/
├── docs/
│   ├── architecture/
│   └── troubleshooting/
├── .gitignore
└── README.md
```

## ✅ Prerequisites

Install the tools required for the tasks you plan to run:

| Tool | Purpose |
|---|---|
| Google Cloud CLI (`gcloud`) | Authenticate and interact with GCP |
| Terraform | Provision infrastructure |
| kubectl | Manage Kubernetes resources |
| Helm | Package and manage Kubernetes applications |
| Docker | Build and test container images |
| Git | Source control |
| GKE auth plugin | Authenticate kubectl to GKE |
| Argo CD CLI (optional) | Argo CD administration from the terminal |

Verify installations:

```bash
gcloud version
terraform version
kubectl version --client
helm version
docker --version
git --version
```

Authenticate interactively for local development:

```bash
gcloud auth login
gcloud auth application-default login
```

Select the project and region used by the environment:

```bash
gcloud config set project <gcp-project-id>
gcloud config set compute/region <gcp-region>
gcloud config list
```

Check the active account and project:

```bash
gcloud auth list
gcloud projects describe <gcp-project-id>
```

Enable the APIs required by the implementation. Common examples include:

```bash
gcloud services enable \
  container.googleapis.com \
  compute.googleapis.com \
  artifactregistry.googleapis.com \
  iam.googleapis.com \
  cloudresourcemanager.googleapis.com \
  logging.googleapis.com \
  monitoring.googleapis.com \
  secretmanager.googleapis.com
```

Enable only the APIs needed by the selected architecture and verify project permissions before proceeding.

Do not commit service-account keys, access tokens, kubeconfig files, Terraform state, secret values, or local environment files. Prefer short-lived credentials and Workload Identity Federation.

---

## 🚀 Implementation Roadmap

The following sequence provides an end-to-end implementation path. Mark an item complete only after implementing and verifying it in the target GCP project.

### Phase 1 — Repository and application

- [ ] Review the existing application source and identify its actual language, framework, build, and test commands.
- [ ] Create or organize the repository structure.
- [ ] Add or validate the application's Dockerfile.
- [ ] Build and run the application locally.
- [ ] Add a `.dockerignore` file.
- [ ] Document application configuration and required environment variables.

### Phase 2 — GCP project and Terraform state

- [ ] Select or create the GCP project.
- [ ] Configure billing and required IAM permissions.
- [ ] Enable the required Google Cloud APIs.
- [ ] Create a Cloud Storage bucket for Terraform remote state.
- [ ] Enable object versioning and appropriate access controls on the state bucket.
- [ ] Configure the Terraform GCS backend.
- [ ] Restrict access to the state bucket.
- [ ] Create Terraform environment and module structure.
- [ ] Define naming, labeling, and environment conventions.

### Phase 3 — Networking

- [ ] Provision a VPC network.
- [ ] Create regional subnets across the selected region design.
- [ ] Define secondary IP ranges for Pods and Services for a VPC-native GKE cluster.
- [ ] Configure firewall rules with least-privilege access.
- [ ] Configure Cloud Router and Cloud NAT if private nodes need outbound internet access.
- [ ] Plan private cluster and control-plane access.
- [ ] Verify network ranges and routing before provisioning GKE.

### Phase 4 — Artifact Registry and GKE

- [ ] Create an Artifact Registry Docker repository.
- [ ] Configure repository IAM permissions.
- [ ] Configure image scanning and cleanup policies as appropriate.
- [ ] Provision the GKE cluster using Terraform.
- [ ] Select GKE Standard or Autopilot based on workload and operational requirements.
- [ ] Configure private nodes and control-plane access as required.
- [ ] Configure node pools for a Standard cluster, if applicable.
- [ ] Configure cluster release channel and maintenance settings.
- [ ] Configure required GKE add-ons and features.
- [ ] Configure IAM access and Kubernetes RBAC.
- [ ] Verify cluster and node readiness.

### Phase 5 — Cluster access and platform components

- [ ] Install the GKE authentication plugin if it is not already installed.
- [ ] Fetch cluster credentials.
- [ ] Verify access using `kubectl`.
- [ ] Configure Workload Identity for workloads that need Google Cloud API access.
- [ ] Configure the selected Ingress or Gateway implementation.
- [ ] Configure persistent storage classes and CSI integrations if required.
- [ ] Create application namespaces and baseline policies.
- [ ] Install Argo CD.

### Phase 6 — Application CI pipeline

- [ ] Configure secure pipeline-to-GCP authentication, preferably Workload Identity Federation when using GitHub Actions.
- [ ] Check out the application source.
- [ ] Run application build and unit tests.
- [ ] Run configured code-quality and security checks.
- [ ] Build the Docker image with a unique tag.
- [ ] Authenticate to Artifact Registry using the approved CI identity.
- [ ] Push the image to Artifact Registry.
- [ ] Publish build metadata and update the GitOps repository.

### Phase 7 — Helm and GitOps continuous delivery

- [ ] Create a Helm chart for the actual application.
- [ ] Configure resource requests and limits.
- [ ] Configure readiness, liveness, and startup probes as appropriate.
- [ ] Configure environment-specific values.
- [ ] Configure Service and Ingress or Gateway resources.
- [ ] Add the Argo CD Application definition.
- [ ] Connect Argo CD to the GitOps repository.
- [ ] Verify synchronization and application health.
- [ ] Test a version update through the complete CI-to-GitOps flow.

### Phase 8 — Secrets and security

- [ ] Store sensitive values in Secret Manager.
- [ ] Grant workloads only the Google Cloud permissions they require.
- [ ] Configure Workload Identity for workloads accessing Google Cloud APIs.
- [ ] Avoid embedding secret values in Git, container images, Helm values, or plain Kubernetes manifests.
- [ ] Configure encryption and TLS for external traffic.
- [ ] Scan container images and address relevant findings.
- [ ] Review IAM policies, firewall rules, and Kubernetes RBAC.
- [ ] Configure audit and control-plane logging as required.

### Phase 9 — Monitoring and operations

- [ ] Enable required GKE control-plane and workload logging.
- [ ] Configure Cloud Monitoring dashboards and alerting.
- [ ] Review application logs and Kubernetes events in Cloud Logging.
- [ ] Monitor node, pod, workload, and cluster health.
- [ ] Test pod restart, node replacement, and deployment rollback procedures.
- [ ] Document backup, recovery, and operational procedures.

### Phase 10 — Validation and cleanup

- [ ] Verify application access through the configured load balancer.
- [ ] Verify CI pipeline and GitOps deployment end to end.
- [ ] Test scaling and resource limits.
- [ ] Verify that secrets are not exposed in logs or manifests.
- [ ] Run Terraform plan and review the resulting infrastructure changes.
- [ ] Destroy non-production resources when they are no longer required.
- [ ] Confirm that persistent data and shared resources are handled safely before cleanup.

---

## 🔄 CI/CD and GitOps Workflow

### Infrastructure pipeline

Terraform provisions and manages GCP infrastructure.

Typical workflow:

```bash
terraform fmt -check -recursive
terraform init
terraform validate
terraform plan
```

Apply only after reviewing and approving the plan:

```bash
terraform apply
```

For production, use a protected approval process and separate environment configuration. Do not run destructive Terraform operations automatically without review.

### Application CI pipeline

The application pipeline typically performs:

1. Source checkout.
2. Dependency installation.
3. Application build.
4. Unit and integration tests, where available.
5. Code-quality and security analysis, where configured.
6. Docker image build.
7. Container image scan.
8. Artifact Registry authentication and image push.
9. GitOps repository update with the immutable image tag.

Use unique image tags such as a commit SHA or release version. Avoid relying only on the mutable `latest` tag for deployments.

### GitOps continuous delivery

Argo CD monitors the GitOps repository and compares the declared desired state with the live GKE cluster.

When an approved configuration change is committed:

- Argo CD detects the repository change.
- Argo CD synchronizes the configured Kubernetes resources.
- Helm renders and manages the application chart.
- Kubernetes performs the rollout.
- Application health is checked through deployment status and configured probes.

Keep application CI responsibilities separate from deployment reconciliation: CI builds and publishes artifacts; Argo CD deploys the declared state.

---

## 🧪 Useful GKE Commands

Set the project and region for your environment:

```bash
gcloud config set project <gcp-project-id>
gcloud config set compute/region <gcp-region>
```

Fetch credentials for a regional GKE cluster:

```bash
gcloud container clusters get-credentials <cluster-name> \
  --region <gcp-region> \
  --project <gcp-project-id>
```

For a zonal cluster, use `--zone` instead of `--region`.

Check the active Kubernetes context:

```bash
kubectl config current-context
```

View cluster nodes:

```bash
kubectl get nodes -o wide
```

View namespaces and workloads:

```bash
kubectl get namespaces
kubectl get pods -A
kubectl get deployments -A
kubectl get services -A
```

Inspect a pod:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
```

Inspect recent events:

```bash
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

Check Helm releases:

```bash
helm list -A
```

Check GKE cluster details:

```bash
gcloud container clusters describe <cluster-name> \
  --region <gcp-region> \
  --project <gcp-project-id>
```

List Artifact Registry repositories:

```bash
gcloud artifacts repositories list \
  --location=<gcp-region> \
  --project=<gcp-project-id>
```

Replace placeholders with the names used in your environment.

---

## 🔐 Security and Best Practices

- Use short-lived credentials and Workload Identity Federation instead of long-lived service-account keys.
- Apply least-privilege Google Cloud IAM roles and Kubernetes RBAC.
- Prefer private GKE nodes for workloads that do not require public node addresses.
- Restrict control-plane access to approved networks where practical.
- Use Workload Identity for GKE workloads accessing Google Cloud APIs.
- Store secrets in Secret Manager and grant access only to required identities.
- Do not commit secrets, credentials, Terraform state, or kubeconfig files.
- Enable encryption for supported data stores and network traffic.
- Scan container images and keep base images and dependencies updated.
- Set Kubernetes resource requests, limits, and health probes.
- Use immutable image tags and controlled deployment approvals.
- Separate development, staging, and production environments.
- Enable appropriate audit, control-plane, and workload logging.
- Review GCP costs, especially GKE compute, Cloud NAT, load balancers, Artifact Registry storage, and log ingestion.

## 💰 Cost Awareness

GKE and its supporting GCP resources can incur ongoing charges. Review current Google Cloud pricing for the selected region and cluster mode before deployment.

Pay particular attention to:

- GKE cluster management charges, where applicable to the selected mode and tier.
- Compute Engine node instances for GKE Standard.
- Persistent disks and snapshots.
- Cloud NAT and network data transfer.
- Cloud Load Balancing.
- Artifact Registry image storage and data transfer.
- Cloud Logging ingestion and retention.
- Cloud Monitoring metrics and related services.
- External IP addresses and other billable resources.

GKE Autopilot and Standard have different operational and pricing models. Check current pricing and resource billing rules before choosing. Use appropriately sized non-production infrastructure and remove resources when finished. Verify Terraform destroy plans carefully; do not delete shared state buckets or persistent data unintentionally.

## 📈 Project Objectives

This project is intended to demonstrate practical knowledge of:

- GCP cloud networking and infrastructure architecture.
- Terraform modules and GCS remote state.
- GKE cluster provisioning and administration.
- Docker image creation and Artifact Registry.
- Kubernetes workload deployment and troubleshooting.
- Helm-based application packaging.
- CI pipeline implementation and secure GCP authentication.
- Argo CD and GitOps-based continuous delivery.
- IAM, Workload Identity, secrets management, and Kubernetes RBAC.
- Monitoring, logging, reliability, and cost awareness.
- Production-oriented DevOps practices.

## 📚 Documentation

Add project-specific documentation as the implementation progresses:

- Architecture diagrams and network layout.
- Terraform module inputs and outputs.
- GKE access and cluster administration.
- CI pipeline configuration and required variables.
- Helm chart configuration.
- Argo CD application setup.
- Secret integration and IAM permissions.
- Monitoring, troubleshooting, and cleanup procedures.

## 👨‍💻 About

Cloud and DevOps professional with 12+ years of IT experience, working across AWS, Azure, GCP, infrastructure automation, Kubernetes, CI/CD, GitOps, and DevSecOps.

This is an ongoing hands-on portfolio project focused on designing and implementing an end-to-end GKE delivery platform.

---

## ⚠️ Important Notes

- This README describes the intended implementation and roadmap; checklist items are not claims that the infrastructure has already been deployed.
- Replace placeholders such as `<gcp-project-id>`, `<gcp-region>`, `<cluster-name>`, and `<namespace>` with your actual environment values.
- Adapt build, test, Docker, and runtime configuration to the application's real source code.
- Validate Terraform plans, IAM permissions, API enablement, and GCP costs before creating or deleting resources.
- GKE Standard and Autopilot differ in cluster operations, node management, and pricing; document the selected mode in the environment configuration.
