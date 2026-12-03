# DMI with Agentic AI — Cohort 3

# Final Project Submission

Part of the DevOps Micro Internship (DMI) with Agentic AI

**Individual Cloud Deployment · Claude Code · Portfolio Evidence**

**Submission deadline:** 28 Nov 2026 (original date). An extension was granted for this submission; the revised date is not recorded here, so follow the DMI team's announcement.  

**Submission link:** [To be added by the DMI team]

## Student Details

| Field | Your response |
| --- | --- |
| Full name | Godwin Obi |
| Cohort 3 group | 2 |
| GitHub username | GodLoN |
| LinkedIn profile URL | `https://www.linkedin.com/in/godwin-obi-008a12177/` |
| Individual platform repository URL | https://github.com/GodLoN/petclinic-platform.git |

## Purpose

Build and deploy a platform for the existing Spring Petclinic Microservices application on your selected cloud platform individually. Use **Claude Code** to support platform engineering, review, and troubleshooting, while keeping infrastructure-changing decisions under human control.

## How to Complete This Document

Complete **Part A**. Submit **one completed document per student**. 

| Part | Required outcome |
| --- | --- |
| **Part A — Individual Project Deployment** | Personally build and deploy your own platform on your selected cloud platform using Claude Code, verify the application, and document your work. |


**Cloud deployment on AWS or Azure and Claude Code use are mandatory in both parts.** A local-only Docker Compose deployment does not satisfy either part. Local runs may be included as preparation evidence. 


### Cloud and Architecture Choices

Choose **AWS or Azure** for each project and record your choice in A1. You do not need to deploy to both cloud providers or submit separate dev and prod evidence. Both projects must run on Kubernetes and use Claude Code.

You may adapt the networking, services, resource sizes, deployment tools, and monitoring design to suit your project. NAT gateways and higher-cost resources are allowed. Record significant decisions and their trade-offs in the architecture decision section for each project. No additional screenshots are required for those decisions.


### Repository Responsibilities

| Repository | Purpose | Student responsibility |
| --- | --- | --- |
| [Spring Petclinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) | Existing application source code | Use the supplied application without modifying its application code. |
| Team platform repository | Team infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | One team member forks the [platform starter repository](https://github.com/pravinmishraaws/petclinic-platform) and adds all team members as collaborators. Use this shared repository, work on separate branches, and review changes through pull requests before merging into `main`. |
| Individual platform repository | Individual infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | Keep your individual implementation and deployment in a separate repository. |

Platform starter repository: [Petclinic Platform](https://github.com/pravinmishraaws/petclinic-platform). Adapt its cloud-specific configuration for Azure if you choose Azure.

Keep platform code and configuration in your platform repository. Use the project guidelines as your starting point and document architecture changes in the decision section below.


### Evidence Instructions

1. Replace every response placeholder with your own answer or link.

2. Include the required repository URLs, presentation links, and evidence.

3. Record the cloud region and deployment date for the project.

4. Remove credentials, tokens, private keys, and sensitive values from screenshots and logs. Do not commit secrets or Terraform state files.

5. Capture deployment evidence before cleanup. If the application is unavailable after cleanup, include dated screenshots and verification output.

6. Check that mentors can access your repositories, presentation, recording, screenshots, and published posts.


### Mandatory Agentic AI Evidence — Both Parts

Use Claude Code throughout your platform engineering workflow to support planning, infrastructure development, deployment, review, and troubleshooting. Include screenshots and brief explanations showing how you used Claude Code, reviewed its recommendations, and validated the results.

For **individual projects**, include focused evidence showing:

- A platform task you completed using Claude Code.

- How Claude Code assisted with implementation, review, or troubleshooting.

- How you reviewed its recommendations and verified the results.

Include relevant screenshots and brief explanations. Review and approve infrastructure changes before applying them.

---

# Part A — Individual Cloud Deployment

Complete this part personally. Include evidence of your own platform work, Claude Code workflow, cloud deployment, and verification.

## Task A1 — Deployment Details

### Goal

Record your individual platform repository and cloud deployment details.

### Evidence

| Field | Your response |
| --- | --- |
| Individual platform repository URL | https://github.com/GodLoN/petclinic-platform.git |
| Cloud platform | AWS |
| Cloud region | eu-central-1 |
| Cloud services used | Amazon S3, Amazon DynamoDB, Amazon VPC, Amazon EKS, Amazon EC2, Amazon ECR, AWS IAM, AWS STS, Amazon Route 53, AWS Certificate Manager, Elastic Load Balancing (ALB), Amazon CloudWatch, Amazon RDS for MySQL, AWS Secrets Manager, Amazon EBS (gp3 volumes for monitoring), Amazon SQS and Amazon EventBridge (Karpenter interruption queue) and AWS Budgets |
| Deployment tooling | Terraform for AWS infrastructure; Helm 3.22.1 with the generic chart `helm/petclinic-service` for the seven dev services; kubectl and platform scripts for shared Kubernetes resources. GitHub Actions builds, scans and pushes images (CI only, verified 1 December 2026). Argo CD v3.6.3 deploys the seven dev services from Git with auto-sync (Section 12). Prometheus, Alertmanager, Grafana, Loki, Fluent Bit and Zipkin run in-cluster in dev (Section 13). Metrics Server and Karpenter are installed in dev and were exercised only with isolated test workloads (Section 14). |
| Deployment date | 25–27 November 2026 (dev only; seven of eight services); Argo CD 1–2 December 2026; observability, scaling tests and the HIGH-001 fix 2 December 2026 |
| Deployment status | **Cleaned up on 3 December 2026 (A8); the application is now offline.** State as verified before cleanup: Dev: seven of eight services deployed; the seven-service scope was by design, and GenAI was intentionally not deployed because no OpenAI credential was supplied. The services are currently managed by Argo CD using the Helm chart's templates (auto-sync, Section 12); the Helm release revisions in this document are historical Section 10 evidence from 27 November 2026. The observability stack is active in dev. The recorded managed-node baseline is five `t4g.small` nodes until cleanup. Prod: prepared and reviewed (Section 16), not deployed. Security re-audit: Critical 0, High 0, Medium 6, Low 16 (Section 15). |
| Application URL | https://petclinic-dev.godlonlabs.com.ng (verified working before cleanup; offline since 3 December 2026, when its DNS record and load balancer were removed) |

**Service inventory (dev).** The release revisions are historical Section 10 evidence from 27 November 2026; current management is Argo CD using the Helm chart (Section 12).

| Service | Port | Section 9 deployment | Current management | Helm release revision (Section 10, historical) |
| --- | --- | --- | --- | --- |
| config-server | 8888 | Kustomize | Argo CD (Helm chart) | 1 |
| discovery-server | 8761 | Kustomize | Argo CD (Helm chart) | 1 |
| api-gateway | 8080 | Kustomize | Argo CD (Helm chart) | 2 |
| customers-service | 8081 | Kustomize | Argo CD (Helm chart) | 1 |
| visits-service | 8082 | Kustomize | Argo CD (Helm chart) | 1 |
| vets-service | 8083 | Kustomize | Argo CD (Helm chart) | 1 |
| admin-server | 9090 | Kustomize | Argo CD (Helm chart) | 1 |
| genai-service | 8084 | Not deployed | Not deployed (intentionally out of scope; no OpenAI credential supplied) | None |

---

## Task A2 — Platform Repository and Architecture

### Goal

Show your individual platform architecture and explain how your repository is organized.

### Evidence

### Architecture Diagram

Add your architecture diagram showing the cloud resources, Kubernetes cluster, application traffic flow, deployment tools, and monitoring components.

**Status:** the diagrams below show the architecture **as implemented in dev** (verified through 2 December 2026). The original proposal was the course reference architecture; the changes from it are listed under Architecture Decisions and Changes. Prod is configured but not deployed, and GenAI is not deployed.

**Diagram 1: runtime, request path, secrets and monitoring.** Solid arrows are request or data flow; dotted arrows are DNS lookups, configuration, registration, scraping or credentials. Route 53 only answers DNS queries; it does not carry or proxy requests, which go from the browser directly to the ALB. Requests reach the backend services through the API Gateway, not through Eureka: Eureka is only a registry that services and the gateway consult.

```mermaid
flowchart LR
    user(["User browser"]) -.->|"1. DNS lookup of the hostname"| r53["Route 53 alias record<br/>(DNS only)"]
    r53 -.->|"2. answers with the ALB address"| user
    user -->|"3. HTTPS requests"| alb["Application Load Balancer<br/>TLS 1.2/1.3, created by the<br/>AWS Load Balancer Controller"]
    acm["ACM certificate"] -.->|"attached to the HTTPS listener"| alb

    subgraph AWS["AWS eu-central-1: one VPC, two public subnets, security groups as the perimeter"]
        alb
        subgraph EKS["Amazon EKS petclinic-dev: 5 managed t4g.small ARM64 nodes"]
            gw["api-gateway"]
            subgraph Backends["Domain services"]
                cust["customers-service"]
                visits["visits-service"]
                vets["vets-service"]
            end
            cfg["config-server"]
            eur["discovery-server (Eureka registry)"]
            admin["admin-server"]
            genai["genai-service<br/>NOT DEPLOYED: out of scope, no OpenAI key supplied"]
            eso["External Secrets Operator"]
            subgraph Mon["Monitoring: namespaces monitoring and tracing"]
                prom["Prometheus + Alertmanager"]
                graf["Grafana"]
                loki["Loki + Fluent Bit"]
                zip["Zipkin"]
            end
            kp["Karpenter + Metrics Server<br/>installed; used for isolated tests only"]
        end
        rds[("Amazon RDS MySQL 8.4<br/>single-AZ, TLS VERIFY_IDENTITY")]
        sm["AWS Secrets Manager"]
    end

    alb -->|"HTTP routes"| gw
    gw --> Backends
    gw -.-> genai
    Backends -->|"MySQL over verified TLS"| rds
    gw -.->|"fetch config at start"| cfg
    Backends -.->|"fetch config at start"| cfg
    gw -.->|"look up backends"| eur
    Backends -.->|"register"| eur
    admin -.->|"reads registry"| eur
    sm -.->|"IRSA"| eso
    eso -.->|"Kubernetes Secret"| Backends
    Backends -.->|"/actuator/prometheus"| prom
    prom --> graf
    loki --> graf
    Backends -.->|"spans"| zip
    prom -->|"alerts"| mail(["Email recipient<br/>receipt unconfirmed"])
```

![Rendered image of Diagram 1](screenshots/project-architecture.png)

**Diagram 2: delivery (CI, GitOps and Terraform).** GitHub Actions only builds, scans, pushes and commits an image tag; it never deploys. Argo CD applies changes from Git.

```mermaid
flowchart LR
    tf["Terraform on my workstation<br/>S3 state + DynamoDB lock<br/>reviewed saved plans"] -->|"provisions"| aws["VPC, EKS, ECR, RDS, Route 53 + ACM,<br/>Secrets Manager, IAM, SQS/EventBridge, Budgets"]
    appfork["Application fork<br/>build-push.yml: test, arm64 build,<br/>Trivy gate on CRITICAL"] -->|"GitHub OIDC role, push SHA-tagged image"| ecr[("Amazon ECR<br/>8 ARM64 images")]
    appfork -->|"repository_dispatch"| platform["Platform repository<br/>update-image-tags.yml"]
    platform -->|"commit tag to helm-values/dev.yaml"| git[("Git main")]
    git -->|"Argo CD polls: Helm chart + values"| argo["Argo CD in EKS<br/>auto-sync (prune + self-heal) in dev"]
    argo -->|"sync"| eks["EKS workloads, petclinic-dev"]
    ecr -.->|"image pull"| eks
```

Route 53 resolves the hostname to the ALB's address (DNS resolution only; it does not proxy requests). User traffic then enters through the ALB (HTTP redirects to HTTPS) and reaches the API Gateway on EKS. The gateway forwards to Customers, Visits and Vets; those three connect to RDS MySQL over verified TLS. Config Server supplies centralised settings and Eureka lets the services find each other; neither carries user requests. External Secrets Operator copies the database credentials from Secrets Manager into a Kubernetes Secret using an IRSA role. The GenAI service and its route are not deployed (the route returns 503).

Terraform provisions the AWS infrastructure. GitHub Actions builds and scans images and pushes them to ECR, then commits the new tag to the platform repository; Argo CD deploys the Helm-managed workloads. Prometheus, Alertmanager, Grafana, Loki, Fluent Bit and Zipkin run in the cluster. Karpenter and Metrics Server are installed, but autoscaling of the application services is not enabled; five managed nodes remain the baseline. Prod is not part of the running system.

Dev repositories use MUTABLE tags and prod configuration uses IMMUTABLE tags, following the project specification. Because the Udemy assignment assumes immutable repositories, I demonstrated overwrite rejection in a temporary immutable repository and deleted it afterward.

### Architecture Decisions and Changes

Record significant architecture decisions, including changes from the proposed design. Copy the table for each decision you want to explain.

| Field | Your response |
| --- | --- |
| Decision name | Kubernetes 1.37 with AL2023 ARM64 workers |
| Decision status | Accepted |
| Context | The course specification referenced Kubernetes 1.29 and AL2 ARM64. Compatibility checks identified available versions for this deployment.  |
| Decision | Deploy Kubernetes 1.37 with AL2023 ARM64 on t4g.small managed worker nodes. Verify and pin compatible versions of all four managed add-ons. |
| Consequences | The cluster uses a supported Kubernetes release and ARM64-compatible workers and add-ons. Application container images must support linux/arm64. Future upgrades require compatibility review and Terraform changes. |

### EKS API endpoint access

| Field | Your response |
| --- | --- |
| Decision name | Private API access with restricted public access |
| Decision status | Accepted |
| Context | Worker nodes need reliable access to the Kubernetes API, while I need to administer the cluster from my workstation. |
| Decision | Enable the private API endpoint for node communication and the public endpoint restricted to my workstation's public IPv4 /32. |
| Consequences | Nodes reach the API within the VPC. Workstation access is limited to the configured address, which must be updated through Terraform if my public IP changes. |

### RDS engine and lifecycle settings

I deployed MySQL 8.4.11 with parameter family mysql8.4 instead of the
course's MySQL 8.0 reference. This decision followed the support-lifecycle
review performed before provisioning. Extended Support enrollment is
explicitly disabled.

The dev instance uses db.t4g.micro, Single-AZ, encrypted gp2 storage
starting at 20 GiB, a 30 GiB autoscaling ceiling and seven-day backups.
It is not publicly accessible and uses the existing RDS security group,
allowing MySQL traffic from the EKS node security group.

Prod is configured but not deployed. It uses 30-day backups, deletion
protection and a required final snapshot. These stronger safeguards
follow the backlog and review tutorial where they differ from the
technical specification.

I manually initialized the existing application SQL through an EKS debug
pod, in Customers, Vets, then Visits order. All seven tables and expected
seed-data counts were verified. After the Section 9 deployment, application
read requests returned data from RDS through Connector/J with
`sslMode=VERIFY_IDENTITY`. Write requests were not tested at that stage; the HIGH-001 probes of 2 December were non-mutating malformed POSTs (Section 15), and the first real write, a demonstration visit, was created on 3 December 2026 (A5-4).

### Secret delivery with External Secrets Operator

| Field | Your response |
| --- | --- |
| Decision name | External Secrets Operator with least-privilege IRSA |
| Decision status | Accepted; database credential synchronization verified in dev |
| Context | Workloads need secrets from AWS Secrets Manager without static AWS credentials in the cluster. |
| Decision | Install External Secrets Operator (ESO) chart 2.15.0 with Helm. Reuse the existing petclinic/dev/rds-credentials secret without modifying its values. Create the OpenAI secret container in Terraform without a value. |
| Consequences | The aws-secrets-manager ClusterSecretStore serves the petclinic-dev namespace. The petclinic-db-credentials ExternalSecret uses refreshPolicy Periodic and refreshInterval 1h. The database services consume petclinic-db-credentials through secretKeyRef. OpenAI synchronization and consumption remain pending. |

The ESO IAM policy allows only `secretsmanager:GetSecretValue` and
`secretsmanager:DescribeSecret` on the exact ARNs of the dev RDS and OpenAI
secrets. The role trust policy requires the cluster's OIDC provider, the
subject `system:serviceaccount:external-secrets:external-secrets-sa` and the
audience `sts.amazonaws.com`.

### Public ingress and TLS

| Field | Your response |
| --- | --- |
| Decision name | ALB ingress with a hostname-specific ACM certificate |
| Decision status | Accepted; verified in dev |
| Context | The domain is registered outside AWS and the application needs a public HTTPS endpoint. |
| Decision | Delegate godlonlabs.com.ng to a Route 53 hosted zone, validate an ACM certificate for petclinic-dev.godlonlabs.com.ng only, use the AWS Load Balancer Controller for the ALB, and point a Route 53 alias at it. Apply TLS policy ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09. |
| Consequences | HTTP redirects to HTTPS. TLS 1.2 and 1.3 are accepted; 1.0 and 1.1 are rejected. Post-quantum key negotiation is untested. |

**Known limitation (updated 2 December 2026):** the application has no user
authentication. Since commit `5e7ed95`, the ALB returns 403 for POST, PUT, PATCH
and DELETE on `/api*` unless the request comes from one allowed source IP, which
mitigates anonymous public writes but is not authentication. Reads, including
`/actuator/prometheus` and `/metrics` (MED-001), remain public. See Section 15.

### Kubernetes deployment in dev

| Field | Your response |
| --- | --- |
| Decision name | Kustomize deployment of seven services on three nodes (Section 9) |
| Decision status | Used for the initial dev deployment (Section 9); ownership then moved to Helm releases (Section 10) and, from Section 12, to Argo CD applying the Helm chart from Git |
| Context | The services need ordered startup, database TLS and enough node capacity. |
| Decision | Render Kustomize manifests and apply them with kubectl. Scale dev to three nodes. Pin the Spring configuration repository commit in Config Server. |
| Consequences | Seven services were deployed to dev from these manifests. The pinned configuration commit still applies. The three-node size was historical: dev was later increased to four nodes (Section 12) and five (Section 13); five managed nodes are the current recorded baseline. The old rendered Kustomize directory must not be bulk applied or deleted against the Helm-managed workloads. |

**Ownership of the seven dev services over time**

| Period | Applied by | Owner of the live objects |
| --- | --- | --- |
| 25–27 Nov 2026 (Section 9) | `kubectl apply` of Kustomize-rendered manifests | Kustomize manifests |
| 26–27 Nov 2026 (Section 10) | Manual `helm upgrade --install --take-ownership`, one service at a time | Helm releases (their revision numbers are historical evidence) |
| 1–2 Dec 2026 (Section 12) | Argo CD, from the platform repository's `main` | Argo CD Applications that render the same chart and values; dev uses auto-sync with prune and self-heal |

### Helm packaging

| Field | Your response |
| --- | --- |
| Decision name | One generic Helm chart with one release per service |
| Decision status | Accepted; seven dev releases deployed in Section 10 (since Section 12, Argo CD renders the same chart). Prod is render-only |
| Context | The services use the same kinds of Kubernetes objects but differ in ports, configuration, dependencies and database settings. |
| Decision | Use `helm/petclinic-service` for every service, with the release name equal to the service name. Values apply in order: chart `values.yaml`, `helm-values/{service}.yaml`, `helm-values/{env}.yaml`, then the image registry (and the database host for database services) at run time. |
| Consequences | Each release owns its Deployment, Service, ServiceAccount and ConfigMap `{service}-config`, plus an HPA and PodDisruptionBudget when enabled. The shared namespace, Ingress, RDS CA ConfigMap and External Secrets Operator (ESO) resources were not adopted. The registry and database host are not committed, so each install or upgrade supplies all value layers without `--reuse-values`. |

### Adopting the running workloads

| Field | Your response |
| --- | --- |
| Decision name | In-place Helm adoption, one service at a time |
| Decision status | Accepted for dev; failed-adoption recovery and return to Kustomize are untested |
| Context | The seven services were already running from Kustomize manifests. |
| Decision | Rehearse with Admin Server in an isolated namespace, then adopt each service with `--take-ownership`, without `--atomic` or `--force` and without deleting workloads first. |
| Consequences | Deployments, Services and ServiceAccounts kept their UIDs. Each adoption restarted the pod; with `maxSurge: 0` and `maxUnavailable: 1`, that interrupts the service. Limited node memory required approved temporary cordons for some changes. |

### Optional pod annotations

| Field | Your response |
| --- | --- |
| Decision name | Optional, validated `podAnnotations` in the generic chart |
| Decision status | Accepted; deployed on api-gateway in release revision 2 |
| Context | A service may need pod annotations, such as a Prometheus scrape hint, without a service-specific template. |
| Decision | Add `podAnnotations` with default `{}`, render it at `spec.template.metadata.annotations`, accept any valid annotation name with a string value, and reserve `checksum/config`. Set `prometheus.io/scrape: "true"` for api-gateway only. |
| Consequences | A pod-template change rolls the pod, which interrupts the gateway in dev. The annotation is only a hint: Prometheus (deployed in Section 13) scrapes through its own file-based target list, not through this annotation. |

### Restricting public writes by source IP (HIGH-001)

| Field | Your response |
| --- | --- |
| Decision name | ALB source-IP restriction on write methods |
| Decision status | Accepted; verified live in dev on 2 December 2026 |
| Context | The baseline audit (Section 15) found that anyone on the internet could POST, PUT, PATCH or DELETE customer, visit and GenAI data through the public API, because the application has no authentication. |
| Decision | Add ALB listener rules: allow requests from my single /32 address, return a fixed 403 for POST, PUT, PATCH and DELETE on `/api*`, and forward everything else to the gateway. The address is a private input in a git-ignored file, validated and rendered by `scripts/render-ingress.sh`, and is not in Git. |
| Consequences | Anonymous writes are blocked (unauthorised pod: writes 403, reads 200; allowed workstation: writes reach the application). This is a network control, not authentication: anyone behind the allowed address can still write, the address can change and then needs a re-render, and public reads (including metrics) are unchanged. |

### Karpenter and Metrics Server as a bounded test

| Field | Your response |
| --- | --- |
| Decision name | Install node autoscaling and prove it with isolated test workloads only |
| Decision status | Accepted; demonstrated on 2 December 2026; default pool and Spot not enabled |
| Context | The assignment asks for scaling, but the five-node dev cluster has thin memory headroom and the application services are single replicas. |
| Decision | Install Metrics Server and Karpenter 1.15.3, create only a tainted `scaling-test` NodePool (on-demand `t4g.small`, 4 CPU limit), run bounded test pods and one test HPA in their own namespace, then delete them. Keep application autoscaling off in dev. |
| Consequences | Provisioning, consolidation and HPA scaling are demonstrated without risking the real services. Karpenter never disrupts the managed nodes. The pool limit caps capacity but is not a billing cap. See Section 14. |

If you followed the proposed architecture without changes, write: **“No architecture changes were made.”**

---

#### Screenshot A2-1 — Platform Repository Structure

Add a screenshot of your platform repository’s folder structure in VS Code or GitHub.

Below the screenshot, identify the folders containing:

- Terraform infrastructure code.

- Kubernetes deployment files, Helm charts, and Helm values where used.

- CI/CD and ArgoCD configuration, or the deployment tools you selected.

- Claude Code configuration.

- Project documentation.

![Platform repository folder structure in the VS Code Explorer](screenshots/a2-platform-repository.png)

The VS Code Explorer (local clone of `petclinic-platform`) shows the top-level folders `.claude`, `.github`, `docs`, `helm`, `helm-values`, `k8s`, `scripts` and `terraform`, and the files `.gitignore`, `.mcp.json`, `CLAUDE.md` and `README.md`. The folders are collapsed in the capture, so the contents listed below come from the repository, not from the screenshot:

| Need | Folder or file in `petclinic-platform` |
| --- | --- |
| Terraform infrastructure code | `terraform/environments/{dev,prod}/` and `terraform/modules/` (vpc, eks, ecr, rds, dns, secrets, eso, lb-controller, github-oidc, karpenter, budgets, observability) |
| Kubernetes files, Helm chart and values | `k8s/base/` (namespaces, ingress, external-secrets, observability, karpenter, metrics-server, scaling-test), `helm/petclinic-service/` and `helm-values/` |
| CI/CD and Argo CD | `.github/workflows/update-image-tags.yml`, `k8s/argocd/` (install, projects, applications for dev and prod) and `scripts/`; the image build workflow `build-push.yml` is in the application fork |
| Claude Code configuration | `CLAUDE.md`, `.claude/` (`settings.json`, `rules/`, `hooks/`, `agents/`, `skills/`) and `.mcp.json` |
| Project documentation | `docs/` (guides, `docs/security/`, production readiness review, backlog) and `README.md` |

---

## Task A3 — Individual Agentic AI Evidence — Required

### Goal

Demonstrate how you used Claude Code during your individual project and verified its work.

### Task You Worked On

Choose **one task** you completed using Claude Code—for example, configuring Terraform, reviewing Kubernetes manifests, or troubleshooting a deployment.

**What was the task, and how did Claude Code help?**

I used Claude Code to implement the remote Terraform backend and initial platform structure for PETPLAT-1 through PETPLAT-5. It read the backlog and technical specification, scaffolded the environment and module directories, and generated the S3/DynamoDB bootstrap script and backend configuration.

### Evidence

#### Screenshot A3-1 — Working with Claude Code

Add a screenshot showing your request to Claude Code and its response or actions for the chosen task. Use additional screenshots if needed.

![Screenshot A3-1](screenshots/a3-1-remote-state-prompt.png)
![Screenshot A3-1](screenshots/a3-1-remote-state-response.png)

---

#### Screenshot A3-2 — Verification Result

Add a screenshot showing how you verified the result—for example, successful Terraform validation, a successful pipeline run, or Kubernetes pods showing `Running` with all containers ready.

![Screenshot A3-2](screenshots/a3-2-dev-remote-init.png)
![Screenshot A3-2](screenshots/a3-2-prod-remote-init.png)

**What did you check before accepting Claude Code’s work? Mention any recommendation you corrected or rejected, if applicable.**

I reviewed the bootstrap script and the dev/prod backend configuration. I checked S3 versioning, AES256 encryption, public-access blocking, DynamoDB’s String partition key named LockID, and separate state keys for dev and prod. I also checked the generated changes against the task scope before running them.

**How did you confirm that the result worked?**

I ran the bootstrap in eu-central-1 and successfully initialised the S3 backend in both Terraform environments. Terraform validation passed, and I checked the bucket versioning and active DynamoDB lock table. The A3 screenshots show the Claude Code task and successful backend initialisation.

### Claude Code Features Used

Which features supported your chosen task: `CLAUDE.md`, skills, subagents, MCP connections, or hooks?

Name the features used and briefly explain how they helped. You do not need to attach their configuration files.

For this task, CLAUDE.md and the local backlog/specification supplied project context and conventions. Across the wider project, Claude Code generated and reviewed platform changes, repository hooks intervened during command execution, and the security-auditor subagent produced the Section 15 audit and re-audit.

The repository also contains path-specific rules, skills and MCP configurations. I distinguish configured features from demonstrated use and do not claim that every configured integration was exercised. I reviewed saved Terraform plans and checked deployment results; the histogram incident in A7 demonstrates why generated configuration still needs runtime verification.

**Use evidence from your individual project for this section.**

---

## Task A4 — Cloud Provisioning and Deployment

### Goal

Create the required cloud infrastructure and deploy Spring Petclinic to Kubernetes using your platform.

### Step 1 — Prepare the Environment

#### Prerequisites and Configuration

List the tools and configuration needed to run your deployment. Include the relevant configuration file names and required variable names. Do not include secret values.

I used WSL Ubuntu, Git, VS Code, Claude Code, Terraform 1.9.8,
AWS CLI v2, kubectl, Helm 3.22.1, Docker Engine, Docker Buildx,
OpenJDK 17 and the application's Maven wrapper.

AWS CLI authentication targets my project account in eu-central-1.
Terraform uses terraform/environments/dev/backend.tf and local,
gitignored terraform.tfvars. The EKS variable
eks_public_access_cidrs restricts public API access to my workstation.

The ECR module accepts service_names and environment, with configurable
tag mutability. Dev repositories use MUTABLE tags; prod configuration
uses IMMUTABLE tags.

scripts/ecr-login.sh authenticates Docker to ECR.
scripts/build-push-images.sh accepts --env, --tag, --region,
--app-repo and --builder. The petclinic-arm64 Buildx builder supports
linux/arm64 through ARM64 emulation.

scripts/install-eso.sh installs ESO, scripts/apply-secrets-config.sh
applies the namespace, ClusterSecretStore and database ExternalSecret from
k8s/base, and scripts/verify-db-secret.sh compares the synchronized values
with Secrets Manager while printing only the result. ESO Helm values are in
helm-values/external-secrets.yaml.

scripts/install-lb-controller.sh installs the AWS Load Balancer Controller,
scripts/render-ingress.sh renders the Ingress, and scripts/render-k8s.sh
renders the manifests under k8s/ for deployment. The platform repository
checkpoint for the Section 9 deployment is commit 3d00a6b.

For Section 10, scripts/validate-helm.sh validates the generic chart for all
eight services in dev and prod without installing anything. Section 10
commits are listed under Step 3.

No credentials, local variable values or Terraform state are included
in this submission.

##### Tools and Configuration
- WSL
- Git
- Claude Code
- AWS CLI
- Terraform 1.9.8
- kubectl 1.37.1
- Helm 3.22.1

##### Configuration File Name
- backend.tf
- providers.tf 
- versions.tf
- local terraform.tfvars
- helm/petclinic-service/values.yaml
- helm-values/{service}.yaml
- helm-values/dev.yaml

##### Required variables
- aws_region 
- project
- environment
- eks_public_access_cidrs
- image.registry (Helm value supplied at run time)
- database.host (Helm value supplied at run time for the three database services)

#### Commands Used

Paste the commands you used to obtain your platform repository and prepare the application source or container images. If your pipeline performs these steps, provide the pipeline file link instead.

```text
cd ~/spring-petclinic/petclinic-platform

./scripts/build-push-images.sh --env dev --tag v1.0.0 --dry-run

set -o pipefail
./scripts/build-push-images.sh --env dev --tag v1.0.0 \
  2>&1 | tee /tmp/petclinic-images-v1.0.0.log

IMAGE="171452894258.dkr.ecr.eu-central-1.amazonaws.com/petclinic-dev/api-gateway:v1.0.0"

docker pull --platform linux/arm64 "$IMAGE"
docker image inspect "$IMAGE" \
  --format 'Platform: {{.Os}}/{{.Architecture}}'
```

### Step 2 — Provision your selected cloud platform Resources

### Infrastructure Provisioning

Briefly explain how you created the cloud infrastructure. Include the commands you ran or the provisioning pipeline link.

I provisioned the shared Terraform backend in eu-central-1 and initialized both environment roots. I reviewed and applied the saved dev VPC plan, which added 22 resources, and verified the network in AWS. I then reviewed and applied the dev EKS plan, which added 18 resources. At provisioning, the petclinic-dev cluster ran Kubernetes 1.37 with two Ready t4g.small ARM64 workers using Amazon Linux 2023; the node group was later scaled to three (Section 9), four (Section 12) and five (Section 13), and five is the current recorded baseline. All four managed add-ons are Active. I verified node capacity, the IAM OIDC provider, and the worker-role policy attachments.

I then reviewed and applied ecr-dev.plan, which added 16 resources:
eight private ECR repositories and eight lifecycle policies, with zero
changes and zero destroys. All repositories use AES256 encryption,
scan-on-push and the petclinic-dev/{service} naming convention.
Lifecycle rules retain the latest 10 tagged images and expire untagged
images seven days after push.

I built and pushed all eight application images with tag v1.0.0,
verified each tag and digest in ECR, and confirmed the API Gateway
image supports linux/arm64. Its private-registry pull test succeeded.
Its scan reported 4 HIGH, 12 MEDIUM and 6 LOW findings, which remain
documented for remediation.

```bash
terraform -chdir=terraform/environments/dev plan -out=ecr-dev.plan
terraform -chdir=terraform/environments/dev apply ecr-dev.plan
```

I reviewed and applied rds-dev.plan, which added six resources with
zero changes and zero destroys. The RDS instance became available with
MySQL 8.4.11, and its parameter group was in sync.

Terraform generated the database credentials and stored them in
petclinic/dev/rds-credentials in Secrets Manager. Sensitive values are
redacted from normal Terraform output but remain present in Terraform
state, which uses the protected remote backend.

From a temporary EKS debug pod, I connected using TLS VERIFY_IDENTITY.
I verified the databases, utf8mb4 character set, utf8mb4_unicode_ci
collation and active TLS cipher. I then initialized the seven application
tables and confirmed the expected demonstration-data counts.

For Section 8, I applied the dev secrets plan, which added four resources
with zero changes and zero destroys: the OpenAI secret container, the ESO
IAM policy, the IAM role and the policy attachment. The existing RDS secret
was reused without modifying its values. The new OpenAI secret container has
no value.

I installed ESO chart 2.15.0. All three ESO pods were Running and 1/1 Ready
with zero restarts. The aws-secrets-manager ClusterSecretStore is Ready and
Valid, and the petclinic-db-credentials ExternalSecret is Ready=True with
reason SecretSynced. The verification script reported MATCH for both the
username and password keys of the target Kubernetes Secret against Secrets
Manager.

```bash
terraform -chdir=terraform/environments/dev plan -out=secrets-dev.plan
terraform -chdir=terraform/environments/dev apply secrets-dev.plan

./scripts/install-eso.sh --env dev --execute
./scripts/apply-secrets-config.sh --env dev --execute
./scripts/verify-db-secret.sh --env dev
```

OpenAI synchronization remains pending.

For Section 7, I applied the DNS foundation (six resources added), then the
certificate validation (one added) and the ALB alias record (one added), each
with zero changes and zero destroys. I verified public delegation of
godlonlabs.com.ng to the Route 53 nameservers, ACM certificate status ISSUED
and the Route 53 alias to the ALB.

Historical description, before HIGH-001 (Section 15) added the write-restriction
rules: the ALB had two listeners and three rules: the HTTP redirect, HTTPS host and
path forwarding to the API Gateway, and the HTTPS default 404. The applied TLS
policy is ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09. TLS 1.2 and 1.3 were
accepted and 1.0 and 1.1 rejected. Post-quantum negotiation was not tested.

For Section 9, I scaled dev to three Ready nodes.

#### Screenshot A4-1 — Successful Infrastructure Provisioning

Add a screenshot showing successful infrastructure provisioning. For Terraform, show the completed `terraform apply` output. If provisioning runs through a pipeline, show the successful run.

Include the reviewed plan summary if your workflow uses a plan and approval step.

![Screenshot A4-1](screenshots/s3-dev-vpc-plan.png)
![Screenshot A4-1](screenshots/s3-dev-vpc-apply.png)
![Screenshot A4-1](screenshots/s4-dev-eks-plan.png)
![Screenshot A4-1](screenshots/s4-dev-eks-apply.png)
![Screenshot A4-1](screenshots/s5-dev-ecr-plan.png)
![Screenshot A4-1](screenshots/s5-dev-ecr-apply.png)
![RDS plan](screenshots/s6-dev-rds-plan.png)
![RDS apply](screenshots/s6-dev-rds-apply.png)
![Secrets and ESO IAM plan summary](screenshots/s8-dev-secrets-plan.png)
![Secrets and ESO IAM apply](screenshots/s8-dev-secrets-apply.png)
![DNS foundation apply](screenshots/s7-dev-dns-apply.png)
![Certificate validation plan summary](screenshots/s7-certificate-validation-plan.png)
![Certificate validation apply](screenshots/s7-certificate-validation-applied.png)
![ALB alias apply](screenshots/s7-dns-alias-applied.png)

---

#### Screenshot A4-2 — Cloud Resources

Add screenshots showing the cloud resources created for your individual project, with the cloud region visible. Use additional screenshots where needed.

![Screenshot A4-2](screenshots/s3-dev-igw.png)
![Screenshot A4-2](screenshots/s3-dev-public-routes.png)
![Screenshot A4-2](screenshots/s3-dev-node-sg-inbound.png)
![Screenshot A4-2](screenshots/s3-dev-public-subnets.png)
![Screenshot A4-2](screenshots/s4-eks-nodes.png)
![Screenshot A4-2](screenshots/s4-eks-addons.png)
![Screenshot A4-2](screenshots/s4-eks-oidc-provider.png)
![Screenshot A4-2](screenshots/s4-node-capacity.png)
![Screenshot A4-2](screenshots/s4-eks-system-pods.png)
![Screenshot A4-2](screenshots/s4-test-pod-scheduling.png)
![Screenshot A4-2](screenshots/s5-ecr-repositories.png)
![Screenshot A4-2](screenshots/s5-ecr-repository-settings.png)
![Screenshot A4-2](screenshots/s5-ecr-lifecycle-policy.png)
![Screenshot A4-2](screenshots/s5-ecr-app-images.png)
![Screenshot A4-2](screenshots/s5-ecr-image-arm64.png)
![Screenshot A4-2](screenshots/s5-ecr-app-image-scan.png)
![Screenshot A4-2](screenshots/s5-ecr-pull-test.png)
![RDS instance settings](screenshots/s6-rds-instance-details.png)
![Database secret metadata](screenshots/s6-rds-secret-metadata.png)
![Initial databases and empty schema](screenshots/s6-rds-databases-tables.png)
![MySQL parameters and TLS](screenshots/s6-rds-parameters-tls.png)
![Seven initialized tables](screenshots/s6-rds-schema-initialized.png)
![ESO installation and pod status](screenshots/s8-eso-install.png)
![ClusterSecretStore and ExternalSecret status](screenshots/s8-eso-secret-synced.png)
![Database secret key comparison](screenshots/s8-db-secret-verification.png)
![Public DNS delegation](screenshots/s7-dns-delegation.png)
![Route 53 certificate validation record](screenshots/s7-route53-validation-cname.png)
![Load Balancer Controller status](screenshots/s7-lb-controller-install.png)
![Ingress ALB address](screenshots/s7-ingress-alb-address.png)
![Ingress details](screenshots/s7-ingress-details.png)
![Route 53 ALB alias](screenshots/s7-route53-app-alias.png)

Pre-hardening evidence, captured before the TLS policy update:

![Pre-hardening evidence: ALB listeners before the TLS policy update](screenshots/s7-alb-listener-rules.png)

![HTTPS listener rules](screenshots/s7-alb-https-forwarding-rule.png)
![Applied TLS policy verification summary](screenshots/s7-alb-tls-policy-verification.png)
![Three Ready dev nodes](screenshots/s9-dev-node-scale-applied.png)


### Step 3 — Deploy the Application

### Deployment Method

Briefly explain how you deployed Spring Petclinic to Kubernetes. Include the commands you ran or the deployment pipeline link.

The seven dev services were initially deployed with Kustomize (Section 9),
adopted as Helm releases (Section 10), and subsequently managed by Argo CD
using the Helm chart (Section 12). GenAI is not deployed because its OpenAI
secret has no value. Prod is render-only.

#### Section 9 — Initial Kustomize deployment (historical)

I deployed seven services to the petclinic-dev namespace with Kustomize:
config-server, discovery-server, api-gateway, customers-service,
visits-service, vets-service and admin-server. All were 1/1 Ready with zero
restarts at verification.

**Do not rerun these commands against the current environment, even with a
selector.** Do not bulk apply or delete `k8s/.rendered/dev`: an apply would
overwrite Helm-managed objects and a delete would remove them.

```bash
./scripts/render-k8s.sh --env dev
kubectl apply -f k8s/base/namespaces/petclinic-dev.yaml
kubectl apply -k k8s/.rendered/dev -l app.kubernetes.io/name=config-server
kubectl apply -k k8s/.rendered/dev -l app.kubernetes.io/name=discovery-server
kubectl apply -k k8s/.rendered/dev -l 'app.kubernetes.io/name in (rds-ca,customers-service)'
kubectl apply -k k8s/.rendered/dev -l 'app.kubernetes.io/name in (vets-service,visits-service)'
kubectl apply -k k8s/.rendered/dev -l app.kubernetes.io/name=api-gateway
kubectl apply -k k8s/.rendered/dev -l app.kubernetes.io/name=admin-server
```

Config Server uses corrected probes (TCP startup and liveness, and readiness on
`/application/default`) and serves the pinned configuration commit
`323993ce2519c6d02df63e08bf4458d123d3b611`. I checked the served commit through
a localhost port-forward. Also through localhost, Customers returned 10 owners.
One Customers Service endpoint was verified.

I changed the API Gateway resources and verified them in the running pod:
requests 128m CPU and 256Mi memory, limits 500m CPU and 512Mi memory.

#### Section 10 — Helm packaging and migration

The generic chart `helm/petclinic-service/` (version 0.1.0) packages each service
as its own release. An Admin Server rehearsal in an isolated namespace passed
adoption, upgrade and rollback before I adopted the running dev objects one
service at a time. The decisions are recorded in A2.

Adoption command pattern:

```bash
helm upgrade --install "$SERVICE" helm/petclinic-service -n petclinic-dev \
  -f "helm-values/$SERVICE.yaml" -f helm-values/dev.yaml \
  --set-string image.registry="$REGISTRY" \
  --take-ownership
kubectl -n petclinic-dev rollout status "deployment/$SERVICE" --timeout=8m
```

Customers, Visits and Vets also need `--set-string database.host="$DB_HOST"`.

**Migration checkpoints (2026, UTC)**

| Order | Release | New pod Ready | Recorded result |
| --- | --- | --- | --- |
| 1 | admin-server | 26 Nov 23:51:53 | Post-adoption checks passed; no public route |
| 2 | vets-service | 27 Nov 00:08:43 | Checks passed; sampled public Vets read failed for about 80 s |
| 3 | visits-service | 27 Nov 00:22:10 | Checks passed; sampled public route failed for about 95 s |
| 4 | customers-service | 27 Nov 08:21:58 | Checks passed after an approved temporary cordon; sampled public route failed for about 90 s |
| 5 | discovery-server | 27 Nov 09:27:38 | Rollout command failed on workstation connectivity; later read-only checks passed; outage measurement incomplete |
| 6 | config-server | 27 Nov 18:16:50 | Accepted; the response comparison gate failed as written (script exit code 4), with only temporary clone-directory names differing; outage not measured |
| 7 | api-gateway | 27 Nov 18:53:15 | Accepted; scripted checks passed; public outage enclosing window 95–97 s (upper bound if continuous) |

The platform Helm guide marks Config Server and API Gateway as accepted. It
still shows acceptance pending for the other five releases.

| Platform commit (`epic-16-helm`) | Message |
| --- | --- |
| `d52f7d0` | feat(helm): add service chart and verify Admin migration |
| `a975214` | feat(helm): support optional pod annotations |
| `4f7c9bb` | docs(helm): record Gateway pod annotations upgrade |

These commits were not on GitHub when checked on 28 November 2026. They were pushed
to my platform repository on 1 December 2026 and are now on its `main` branch.

#### Section 10 — Optional pod annotations

The chart default, in `helm/petclinic-service/values.yaml`:

```yaml
podAnnotations: {}
```

The optional entries are rendered under `spec.template.metadata.annotations` in
`helm/petclinic-service/templates/deployment.yaml`:

```yaml
      annotations:
        checksum/config: {{ include "petclinic.configData" . | sha256sum }}
        {{- with .Values.podAnnotations }}
        {{- toYaml . | nindent 8 }}
        {{- end }}
```

The Gateway setting, in `helm-values/api-gateway.yaml`:

```yaml
podAnnotations:
  prometheus.io/scrape: "true"
```

- The empty map is an explicit optional default; a null or omitted setting adds
  no extra annotations.
- The existing `checksum/config` annotation is preserved. Setting it through
  `podAnnotations` fails the render.
- Validation is generic, not Prometheus-specific: it accepts valid annotation
  names with string values and rejects non-map input, non-string values and
  invalid names.
- Customers keeps `checksum/config` and has no `prometheus.io/scrape` annotation.
- A Deployment's `metadata.annotations` belong to the Deployment object.
  `spec.template.metadata.annotations` belong to the pods it creates, so changing
  them triggers a rollout.
- Full feature validation (`./scripts/validate-helm.sh`) passed 161 checks with
  0 failures.
- Historical Section 10 statement (27–28 November): Prometheus was not deployed at that time; it was deployed in Section 13 (2 December). This showed annotation support, not successful scraping.

#### Section 10 — API Gateway upgrade to revision 2 (historical, 27 November 2026)

```bash
helm upgrade api-gateway helm/petclinic-service -n petclinic-dev \
  -f helm-values/api-gateway.yaml -f helm-values/dev.yaml \
  --set-string image.registry="$REGISTRY" \
  --description "add prometheus.io/scrape pod annotation (commit a975214)"
```

| Release revision | Updated (UTC) | Status | Chart |
| --- | --- | --- | --- |
| 1 | 2026-11-27 18:52:20 (installed) | superseded | petclinic-service-0.1.0 |
| 2 | 2026-11-27 20:05:20 | deployed | petclinic-service-0.1.0 |

A release revision numbers each install, upgrade or rollback of one release. The
chart version comes from `Chart.yaml` and identifies the chart package. It stayed
at 0.1.0 although the template changed, so the revision 2 description records
commit `a975214`.

**Release state:** the revision 2 checks on 27 November recorded seven deployed
releases: api-gateway at revision 2, with revision 1 superseded, and the other
six unchanged at revision 1. This is historical Section 10 evidence: since 1–2 December the services are managed by Argo CD using the Helm chart (Section 12), so these revision numbers are not the current management record.

| Check (27 November, UTC) | Result |
| --- | --- |
| Change | Added the scrape annotation; configuration checksum and pod spec settings unchanged |
| Capacity | One node passed the 450Mi post-placement memory gate; the other two were temporarily cordoned, without draining |
| Rollout | `api-gateway-7fcdbc88b7-d7l9t` Ready at 20:06:04, zero restarts, both dependency waits completed |
| Annotation | Verified on the Deployment pod template and the running pod |
| ALB target | Healthy and matching the Service endpoint |
| Public reads | Three consecutive rounds passed with unchanged content (20:06:36–20:07:01) |
| Other releases | The other six releases and their pods were unchanged |
| Nodes | Cordons removed and verified at 20:06:19 and 20:06:26; all three nodes verified schedulable by 20:08:20 |

**Rendered and live annotations match (api-gateway pod template)**

| Evidence | Source | `checksum/config` | `prometheus.io/scrape` |
| --- | --- | --- | --- |
| Local rendering | Offline `helm template` of the committed chart and dev values with a placeholder registry, 28 November | `869fbd5b…` | `"true"` |
| Live cluster | Revision 2 checks, 27 November 20:07 UTC: Deployment pod template and running pod | `869fbd5b…` | `"true"` |

The full checksum values in the local render and the live Deployment pod template
are identical. Customers had no scrape annotation in either local rendering or
the live checks. These values come from terminal output and are recorded here as
text.

**Public outage:** the enclosing window was 52–54 seconds per route. This is an
upper bound, assuming one continuous outage per route inside its window, not a
measured exact duration. Successful samples resumed at 20:06:06.9–20:06:10.1,
before the uncordons were verified, so recovery is not attributed to uncordoning.

Gateway Helm rollback remains untested. The new pod log had no `ERROR` lines;
its 53 `WARN` lines were not reviewed for this revision.

**Udemy Assignment 10:** submitted on Udemy (my confirmation). This is separate
from the eight-release requirement, which remains incomplete: seven releases are
deployed, by design, and GenAI was intentionally not deployed (no OpenAI credential
was supplied).

#### Section 11 — GitHub Actions CI (verified 1 December 2026)

A push to the application repository's `main` runs `build-push.yml`: build and
test each changed service, build a `linux/arm64` image, scan it with Trivy, push
it to dev ECR, then send `repository_dispatch` to the platform repository, where
`update-image-tags.yml` commits the new tags to `helm-values/dev.yaml`.

| Check | Verified result |
| --- | --- |
| AWS authentication | GitHub Actions OIDC; the IAM role trusts only the application repository's `main` branch and can push only to the eight dev ECR repositories |
| Application run | [46645429355](https://github.com/GodLoN/spring-petclinic-microservices/actions/runs/46645429355), attempt 2: success, commit `347f2d7` |
| Images | All eight built for `linux/arm64` and pushed to dev ECR with tag `347f2d7` |
| Trivy gate | Zero CRITICAL findings in all eight scans; HIGH findings do not block |
| Dispatch | Sent automatically for all eight services |
| Platform run | [46648380293](https://github.com/GodLoN/petclinic-platform/actions/runs/46648380293): success |
| Dev image selection | Bot commit `7479428` replaced the eight `v1.0.0` digests in `helm-values/dev.yaml` with tag `347f2d7` |
| CI documentation | Commit `9b9c88b` is published on the platform repository's `main` |

Earlier attempts failed. The first run stopped on CRITICAL dependency findings
and on Maven Central HTTP 429 responses. I upgraded Spring Boot from 4.0.1 to
4.0.10 and Spring Cloud from 2025.1.0 to 2025.1.5, keeping the gate unchanged. These are dependency-version changes to `pom.xml` in the application fork (commit `347f2d7`), not changes to application business logic.
In the next run, `admin-server` hit HTTP 429 again on attempt 1; re-running only
the failed job succeeded.

**Historical Section 11 statement (1 December 2026):** no EKS deployment had occurred at that point, and the new dev tags were recorded in Git only. Section 12 subsequently deployed image `347f2d7` through Argo CD (see below). GenAI is still pending. Pipeline rollback is not tested.

#### Section 12 — Argo CD GitOps (verified 1–2 December 2026)

Argo CD v3.6.3 runs in namespace `argocd` and manages the seven dev services
from the platform repository's `main` (chart `helm/petclinic-service` plus the
service and dev values files). Dev uses auto-sync with prune and self-heal.
Platform commits: `416982e` (install, applications, guide) and `adf8c94`
(activation record).

| Check | Verified result |
| --- | --- |
| Capacity | Dev node group desired size 3 to 4 through a saved Terraform plan that changed only the desired size |
| Adoption of the running Helm workloads | Seven Applications `Synced` and `Healthy`. The diff before each sync showed only the tracking annotation and a removed render label; pods, Deployment specs and Service specs (including ClusterIP) were unchanged and nothing restarted |
| Image release `347f2d7` | Rolled out one service at a time; each rollout was Ready with 0 restarts, and public checks passed (home page 200, 10 owners, 6 vets, 4 visits for pets 7 and 8) |
| GitOps loop | A test annotation on admin-server (`3bdf0b7`) was live in about 4.5 minutes; its revert (`a9fa3fd`) was live in about 4 minutes. Both are under the 10-minute target, and most of the time is Argo's polling interval |

![Argo CD: all seven dev Applications Healthy and Synced on target revision main](screenshots/s12-argocd-applications-healthy.png)

**Not done in Section 12:** GenAI was intentionally not activated; the prod Applications exist as
manifests but were never applied (no prod cluster); and the Argo CD UI was only
used through a localhost port-forward.

**Argo CD initial admin secret (reconciled).** The Section 12 record (1–2 December)
listed setting the admin and developer passwords and deleting
`argocd-initial-admin-secret` as still open. The Section 15 baseline audit
(2 December, LOW-016) then found that Secret already absent, with the Argo CD
server not publicly exposed (ClusterIP). The records do not show when or how the
Secret was removed, and the audit left "confirm the admin password was changed"
as an open action. No password change is inferred: the password status is
unconfirmed, and the audit reported the built-in `admin` account as enabled.

#### Section 13 — Observability (verified 2 December 2026)

Prometheus v3.16.0, Alertmanager v0.35.1, Grafana 13.3.2, Loki 3.7.11,
Fluent Bit 5.2.1, kube-state-metrics v2.20.0 and Zipkin 3.6.1 (zipkin-slim) were
added from `k8s/base/observability` through its dev overlay. All are ARM64
images, and every Pod reached Ready. A fifth node was added first (dev node group
size 4 to 5 through a saved plan that changed only `desired_size` and `max_size`).
Prometheus, Loki and Grafana use three encrypted `gp3` volumes through the EBS CSI
driver (10Gi, 10Gi and 5Gi). Platform commits: `a78539e` (stack and Helm tracing
settings) and `c1689af` (histogram fix).

| Check | Verified result |
| --- | --- |
| Metrics targets | 14 targets up: api-gateway, customers, visits and vets (`/actuator/prometheus`, 15s), five cAdvisor, kube-state-metrics, Prometheus, Alertmanager and Loki. Config Server (returns Config Server JSON at that path), Discovery Server and Admin Server (404) are not scraped. |
| Histograms and latency | About 414 `http_server_requests_seconds_bucket` series per service; p95 latency is computed |
| Alert rules | Five Prometheus rules and two Loki rules loaded and evaluating (`health: ok`), connected to Alertmanager |
| Logs | Fluent Bit on every node sends logs to Loki with `namespace`, `pod`, `container` and `service` labels |
| Traces | Zipkin holds real application traces: 60 of 60 `/api/` traces span api-gateway and a domain service (customers, visits or vets) with database spans |
| Grafana | Data sources with UIDs `prometheus` and `loki`; Overview, Per-Service and JVM dashboards provisioned from files; the Overview and Explore captures below were taken in the browser |

![Grafana Petclinic Overview: 4 targets up, 0 down, request rate, p95 latency and ERROR log rate per service](screenshots/s13-grafana-metrics.png)
![Grafana Explore with the Loki data source: petclinic-dev container logs](screenshots/s13-loki-logs.png)

**Incident and recovery.** My first push set the histogram environment variable
as `MANAGEMENT_METRICS_DISTRIBUTION_PERCENTILES_HISTOGRAM_HTTP_SERVER_REQUESTS`.
Spring bound it to `percentiles.histogram`, a numeric property, so api-gateway,
customers, visits and vets crash-looped on start for about 20 minutes (dev
only). The new `ServiceDown` and `PodRestartLoop` alerts fired and Alertmanager
reported sending emails. The correct variable for `percentiles-histogram` is
`..._PERCENTILESHISTOGRAM_HTTP_SERVER_REQUESTS`; the fix `c1689af` was
synced by Argo CD and all seven services recovered with no further restarts.

**Pending in Section 13:**

- Email delivery is **not verified**. A test alert was sent, and Alertmanager
  reported no failed email notifications, but I have not confirmed receipt in the
  recipient mailbox. Slack is optional and not configured.
- Prometheus UI, Zipkin UI and Spring Boot Admin screenshots were captured on 3 December 2026 and are in A6. The 60-trace Zipkin result above comes from the Zipkin API, not from a screenshot.
- GenAI (its workload is absent, so its scrape target is prepared but not loaded)
  and the prod overlay (it builds but was never deployed) remain pending.
- No load or failure test was run beyond the real incident above.

#### Section 14 — Scaling and cost controls (verified 2 December 2026)

Metrics Server v0.9.1 and Karpenter 1.15.3 were installed in dev, and a monthly
budget was added. Everything was exercised with **isolated test workloads**; the
real services were not autoscaled. Platform commits: `b58b996` (Metrics Server,
Karpenter, test workloads, budget module), `e538623` (the vpc module owns the
Karpenter discovery tags; budget filter fix) and `cb543e6` (record of the budget
apply and its coverage limits). Details: `docs/scaling-guide.md`.

| Check | Verified result |
| --- | --- |
| Terraform | Saved plan re-verified before apply: 27 added, 0 changed, 0 destroyed (Karpenter IRSA and node roles, instance profile, EKS access entry, interruption queue and four EventBridge rules) |
| Metrics Server | APIService `v1beta1.metrics.k8s.io` Available; `kubectl top nodes` and `top pods -A` returned data. Kubelet TLS was verified, so no `--kubelet-insecure-tls` exception exists |
| Karpenter on Kubernetes 1.37 | Controller Running on a managed node, EC2NodeClass Ready 12 s after apply, no AccessDenied or queue error in its log |
| Node scale-up (test) | Five test pods (400m / 256Mi) in a `scaling-test` namespace on a tainted on-demand `t4g.small` NodePool (limit 4 CPU). NodeClaims +1 s, EC2 launched +3 s, nodes Ready +31 to 33 s, pods Running +32 to 43 s: two nodes, four pods on one and one on the other |
| Consolidation (test) | Test deployment scaled to 0; Karpenter terminated both EC2 instances (18:22:39 and 18:23:04 UTC) and both were confirmed `terminated` |
| HPA (test) | A CPU-burner deployment with an HPA (target 50%, 1 to 3) scaled from 1 to 3 replicas at 200% utilisation and needed one extra test node. The HPA first showed `<unknown>` for about 70 s while Metrics Server scraped the new pod |
| Cleanup of the test | Test namespace and NodePool deleted; no Karpenter-tagged EC2 instance remained; the five managed nodes stayed Ready throughout |
| Budget | `petclinic-dev-monthly`, 100 USD, ACTUAL alerts at 50%, 80% and 100% by email, filtered on the `Environment` tag (tag activated 2 December 2026, 19:25:46 UTC) |

**Not enabled:** application autoscaling (dev keeps `autoscaling.enabled: false`),
the default NodePool and Spot. **Five managed nodes remain the baseline.** The
budget only sends notifications and does not stop spend; it excludes untagged cost
and spend before the tag was activated, and email delivery was not tested.
Observations: node memory was 66 to 104% of allocatable during the test (thin
headroom), and the install scripts first failed under `pipefail` and were fixed.
The results are terminal output recorded in the guide; no screenshots were taken.

#### Section 15 — Security audit and HIGH-001 remediation (2 December 2026)

Platform commits: `2a62af5` (baseline audit), `5e7ed95` (HIGH-001 fix) and
`02f6f0a` (re-audit). Reports: `docs/security/audit-before.md`,
`docs/security/HIGH-001-remediation.md` and `docs/security/audit-after.md`.

| Stage | Score |
| --- | --- |
| Baseline | Critical 0, **High 1**, Medium 6, Low 16 |
| After the fix | **Critical 0, High 0, Medium 6, Low 16** |

- **HIGH-001:** anyone on the internet could write data through the public API.
  Fix: ALB rules that allow one source /32 and return 403 for POST, PUT, PATCH and
  DELETE on `/api*`. Live test: from a pod outside the allowlist, writes returned
  403 and reads 200; from the allowed workstation a malformed, non-mutating POST reached the
  application (400). Encoded and normalised path variants were tried and no bypass
  was reproduced (this covers the variants tested, not every encoding).
- **This is a network restriction, not authentication.** Anyone behind the allowed
  address can still write, there is no per-user audit trail, the address can change
  and reads stay public.
- **Medium findings, still open (6):** public actuator metrics (MED-001), NetworkPolicy
  not enforced (MED-002), IMDS hop limit 2 (MED-003), three services using the RDS
  master account (MED-004), writable root filesystems (MED-005), and an unverified
  CI token scope (MED-006). Remediation was not started. 16 Low findings carry over.
- **Tools:** read-only `grep`, `git`, `terraform fmt`, `helm template`, `kubectl` and
  `aws describe` calls and HTTPS probes. Checkov, Trivy on IaC, tfsec, gitleaks and
  similar tools were not installed, so secret scanning was pattern-based.

#### Section 16 — Production readiness review (2 December 2026)

Platform commit: `e2447fe`. Report: `docs/production-readiness-review.md`. This
was a local configuration review: nothing was deployed, planned or changed, and
there was no AWS or cluster access. `helm template` rendered all eight prod
services successfully against fixture values.

| Question | Answer from the review |
| --- | --- |
| State separation | Separate keys `petclinic/dev/terraform.tfstate` and `petclinic/prod/terraform.tfstate`, same S3 bucket, DynamoDB lock table and account: separation, not full isolation |
| Replicas and HPA | Not uniform: config-server 2 fixed, discovery-server and admin-server 1 fixed, api-gateway HPA 2 to 6, customers, visits and vets HPA 2 to 4, genai HPA 1 to 3. CPU limit is 500m for every service |
| Argo CD prod sync | Manual sync only, from a moving `main`; every prod Application targets the cluster Argo CD runs in (the dev cluster), so a real prod cluster must be registered first |
| Deploy order | Documented as a hypothetical 11-step sequence with gates; not run |
| Reliability | Prod request-path services run 2 or more replicas with PodDisruptionBudgets, but RDS is single-AZ and discovery-server, admin-server and genai have no PDB |

**Prod is prepared and reviewed, not deployed.** The review lists ten blockers,
including no prod images or CI role, no registered prod cluster, no procedure to
create the prod database schema, dev-bound install scripts and ingress, and GenAI
needing a real key. Portfolio and interview documentation: commit `26c5db0`.

#### Screenshots A4-3 — Build and Application Deployment

Add a screenshot of your successful image build-and-push workflow and a screenshot showing the application deployment succeeded. For the reference workflow, show GitHub Actions and ArgoCD applications marked `Synced` and `Healthy`. If you chose different tools, show equivalent results and explain the choice in your architecture decisions.

Initial image preparation is complete: all eight application images were built locally using the platform helper and pushed to private ECR repositories as v1.0.0. The initial dev deployment was applied manually with kubectl; the Section 10 Helm changes were also run manually. GitHub Actions CI was added on 1 December 2026 (Section 11) and does not deploy. Argo CD was added on 1–2 December 2026 (Section 12); its `Synced` and `Healthy` view is below.

![Screenshot A4-3](screenshots/s5-app-images-build-push.png)

**Section 11 — GitHub Actions CI**

![Application run 46645429355, attempt 2: all eight image jobs and the tag update request succeeded](screenshots/s11-ci-build-success.png)
![Platform run 46648380293: update-tags succeeded and committed 7479428](screenshots/s11-platform-tag-update.png)

**Section 12 — Argo CD**

![Argo CD: all seven dev Applications Healthy and Synced](screenshots/s12-argocd-applications-healthy.png)

**Section 9 — initial Kustomize deployment (historical, before Helm adoption)**

![Config Server rollout](screenshots/s9-config-server-rollout.png)
![Config Server pinned commit through localhost](screenshots/s9-config-server-response.png)
![Discovery Server rollout](screenshots/s9-discovery-server-rollout.png)
![Customers rollout](screenshots/s9-customers-service-rollout.png)
![Customers endpoint and localhost owner count](screenshots/s9-customers-read-verification.png)
![Vets and Visits rollout](screenshots/s9-domain-services-rollout.png)
![Initial API Gateway rollout](screenshots/s9-api-gateway-rollout.png)
![API Gateway resources before the change](screenshots/s9-api-gateway-resources-before.png)
![API Gateway resource diff](screenshots/s9-api-gateway-resource-change.png)
![API Gateway rollout and Deployment resources after the change](screenshots/s9-api-gateway-resources-after.png)

**Section 10 — Helm migration and upgrade captures**

The following are screenshots of Claude Code summaries in my terminal, not raw
rendered manifests or raw `kubectl` or `helm` output.

*Migration stages (historical; each shows the state at that time)*

![Claude summary of the Admin Server Helm adoption](screenshots/s10-admin-helm-migration.png)

Historical: Admin Server reported as release revision 1, with the other six services not yet migrated.

![Claude summary of the Vets Helm adoption](screenshots/s10-vets-helm-migration.png)

Historical: Vets reported as revision 1, with preflight, rollout and about 80 seconds of public Vets read unavailability.

![Claude summary of the Visits Helm adoption](screenshots/s10-visits-helm-migration.png)

Historical: Visits reported as revision 1, with health, database TLS and Eureka checks and about 95 seconds of route unavailability.

![Claude summary of the Customers Helm adoption](screenshots/s10-customers-helm-migration.png)

Historical: Customers reported as revision 1, with a temporary cordon later verified removed and about 90 seconds of route unavailability.

![Claude summary of the Discovery Server Helm adoption](screenshots/s10-discovery-helm-migration.png)

Historical: Discovery reported as revision 1 with five Eureka entries up, a delayed uncordon and an incomplete interruption measurement.

![Claude summary after the Config Server Helm adoption](screenshots/s10-config-server-helm-migration.png)

Historical, captured before API Gateway migrated: records the Config Server comparison gate failing as written, script exit code 4 and no measured outage.

![Claude summary of the API Gateway Helm adoption](screenshots/s10-api-gateway-helm-migration.png)

Historical, revision 1 while acceptance was pending: reports all seven deployed services Helm-managed and a 95–97 second upper-bound outage window.

*Annotation validation and upgrade preparation (before revision 2)*

![Claude summary of annotation validation and the revision 2 preflight](screenshots/s10-pod-annotations-diff.png)

Reports 161 passed and 0 failed, and a preflight in which the scrape annotation was the sole change. It is a summary of validation and preflight checks, not a diff.

![Claude summary of node capacity and the proposed Gateway upgrade](screenshots/s10-gateway-annotations-render.png)

Shows the per-node memory gate and the proposed upgrade plan. It does not show rendered annotations.

*Results after revision 2*

![Claude summary of live checks after the Gateway upgrade](screenshots/s10-gateway-pod-annotations.png)

Reports the live results: the new pod, the annotation on the Deployment template and pod, healthy ALB target, public reads and no annotation on Customers.

![Claude summary of the API Gateway release history](screenshots/s10-gateway-helm-history.png)

Reports revision 1 superseded and revision 2 deployed, both on chart version 0.1.0.

---

#### Screenshot A4-4 — Kubernetes Pod Status

Run:

```bash
kubectl get pods -n <application-namespace>
```

Replace `<application-namespace>` with your application’s namespace.

Add a screenshot showing the application pods in the `Running` state, with all containers ready in the `READY` column. Explain any pods that are not running or ready.

**Current observation (3 December 2026; the capture itself carries no timestamp):**

![Seven services Running and Ready in petclinic-dev, observed 3 December 2026](screenshots/a4-current-application-pods.png)

`kubectl get pods -n petclinic-dev` shows all seven pods `1/1 Running` with 0
restarts: admin-server (29h), api-gateway (17h), config-server (34h),
customers-service (17h), discovery-server (33h), vets-service (17h) and
visits-service (17h). The capture does not show image tags; Section 12 deployed
image `347f2d7`. All seven deployed services are Ready. The eighth service,
GenAI, is intentionally not deployed (no OpenAI credential was supplied).

**Historical Section 9 capture (before the Helm adoptions; these pods were later replaced):**

![Seven services Running and Ready in petclinic-dev, Section 9](screenshots/s9-seven-services-running.png)

All seven deployed pods were 1/1 Running with zero restarts at that time. In the
revision 2 checks on 27 November, the new API Gateway pod was Ready with zero
restarts and the other six pods were unchanged and Ready.

### Startup Dependencies

Briefly explain:

1. How the application services receive their configuration.
Config Server serves the pinned commit of the Spring configuration repository.
Environment settings come from ConfigMaps: Kustomize-generated in Section 9,
then one `{service}-config` ConfigMap per Helm release (Section 10). Under the
current Argo CD management, each service's ConfigMap is rendered from the Helm
chart and values in Git. A `checksum/config` pod annotation means that a
change to this data, once Argo CD syncs it, rolls the pod.
Database services read credentials from petclinic-db-credentials through
secretKeyRef.

2. How services discover and connect to one another.
Client services register with Eureka at discovery-server:8761, and the API
Gateway uses it to find backends. Config Server and Discovery Server do not
register themselves.

3. How your deployment checks that services are ready to receive traffic.
Init containers wait for dependencies. Config Server readiness requests
`/application/default`; the other services use `/actuator/health/readiness`.
The ALB health check uses `/actuator/health`.

---

## Task A5 — Application Verification in the Cloud

### Goal

Verify that Spring Petclinic works correctly through your individual cloud deployment.

### Application URL

**Application URL:** https://petclinic-dev.godlonlabs.com.ng (all checks below were made before cleanup; the application has been offline since 3 December 2026, see A8)

Complete the following checks using this deployment.

### Evidence

#### Screenshot A5-1 — Application Homepage

Open your application URL and add a screenshot showing the Spring Petclinic homepage, with the URL visible in the browser.

**Public HTTPS checks:** HTTP returned a 301 redirect to HTTPS, and the HTTPS
homepage returned 200. The certificate CN matches
petclinic-dev.godlonlabs.com.ng, the issuer is Amazon RSA 2048 S20, and it
expires on 11 June 2027, 19:44:43 UTC. The browser and localhost captures below
predate the Section 10 Helm migration.

![Public HTTPS homepage](screenshots/s7-public-https-homepage.png)
![Certificate viewed in the browser](screenshots/s7-acm-certificate.png)
![HTTP redirect and HTTPS status](screenshots/s7-https-verification.png)

Pre-hardening evidence, captured before the TLS policy update:

![Pre-hardening evidence: TLS 1.2 handshake and certificate details](screenshots/s7-tls-handshake.png)

**Localhost check (port-forward, not public):**

![Homepage through localhost](screenshots/s9-petclinic-homepage-portforward.png)

---

#### Screenshot A5-2 — Owners List

Navigate to **Find Owners** and search without entering a name. Add a screenshot showing the returned owners list.

Browser checks A5-2 to A5-5 were made on 3 December 2026, the date of the demonstration visit. **Find Owners** with an empty last-name field returned the owners list at `https://petclinic-dev.godlonlabs.com.ng/owners` (the URL is visible). Ten owners are visible, from George Franklin to Carlos Estaban; the Pets column is partly covered by the chat widget.

![Owners list from the public HTTPS deployment](screenshots/a5-owners-list.png)

Earlier non-browser evidence (HTTP reads): the public HTTPS owners read returned 200, including after API Gateway revision 2 with unchanged content.

![Earlier public API read summary](screenshots/s7-alb-tls-policy-verification.png)

---

#### Screenshot A5-3 — Pet Details and Visit History

Open an owner’s details. Add a screenshot showing their pets and visit history.

Owner details for George Franklin (`/owners/details/1`) show the owner's information and his pet Leo (cat, born 2000 Sep 07). The first capture is from before the test visit: the Visit Date table has its header and no visit rows, and its right side is partly covered by the chat widget. The second capture is the same page after the visit in A5-4 was added, with the visit listed in Leo's history.

![Owner details and pet Leo before the test visit](screenshots/a5-pet-visit-history.png)
![Owner details and Leo's visit history after the visit was added](screenshots/a5-new-visit.png)

---

#### Screenshot A5-4 — Add a Visit

Add a visit for a pet using demonstration data. Submit it, then capture a screenshot showing the new visit in the pet’s visit history.

**Demonstration visit (3 December 2026):** a visit was added for the pet Leo (owner George Franklin) with the visit date 2026 Dec 03 and the description "DMI final-project verification — Godwin Obi". After submission, the pet's visit history listed it.

![New visit shown in Leo's visit history](screenshots/a5-new-visit.png)

This is the first successful write through the public deployment. It is distinct from the earlier non-mutating malformed POST probes in Section 15 (HIGH-001), which reached the application and returned 400 without creating data. The write succeeded, which is consistent with the HIGH-001 rule that allows writes only from my configured source address; the source address of this request was not separately recorded. No deletion of this demonstration visit is recorded.

---

#### Screenshot A5-5 — Veterinarians List

Open the **Veterinarians** page. Add a screenshot showing the veterinarians and their specialties.

The Veterinarians page at `https://petclinic-dev.godlonlabs.com.ng/vets` lists six veterinarians with their specialties: James Carter (none), Helen Leary (radiology), Linda Douglas (dentistry, surgery), Rafael Ortega (surgery), Henry Stevens (radiology) and Sharon Jenkins (none).

![Veterinarians and their specialties](screenshots/a5-veterinarians.png)

Earlier non-browser evidence: the public HTTPS vets read returned 200 (see the Section 7 summary under A5-2), including after API Gateway revision 2 with unchanged content.

### Functional Test Summary

Briefly state whether all five checks passed. If any check failed, describe the issue and its current status.

All five checks passed through the public HTTPS deployment. The homepage was captured earlier, before the Section 10 Helm migration; owners, pet details, adding a visit and veterinarians were checked in the browser on 3 December 2026. The demonstration visit (Leo, dated 2026 Dec 03, labelled "DMI final-project verification — Godwin Obi") appeared in the pet's history. GenAI is outside these checks: it is not deployed, and its route returns 503.

---

## Task A6 — Observability Verification

### Goal

Verify service registration, application health, metrics, dashboards, and request traces for your individual cloud deployment.

### Evidence

Use the tools listed below, or the equivalent tools selected for your architecture. If you used an alternative, name it and provide evidence of the same check. Explain the change in your architecture decisions.

#### Screenshot A6-1 — Eureka Service Registration

Open the Eureka dashboard. Take a screenshot showing the registered application services.

![Eureka dashboard through a localhost port-forward](screenshots/s9-eureka-registration.png)

**List the registered services. If an expected service is missing, explain why.**

Checked through a localhost port-forward. The screenshot shows ADMIN-SERVER,
API-GATEWAY, CUSTOMERS-SERVICE and VETS-SERVICE as UP. The platform deployment
record also lists VISITS-SERVICE as UP; it is below the visible area of the
screenshot. GenAI is not deployed. Config Server and Discovery Server do not
register by configuration.

This screenshot predates the Section 10 Helm migration. The revision 2 checks on
27 November recorded five Eureka clients UP, with the API Gateway entry pointing
to the new pod; no new dashboard screenshot was captured.

---

#### Screenshot A6-2 — Application Health

Open Spring Boot Admin. Take a screenshot showing the application services and their health status.

![Spring Boot Admin: all five registered applications UP](screenshots/a6-spring-boot-admin.png)

Captured through a localhost port-forward (`localhost:9090/applications`). Spring Boot Admin shows "all up" at Dec 3, 2026, 10:34:15 AM (as displayed), with 5 applications and 5 instances.

**Are the services healthy? Explain any service reporting a problem.**

Yes. In the screenshot all five registered applications are UP, with one instance each: ADMIN-SERVER, API-GATEWAY, CUSTOMERS-SERVICE, VETS-SERVICE and VISITS-SERVICE, and the overall status is "all up". No service reports a problem. Config Server and Discovery Server do not register themselves under the configured setup, and GenAI is not deployed, so their absence is expected rather than a fault.

---

#### Screenshot A6-3 — Prometheus Metrics

Generate application traffic by browsing owners, pet details, or veterinarians. Open Prometheus and run a query for an application request metric, such as `http_server_requests_seconds_count`, if available.

Take a screenshot showing the query and its result.

Query run in the Prometheus UI (through a localhost port-forward), Table view: `http_server_requests_seconds_count`. The result reports 40 series (load time 185 ms), with series for api-gateway, customers-service, vets-service and visits-service.

![Prometheus query http_server_requests_seconds_count and its result](screenshots/a6-prometheus-request-metrics.png)

`http_server_requests_seconds_count` is a cumulative counter of the HTTP requests each instrumented instance has handled since it started, labelled by `uri`, `method`, `status` and `outcome`; request rate is calculated from its change over time. In the visible rows, customers-service shows `uri="/owners"` = 21 and vets-service shows `uri="/vets"` = 22, which are small counts of user-facing requests, while the actuator endpoints show thousands (for example customers-service `/actuator/health` = 3379 and `/actuator/prometheus` = 4503), consistent with health checks and Prometheus's own scrapes calling them continuously. The visible rows all have `status="200"` and `outcome="SUCCESS"`; only part of the 40 series is visible, and no separate error query was run for this screenshot.

---

#### Screenshot A6-4 — Grafana Dashboard

Open a Grafana dashboard displaying metrics from your cloud deployment. Take a screenshot showing panels with data.

![Grafana Petclinic Overview with data from the dev services](screenshots/s13-grafana-metrics.png)

**Choose one panel and briefly explain what it shows about your application.**

"Targets up" shows 4 and "Targets down" shows 0: all four scraped services
(api-gateway, customers, visits and vets) answered Prometheus on the last scrape.
The request-rate and p95 panels show traffic only while I sent requests. The 5xx
panel shows "No data", which I do not treat as proof that there were no errors:
it may also mean that no 5xx series exists for the query. The only supporting
evidence is the Prometheus capture in A6-3, whose visible rows all have
`status="200"`, and I have not recorded a query that confirms zero 5xx
responses. The ERROR log panel is fed by Loki.

---

#### Screenshot A6-5 — Zipkin Request Trace

Perform an action in Spring Petclinic, such as searching for owners. Open Zipkin, find a trace from that activity, and open its details.

Take a screenshot showing the trace and the services involved.

**Opened trace (3 December 2026, start 12:13:06 browser time):** an owners search through the gateway, opened in Zipkin through a localhost port-forward.

![Opened Zipkin trace for GET /api/customer/owners across api-gateway and customers-service](screenshots/a6-zipkin-opened-trace.png)

**What is visible:** root `api-gateway: http get`, duration 42.805 ms, "Services 3", "Total Spans 26", trace ID `6b114ec28ea241f4ddd554d7a0ccb0e2`. The selected span's tags show `http.url` `/api/customer/owners`, method GET, status 200 and outcome SUCCESS. The span tree shows two `api-gateway: http get` spans (42.805 ms and 37.549 ms), then `customers-service: http get /owners` (34.619 ms) and `customers-service: connection` (33.069 ms), followed by alternating `petclinic: query` and `petclinic: result-set` spans of roughly 0.3 to 3 ms each, the database work. The header reports three services; the names visible in the span labels are api-gateway, customers-service and `petclinic` (the query and result-set spans). Only part of the 26 spans is visible in the capture.

So one request is traced from the gateway into customers-service and its database queries. Gateway time (42.8 ms in total) can be compared with the customers-service span (34.6 ms) and the individual queries.

Earlier find-a-trace result list (3 December 2026, filter `serviceName=api-gateway`, 15-minute lookback): ten single-span `api-gateway` traces, mostly actuator health and Prometheus requests. It shows Zipkin receiving gateway traces but not the gateway-to-backend hop, which the opened trace above shows.

![Zipkin find-a-trace results for api-gateway](screenshots/a6-zipkin-request-trace.png)

The Section 13 check through the Zipkin API found 60 of 60 `/api/` traces spanning api-gateway and one domain service (customers, visits or vets) with database spans.

---

## Task A7 — Troubleshooting and Validation

### Goal

Describe one issue you investigated during your individual project, how you resolved it, and how you verified the result.

### Issue and Resolution

Briefly answer the following:

1. **What went wrong?** Describe the problem and any error message you received.

   While enabling HTTP latency histograms, the configuration in commit a78539e used MANAGEMENT_METRICS_DISTRIBUTION_PERCENTILES_HISTOGRAM_HTTP_SERVER_REQUESTS=true. Spring Boot interpreted this as management.metrics.distribution.percentiles.histogram.http.server.requests, which expects a numeric array. API Gateway, Customers, Visits and Vets failed during startup for approximately 20 minutes. The retained Loki logs show the binding failure to double[].

2. **How did you investigate it?** Explain which logs, Kubernetes events, or command outputs you checked and what you found.

   With Claude Code’s assistance, I reviewed the failed-startup logs and the shared configuration change. The four affected services received the new histogram setting, while Config Server, Discovery Server and Admin Server did not. Comparing the variable with Spring Boot’s property-binding convention identified the incorrectly inserted underscore. I later captured the original error from Loki for A7-1.

3. **What caused the problem, and how did you fix it?**

   The variable used PERCENTILES_HISTOGRAM, which maps to percentiles.histogram rather than percentiles-histogram. Commit c1689af corrected it to MANAGEMENT_METRICS_DISTRIBUTION_PERCENTILESHISTOGRAM_HTTP_SERVER_REQUESTS. Argo CD reconciled the change, the services recovered, and histogram bucket metrics became available.

4. **How did Claude Code help?** Explain its role and how you reviewed its recommendations. If you solved this issue without Claude Code, state that.

   Claude Code generated the original setting and helped diagnose and correct it. The offline checks passed but did not start an application with the new setting, so they missed the runtime binding failure. I reviewed the correction and verified recovery using the recorded rollout checks and post-fix monitoring. The lesson was to test a new runtime setting on one service before rolling it out more widely.

### Evidence

#### Screenshot A7-1 — Problem or Investigation

Grafana Explore with the Loki data source, using a `percentiles` line filter on the `petclinic-dev` namespace over the last 24 hours: 64 log lines from the failed starts on 2 December 2026. The visible lines (timestamps 2026-12-02 15:46:26 to 15:52:00, in Grafana's displayed time zone) read `Property: management.metrics.distribution.percentiles.histogram.http.server.requests`, followed by `Failed to bind properties under 'management.metrics.distribution.percentiles.histogram.http.server.requests' to double[]`. This is the original failure as it was logged; no incident was recreated for this evidence.

![Loki logs showing the histogram property binding error](screenshots/a7-histogram-binding-error.png)

The error shows that the environment variable was bound to `percentiles.histogram`, a numeric array, which is the cause described above. The original ECR scanner screenshot is kept below as supplementary evidence.

---

#### Screenshot A7-2 — Verification After the Fix

After commit `c1689af` the Grafana overview shows all four scraped services up and none down. The Argo CD capture below is historical Section 12 evidence, taken before the Section 13 incident; it is not evidence of recovery.

![Grafana overview after the fix: 4 targets up, 0 down](screenshots/s13-grafana-metrics.png)
![Historical (Section 12, before the incident): Argo CD with all seven dev Applications Healthy and Synced](screenshots/s12-argocd-applications-healthy.png)

**Briefly explain how this result confirms the fix worked.**

The post-fix Grafana capture shows all four application scrape targets UP and none DOWN. The Section 13 record also confirms that Argo CD applied c1689af, all seven services recovered, and histogram bucket series appeared. The earlier Section 12 Argo screenshot is historical context, not proof of recovery from this later incident.

---

#### Supplementary Evidence — Earlier issue: ECR scanner and an unsupported test image

1. **What went wrong?** Describe the problem and any error message you received.

   The hello-world image pushed successfully, but ECR scanning failed with UnsupportedImageError: The operating system and/or package manager are not supported.

2. **How did you investigate it?** Explain which logs, Kubernetes events, or command outputs you checked and what you found.

   I queried aws ecr describe-image-scan-findings and checked the status and description. The result was FAILED with no severity counts, so it did not establish that the image had no vulnerabilities.

3. **What caused the problem, and how did you fix it?**

   The test image was unsupported by the scanner. I pushed Ubuntu 24.04 ARM64 under a separate test tag to demonstrate scanning with a supported image.

4. **How did Claude Code help?** Explain its role and how you reviewed its recommendations. If you solved this issue without Claude Code, state that.

   I completed this investigation using AWS CLI with ChatGPT guidance. Claude Code supported the broader ECR implementation and build preparation.

**Screenshot — investigation**

Add a screenshot showing the error or the logs, events, or command output you used to investigate it.

![Screenshot A7-1](screenshots/s5-ecr-hello-world-scan-unsupported.png)

---

**Screenshot — verification after the fix**

Add a screenshot showing that the issue was resolved—for example, a successful pipeline run, application functionality restored, or Kubernetes pods running with all containers ready.

![Successful Ubuntu test-image scan](screenshots/s5-ecr-scan-results.png)


**Briefly explain how this result confirms the fix worked.**

The replacement test image scan completed successfully with 3 HIGH,
12 MEDIUM and 6 LOW findings. This confirmed scanning worked for that
image; it did not resolve the vulnerabilities or make hello-world
supported.

#### Supplementary Evidence — ESO Duplicate STS Audience

- **Problem:** AWS STS rejected the ESO web identity token with
  `InvalidIdentityToken` because it carried a duplicated audience.
- **Confirmed cause:** The ClusterSecretStore set
  `serviceAccountRef.audiences`. ESO v2.15.0 appends that setting to its
  default audience, `sts.amazonaws.com`, producing a two-audience token.
- **Fix:** Claude Code confirmed the behavior in ESO v2.15.0, removed the redundant audiences setting and applied the corrected store. I verified synchronization and ran the comparison script; both keys returned MATCH.
- **Verification:** The ClusterSecretStore became Ready and Valid, the
  database ExternalSecret reached SecretSynced, and both database keys
  matched Secrets Manager.

![ESO synchronization after the fix](screenshots/s8-eso-secret-synced.png)

---

If you did not encounter an issue, describe one validation check you performed, what you investigated, and what the result confirmed. Include screenshots of the check and its result.

---

## Task A8 — Cleanup and Cost Control

### Goal

Remove the cloud resources created for your individual project and check for any remaining resources that could incur charges.

### Cleanup

Capture all required deployment screenshots before removing resources.

**What commands or automation did you use to remove your resources?**

Cleanup was run on 3 December 2026 following `docs/cleanup-guide.md` in the platform repository (commit `0b61d90`), scoped to the Petclinic dev resources in `eu-central-1`. Each Terraform destroy was a saved plan that I reviewed before applying. The commands below are the ones actually executed, in order (variables as defined in the guide):

```bash
# 1. CI frozen in the GitHub UI: build-push.yml (application fork) and update-image-tags.yml (platform repo) disabled
# 2. Remove the DNS alias while the ALB still exists (saved plan: 0 add, 0 change, 1 destroy)
terraform -chdir="$TF" plan -destroy -target='module.dns.aws_route53_record.alias[0]' -out="$WORK/alias-destroy.plan"
terraform -chdir="$TF" apply "$WORK/alias-destroy.plan"
# 3. Stop GitOps: the seven named Applications only
kubectl --context "$CTX" -n argocd delete application admin-server-dev api-gateway-dev config-server-dev \
  customers-service-dev discovery-server-dev vets-service-dev visits-service-dev
# 4. Ingress (the controller removes the ALB), then the workload namespace
kubectl --context "$CTX" -n petclinic-dev delete ingress api-gateway
kubectl --context "$CTX" delete namespace petclinic-dev
# 5. Monitoring volumes, by exact name
kubectl --context "$CTX" -n monitoring scale statefulset/prometheus statefulset/loki --replicas=0
kubectl --context "$CTX" -n monitoring scale deployment/grafana --replicas=0
kubectl --context "$CTX" -n monitoring delete pvc data-prometheus-0 data-loki-0 grafana-data
kubectl --context "$CTX" delete -k k8s/base/observability/overlays/dev     # partly failed (see below)
kubectl --context "$CTX" delete namespace monitoring tracing
# 6. Karpenter
helm --kube-context "$CTX" uninstall karpenter -n kube-system
helm --kube-context "$CTX" uninstall karpenter-crd -n kube-system
# 7. ECR: the eight petclinic-dev repositories emptied with aws ecr batch-delete-image (loop in the guide, P7)
# 8. Hosted zone kept: state backup, then only the zone removed from Terraform state
terraform -chdir="$TF" state pull > "$WORK/dev-state-before-zone-rm.json"
terraform -chdir="$TF" state rm 'module.dns.aws_route53_zone.this[0]'
# 9. Final destroy (saved plan: 0 add, 0 change, 100 destroy)
terraform -chdir="$TF" plan -destroy -var alb_name="" -out="$WORK/destroy-dev.plan"
terraform -chdir="$TF" apply "$WORK/destroy-dev.plan"
# 10. CloudWatch log group
aws logs delete-log-group --region eu-central-1 --log-group-name /aws/eks/petclinic-dev/cluster
```

**Deviations from the plan, recorded honestly:**

* The first ECR emptying attempt stopped on `ImageReferencedByManifestList` (child manifests deleted in the same batch as their manifest list). I re-ran it with a loop that tolerates only that error, requires progress on every pass and aborts on any other failure; all eight repositories then verified empty.
* `kubectl delete -k` on the observability overlay partly failed (generated ConfigMap names no longer matched, then an API timeout). I deleted the `monitoring` and `tracing` namespaces instead (`tracing` had already gone). The three EBS volumes were already confirmed deleted.
* `kubectl delete ec2nodeclass default` timed out and was not completed. It is an in-cluster object only (no AWS resource) and was removed with the cluster.
* The hosted zone was deliberately kept, so it was removed from Terraform state first. Terraform no longer manages it; it can be re-adopted with `terraform import 'module.dns.aws_route53_zone.this[0]' Z03432181S8PFM8SXH62Z`.
* The RDS instance was deleted without a final snapshot, as decided; the demonstration data is gone. The Petclinic budget and the project log group were also deleted by decision.

### Evidence

#### Screenshot A8-1 — Cleanup Result

Add a screenshot showing successful cleanup—for example, completed `terraform destroy` output or a successful cleanup pipeline run.

**DNS alias removed (3 December 2026, step 2):** `Apply complete! Resources: 0 added, 0 changed, 1 destroyed.` The output lists the retained hosted zone (`dns_zone_id`) and its nameservers.

![Alias-only destroy: 0 added, 0 changed, 1 destroyed](screenshots/a8-dns-alias-cleanup.png)

**Final destroy (step 9):** `Apply complete! Resources: 0 added, 0 changed, 100 destroyed.` The capture shows the EKS cluster `petclinic-dev` and VPC `vpc-06afdb30b2f31491f` being destroyed.

![Final destroy: 0 added, 0 changed, 100 destroyed](screenshots/a8-cleanup-result.png)

---

#### Screenshot A8-2 — Remaining Resources

Check the AWS or Azure portal for any remaining project resources, including:

- Kubernetes clusters and worker nodes, such as EKS or AKS.

- Load balancers.

- Disks, volumes, and snapshots.

- NAT gateways, if created, and allocated public IP addresses.

- Databases, container registries, and any other resources created for your project.

Add screenshots showing the results of your checks.

Verified on 3 December 2026 at 16:39 UTC by the project verifier, run once, with the exact resource IDs recorded before deletion. A resource counts as gone only when AWS returns that service's specific not-found error or a successful call returns nothing; access-denied, timeout and other errors would be reported as unverified. Result: **29 confirmed gone, 0 present, 0 unverified; exit status 0.** (An earlier run of a looser version of the script gave the same results but its exit status was not recorded, so it is not relied on.)

```text
Petclinic dev cleanup: verification of recorded resources
2026-12-03 16:39:32 UTC | account 171452894258 | eu-central-1
--- Terraform dev state
state entries                                      GONE (0 remaining)
--- Removed resources (by recorded ID)
EKS cluster petclinic-dev                          GONE
VPC vpc-06afdb30b2f31491f                          GONE
Security group sg-0ed9cac09f3c14613                GONE
Security group sg-017dffb7cd448c47f                GONE
Security group sg-0279dd081b8c394f2                GONE
Security group sg-022d1c53d6393a9a2                GONE
Security group sg-09bca4c7b10d997df                GONE
EBS volume vol-086fcb469ff3cb964                   GONE
EBS volume vol-007804e74b31870e1                   GONE
EBS volume vol-0584fa2ee74b78bd7                   GONE
ALB petclinic-dev-alb                              GONE
Target group k8s-petclini-apigatew-bb20e56b25      GONE
RDS petclinic-dev-mysql                            GONE
ECR petclinic-dev/config-server                    GONE
ECR petclinic-dev/discovery-server                 GONE
ECR petclinic-dev/api-gateway                      GONE
ECR petclinic-dev/customers-service                GONE
ECR petclinic-dev/visits-service                   GONE
ECR petclinic-dev/vets-service                     GONE
ECR petclinic-dev/admin-server                     GONE
ECR petclinic-dev/genai-service                    GONE
SQS petclinic-dev-karpenter-interruption           GONE
Budget petclinic-dev-monthly                       GONE
Log groups /aws/eks/petclinic*                     GONE (none found)
Non-terminated EC2 tagged Project=petclinic        GONE (none found)
ACM cert petclinic-dev.godlonlabs.com.ng           GONE (none found)
IAM roles named *petclinic*                        GONE (none found)
IAM OIDC providers for petclinic (EKS/GitHub)      GONE (none found)
--- Retained
Secret petclinic/dev/rds-credentials               SCHEDULED DELETION (recovery window) DeletedDate=2026-12-03T15:56:36.977000+00:00
Secret petclinic/dev/openai-api-key                SCHEDULED DELETION (recovery window) DeletedDate=2026-12-03T15:56:37.388000+00:00
Route 53 zone Z03432181S8PFM8SXH62Z                RETAINED (godlonlabs.com.ng. False)
    record: godlonlabs.com.ng. NS
    record: godlonlabs.com.ng. SOA
    zone NS    : ns-1332.awsdns-38.org ns-1603.awsdns-08.co.uk ns-211.awsdns-26.com ns-615.awsdns-12.net
    public NS  : ns-1332.awsdns-38.org ns-1603.awsdns-08.co.uk ns-211.awsdns-26.com ns-615.awsdns-12.net
Registrar delegation                               UNCHANGED (public NS = zone NS)
State bucket (S3)                                  RETAINED
State object petclinic/dev/terraform.tfstate       RETAINED (7346 bytes)
Lock table petclinic-terraform-locks               RETAINED (ACTIVE)
--- Result: 29 confirmed gone | 0 present | 0 unverified
exit status: 0
```

![Verifier output: 29 confirmed gone, 0 present, 0 unverified, exit status 0; hosted zone, state backend and delegation retained](screenshots/a8-remaining-resources.png)

The Terraform state backend, the hosted zone and the public delegation were also checked and are retained, as listed below.

**Did any project resources remain?** If yes, list them, explain why they remain, whether they could incur charges, and when you will remove them. Otherwise, state that no project resources remain.

**Yes. These project-related resources remain, by decision:**

| Remaining | Why | Billable? |
|---|---|---|
| Route 53 hosted zone `Z03432181S8PFM8SXH62Z` (`godlonlabs.com.ng`; only the NS and SOA records remain) | Kept deliberately. It is no longer managed by Terraform. The registrar delegation is unchanged (public nameservers equal the zone's). | Yes, the hosted-zone charge. No removal date has been set. |
| Terraform state backend: S3 bucket, object `petclinic/dev/terraform.tfstate` (empty state, versioned) and DynamoDB table `petclinic-terraform-locks` | Kept deliberately, together with the unused prod state key | Yes, small storage and request charges |
| Secrets Manager secrets `petclinic/dev/rds-credentials` and `petclinic/dev/openai-api-key` | Marked for deletion on 3 December 2026 at 15:56 UTC. The normal 7-day recovery window was kept (no forced deletion). Permanent deletion is expected after about 10 December 2026 (computed from the window, not read from AWS). | Billing during the recovery window was not verified |
| GitHub repositories, the two disabled workflows (files intact), screenshots, blog and LinkedIn post | Evidence | Not AWS charges |

No cost totals are claimed. Removed, and no longer billing: the EKS cluster and nodes, RDS, the load balancer, the three monitoring volumes, the ECR repositories, the Karpenter queue, the VPC and its addressing, and the CloudWatch log group. The Petclinic budget was also deleted, so there are no longer spend alerts for this project. Unrelated resources in the account were not touched.

---

## Task A9 — Personal Reflection

### Goal

Reflect on your individual project, technical decisions, and experience using Claude Code.

### Reflection Questions

Answer each question briefly in your own words.

#### 1. What was the most challenging part of deploying your platform to your selected cloud platform, and how did you handle it?

The most challenging part was changing a live cluster with limited memory and startup dependencies. I checked capacity, reviewed saved infrastructure plans and migrated services in a controlled order. The histogram incident showed that successful manifest validation does not guarantee successful startup; after correcting it, I verified recovery and recorded the lesson.

#### 2. What belongs in your platform repository, and how is it different from the application repository?

My platform repository contains Terraform infrastructure, Kubernetes resources, Helm templates and values, Argo CD configuration, operational scripts, the image-tag update workflow and documentation. The application repository contains Spring Petclinic and its build configuration. I made no business-logic changes, but I added build-push.yml and updated the Spring Boot and Spring Cloud dependency versions in pom.xml to address the CI vulnerability findings. Those changes are disclosed rather than describing the application fork as unchanged.

#### 3. How did Claude Code help you, and which decisions did you make yourself?

Claude Code helped interpret requirements, generate platform code, investigate failures and document results. I controlled infrastructure approvals, reviewed plans and diffs, entered credentials privately and checked the outcomes. I also challenged incorrect output, including the conflicting Karpenter discovery-tag ownership and unsupported audit claims. AI assistance accelerated the work but did not remove my responsibility for reviewing it.

#### 4. How did you verify that the application worked beyond checking that the Kubernetes pods were running?

I tested the public HTTPS homepage, owners search, pet details, visit history and veterinarians, and created a labelled demonstration visit that appeared in the pet’s history. I checked service health in Spring Boot Admin, request metrics in Prometheus, dashboards and logs in Grafana, and distributed traces in Zipkin. Earlier checks also verified database TLS, service discovery, GitOps reconciliation and denial of public writes from a non-allowed source.

#### 5. How did you manage secrets, control network access, and provide configuration to the application?

I stored database credentials in AWS Secrets Manager and used External Secrets Operator with a restricted IRSA role to synchronise them into Kubernetes Secrets. Services consume those credentials through secretKeyRef, while Config Server and Helm-managed ConfigMaps provide configuration. Security groups restrict database access, the EKS public API is limited to my workstation address, and the ALB enforces HTTPS and a source-IP restriction on API writes. That restriction is not user authentication, and unenforced NetworkPolicy remains a documented finding.

#### 6. What would you improve before using this platform for a real production workload, and why?

Before production use, I would add user authentication, restrict public management endpoints, enforce network policies and replace the shared RDS master account with service-specific database users. I would also improve database availability, workload placement, resource sizing and recovery testing. The production review documents the remaining deployment prerequisites; the current environment is a development learning platform, not a completed production deployment.

---

## Task A10 — LinkedIn Post — Individual Cloud Deployment

### Goal

Publish a separate LinkedIn post sharing your individual cloud deployment, what you learned, and how you used Claude Code.

### Post Requirements

Write the post in your own words. Suggested length: **150–300 words**.

Include:

- What you personally built and deployed to AWS or Azure using Kubernetes.
- The main tools used and any architecture decision you want to highlight.
- How you used Claude Code and verified its work.
- A challenge you resolved or a technical lesson you learned.
- A screenshot of your working application.
- Your platform architecture diagram.
- Your individual platform repository link and application URL.
- Tags for Pravin Mishra and your co-mentors.

If you removed the cloud resources after verification, mention that the deployment was cleaned up.

Include these hashtags and add **#AWS** or **#Azure** for your selected cloud platform:

**#DMIByPravinMishra #DevOps #AgenticAI**

### Required Credit Note

Add the following at the end of your post. Replace `YOUR-GITHUB-USERNAME` with your GitHub username and tag Pravin Mishra using LinkedIn’s tagging feature.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/GodLoN.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-linkedin&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

#### LinkedIn Post URL

Paste your published LinkedIn post URL here:

`https://www.linkedin.com/posts/godwin-obi-008a12177_i-built-an-aws-kubernetes-platform-for-spring-ugcPost-7534216985941942272--cad/?utm_source=share&utm_medium=member_desktop&rcm=ACoAACn5hogBVyHnSR92cyBf5EzFBZEMSepEVPM`

---

#### Screenshot A10-1 — Published LinkedIn Post

Add a screenshot showing your published caption, project image, and required credit note. Use additional screenshots if the full post does not fit in one image.

![Published LinkedIn post (updated 3 December 2026): caption, hashtags, credit note and attached images](screenshots/a10-linkedin-post.png)
![Architecture diagram image](screenshots/project-architecture.png)

The first capture shows the updated public post page, opened without signing in: the caption, the platform and application short links, a thank-you line to Pravin Mishra and the co-mentors, the hashtags #DMIByPravinMishra, #DevOps, #AgenticAI and #AWS, the `P.S.` credit note with the graded-progress and DMI links, and the Cohort 4 waiting-list line. Two attached images are visible at the bottom: the application's owner page showing the demonstration visit (2026 Dec 03), and a dark architecture diagram. Both are cropped at the bottom edge of the capture. `project-architecture.png` is the full rendering of the architecture diagram; the capture does not establish that it is byte-identical to the image attached to the post.

**Evidence limits:** Pravin Mishra and the co-mentors appear as plain text in the capture, so LinkedIn tagging is not evidenced. The graded-progress link is a LinkedIn short link (`lnkd.in`) whose target was not resolved.

---

## Task A11 — Blog — Individual Cloud Deployment

### Goal

Publish a technical walkthrough explaining your individual cloud deployment, architecture decisions, and experience using Claude Code.

### Blog Requirements

Write the blog in your own words. Suggested length: **700–1,200 words**.

Include:

- An overview of Spring Petclinic and the purpose of your platform repository.
- Your AWS or Azure architecture diagram and the prerequisites for deployment.
- Any significant architecture changes, why you made them, and their trade-offs.
- Infrastructure provisioning and Kubernetes deployment steps, with relevant commands and configuration examples.
- How you used Claude Code, reviewed its recommendations, and verified the results.
- Screenshots of the working application, functionality checks, and monitoring results.
- A challenge you resolved and what you learned.
- How you cleaned up cloud resources and checked for remaining costs.
- Your individual platform repository link and application URL, if publicly accessible.

### Required Credit Note

Add the following at the end of your blog. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/GodLoN.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-blog&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

**Blog platform:** Dev Community.

**Blog title:** Building a Spring Petclinic Platform on AWS EKS with Terraform, GitOps and Claude Code.

#### Published Blog URL

Paste your published blog URL here:

`https://dev.to/godwin_obi_3258c746ef5735/building-a-spring-petclinic-platform-on-aws-eks-with-terraform-gitops-and-claude-code-514c`

Ensure that the published blog and its images can be viewed by the submission reviewer.

**Published article check (3 December 2026, read from the public dev.to API):** the article is publicly readable (published 2026-12-03 10:21 UTC), is about 950 words, and carries the required credit note. It contains four inline images, all of which load (HTTP 200): Platform Repository, Grafana, Loki and Zipkin.

---

## Submission Instructions

- Complete Tasks A1–A11.

- Submit one completed Markdown document per student through the assignment submission GitHub repository, following the cohort folder and filename instructions.

- Include all requested screenshots, answers, architecture diagrams, repository links, presentation slides, and presentation recording.

- Include **LinkedIn post URL and blog URL** for the individual project.

- **Presentation and recording:** Presentation slides and recording were waived by my mentor, as confirmed by me.

  <!-- When both URLs below are supplied, replace the waiver sentence above with these links. -->

  - **Presentation slides URL:** _to be added_ (repository copy: `presentation/petclinic-final-presentation.pptx`; speaker script: `presentation/speaker-script.md`)

  - **Presentation recording URL:** _to be added_

- Add the required credit note. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

- Store screenshots in an accessible evidence folder and use working image links.

- Review all screenshots, logs, and files for credentials and sensitive information before submitting.

## Completion Checklist

### Part A — Individual Project

- [x] My individual platform repository, cloud region, deployment date, cloud services, and application URL are recorded.

- [x] My architecture diagram, repository structure screenshot, and architecture decisions or no-change statement are included.

- [x] Claude Code evidence shows my own workflow, review, and verification.

- [x] Cloud provisioning, application deployment, and Kubernetes pod status screenshots are included.

- [x] Homepage, owners, pet details, visit history, newly added visit, and veterinarians checks are complete.

- [x] Service discovery, application health, metrics, dashboard, and tracing evidence and explanations are included.

- [x] Troubleshooting or validation evidence is included.

- [x] Cleanup evidence and any remaining resources are documented.

- [x] All personal reflection questions are answered.

- [x] My individual-project LinkedIn post is published, with its URL and screenshot included.

- [x] My individual-project blog is published and linked.

### Document Quality

- [ ] No application business logic was modified; platform changes are in the platform repositories. The application-fork changes (`build-push.yml` and the `pom.xml` dependency versions) are disclosed in Section 11 and A9. A mentor decision on whether they are acceptable is not recorded.

- [ ] All response placeholders have been replaced.

- [ ] Screenshots are readable, labelled, and accessible.

- [ ] Repository links, presentation links, published posts, and images are accessible to reviewers. *(Presentation and recording URLs are not yet recorded; a mentor waiver is recorded in Submission Instructions as confirmed by me.)*

- [ ] Both LinkedIn posts and both blogs include the required credit note. *(Template wording, unresolved: this document covers Part A only, with one post and one blog, and no mentor clarification is recorded.)*

- [ ] My GitHub username is correctly inserted in each graded-progress URL. *(Verified in the document and the published blog; the LinkedIn graded-progress link is a short link whose target was not resolved.)*

- [ ] No credentials, secrets, or sensitive information are exposed.

- [ ] I have completed the submission requirements and explained significant architecture decisions or changes.

## Student Declaration

I confirm that this submission accurately represents my individual deployment. I have documented my use of Claude Code, reviewed its outputs, and can explain the platform configuration, technical decisions, and verification evidence submitted.

**Full name:** Godwin Obi 

**Date:** 3 December 2026

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
