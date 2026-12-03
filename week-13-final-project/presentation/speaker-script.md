# Speaker script: Spring Petclinic platform on AWS EKS

Target length: about 6 minutes (6 slides, roughly 800 words at a steady pace). Slide file: `petclinic-final-presentation.pptx`. Every figure below comes from the submission document (`../assignment-01-final-project.md`); the live application has been offline since 3 December 2026.

## Slide 1: Overview (about 50 seconds)

Hello, I'm Godwin Obi. This is my final project for the DevOps Micro Internship: a platform for Spring Petclinic Microservices on AWS, built in my own platform repository, GodLoN/petclinic-platform.

The scope was deliberate. In the dev environment, in eu-central-1, I deployed seven of the eight services: config server, discovery server, API gateway, customers, visits, vets and admin server. GenAI was intentionally not deployed, because I did not supply an OpenAI credential. Production was prepared and reviewed as configuration only; it was never deployed. And the project has been cleaned up, so the application is now offline. I'll show the evidence from when it was running.

## Slide 2: Architecture (about 60 seconds)

Everything is Terraform, with remote state in S3 and DynamoDB locking, and every change applied from a reviewed, saved plan.

Traffic comes in over HTTPS. Route 53 resolves the hostname to an Application Load Balancer, which terminates TLS with an ACM certificate and forwards to the API gateway. The services run on an EKS cluster with ARM64 managed nodes, with five nodes as the baseline. The database services talk to a single-AZ RDS MySQL instance, and the credentials come from AWS Secrets Manager through the External Secrets Operator, so no secret lives in Git. Images are stored in ECR, eight ARM64 images in total.

## Slide 3: CI and GitOps (about 70 seconds)

CI and CD are separate. A push to the application fork runs a GitHub Actions workflow that tests, builds ARM64 images and gates on Trivy for critical findings. It authenticates to AWS with OIDC, so there are no long-lived keys, and pushes images tagged with the commit SHA. It then sends a repository dispatch to the platform repository, where a second workflow commits the new tag into the Helm values.

Argo CD does the deployment. Dev auto-syncs with prune and self-heal. GitHub Actions never runs kubectl apply. One Helm chart serves all services. Production Applications exist as manifests with manual sync, but they were never applied.

Two disclosures. I added the build workflow and a Spring Boot and Spring Cloud dependency version update to the application fork. I did not change business logic, and I have not recorded a mentor decision on those changes.

## Slide 4: Application and observability evidence (about 70 seconds)

Before cleanup I verified the application through the public HTTPS address: the home page, owners list, pet details, visit history, adding a new visit, and the veterinarians page.

For observability, Eureka showed the registered services up, Spring Boot Admin showed application health, and Prometheus showed request metrics. Grafana and Loki covered dashboards and logs, and Zipkin showed an end-to-end request trace across services. Config server and discovery server do not register themselves by configuration, so five applications appear in Eureka.

## Slide 5: Incident, security and scaling (about 90 seconds)

Three lessons. First, an incident. While enabling latency histograms, a generated environment variable was bound by Spring Boot to the wrong property. The API gateway, customers, visits and vets services failed at startup for about twenty minutes. I traced it with Claude Code, corrected the variable name, and Argo CD rolled the fix out. The offline checks had passed but never started an application with the setting. The lesson: test a new runtime setting on one service first.

Second, security. My audit found one High issue: the application has no authentication, so anyone could write through the public API. I added load balancer rules that return 403 for write methods unless the request comes from my one allowed address. That is a network control, not authentication. The re-audit shows no Critical or High findings, but six Medium and sixteen Low findings remain open.

Third, scaling. I proved node autoscaling with Karpenter in an isolated, bounded test: two test nodes became Ready in about thirty seconds, and a test HPA scaled from one to three replicas. The test resources were removed. Application autoscaling was not enabled for the real services.

## Slide 6: Cleanup and what remains (about 70 seconds)

I cleaned up on 3 December following a written guide. I stopped CI first, removed the DNS record while the load balancer still existed, deleted the Argo CD applications, ingress and monitoring volumes, emptied the image repositories, and then applied a saved destroy plan: 100 resources destroyed. The database was deleted without a snapshot, as a deliberate choice.

I then verified every recorded resource ID: 29 confirmed gone, none present, none unverified.

What remains, by decision: the Route 53 hosted zone, which Terraform no longer manages, with its delegation unchanged; the Terraform state bucket and lock table; two secrets in their seven-day recovery window; and the repositories and evidence. I have not claimed any cost totals. Thank you.
