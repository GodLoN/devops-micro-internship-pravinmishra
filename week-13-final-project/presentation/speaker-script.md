# Speaker script: Spring Petclinic platform on AWS EKS

Target length: about 6 minutes (six slides, roughly 750 spoken words). Slide file: `petclinic-final-presentation.pptx`. Every figure comes from the submission document (`../assignment-01-final-project.md`). The deployment is described in the past tense because the application has been offline since cleanup on 3 December 2026.

## Slide 1: Project purpose and deployment scope (about 60 seconds)

Hello, I'm Godwin Obi. This is my final project for the DevOps Micro Internship: a platform for Spring Petclinic Microservices on AWS, built in my own repository, GodLoN/petclinic-platform.

It is important to separate what was built from what was deployed. All eight application images were built, scanned and pushed to ECR. Seven services were deployed to the dev environment in eu-central-1: config server, discovery server, API gateway, customers, visits, vets and admin server. The GenAI service was intentionally outside the completed deployment scope, because no OpenAI credential was supplied. Production was reviewed as configuration but never deployed. The dev deployment ran from late November until I cleaned it up on 3 December 2026, so the application is now offline, and what you will see is evidence captured while it was running.

## Slide 2: Implemented AWS architecture (about 55 seconds)

The architecture, as implemented in dev, was defined entirely in Terraform. Traffic came in over HTTPS: Route 53 resolved the hostname to an Application Load Balancer, which terminated TLS with an ACM certificate and forwarded to the API gateway. The services ran on an EKS cluster with ARM64 managed nodes, five nodes as the recorded baseline. The database services used a single-AZ RDS MySQL instance. Credentials came from AWS Secrets Manager through the External Secrets Operator, so no secret was stored in Git. Images lived in ECR.

## Slide 3: Terraform, GitHub Actions and Argo CD delivery (about 75 seconds)

Infrastructure changes went through Terraform with remote state in S3 and DynamoDB locking, and I applied reviewed, saved plans only.

For applications, CI and CD were separate. A push to the application fork ran a GitHub Actions workflow that tested, built ARM64 images and gated on Trivy for critical findings. It authenticated to AWS with OIDC, so there were no long-lived keys, and pushed images tagged with the commit SHA. A repository dispatch then triggered a platform workflow that committed the new tag into the Helm values. Argo CD did the deployment: dev auto-synced with prune and self-heal, and GitHub Actions never ran kubectl apply. Production Applications existed as manifests with manual sync but were never applied.

One disclosure: I added the build workflow and a Spring Boot and Spring Cloud dependency version update to the application fork. I did not change business logic, and I have not recorded a mentor decision on those changes.

## Slide 4: Application, monitoring and distributed-tracing evidence (about 65 seconds)

Before cleanup I verified the application through its public HTTPS address: home page, owners, pet details, visit history, adding a visit, and veterinarians. Eureka showed the registered applications up. Config server and discovery server do not register themselves by configuration, so five applications appeared. Spring Boot Admin showed health, Prometheus showed request metrics, Grafana and Loki covered dashboards and logs, and Zipkin showed a single request traced from the API gateway through the customers service to the database.

## Slide 5: Histogram incident, security remediation and lessons (about 90 seconds)

First, an incident. While enabling latency histograms, a generated environment variable was bound by Spring Boot to the wrong property. The API gateway, customers, visits and vets services failed at startup for about twenty minutes. With Claude Code I traced the binding error, corrected the variable name, and Argo CD rolled out the fix.

Second, security. My audit found one High issue: the application has no authentication, so anyone could write through the public API. I added load balancer rules that return 403 for write methods unless the request comes from one allowed address. That is a network control, not authentication. The re-audit showed no Critical or High findings, with six Medium and sixteen Low findings still open.

The lessons: test a new runtime setting on one service before rolling it out; offline checks do not prove an application starts; and a network restriction is not a substitute for authentication. I also ran a bounded Karpenter test that proved node scaling, with test nodes ready in about thirty seconds and a test HPA scaling from one to three replicas. Application autoscaling was never enabled for the real services.

## Slide 6: Verified cleanup and future production improvements (about 75 seconds)

On 3 December I cleaned up following a written guide: CI frozen, the DNS alias removed first, then the Argo CD applications, ingress and monitoring volumes, image repositories emptied, and a saved destroy plan applied, with 100 resources destroyed. The database was deleted without a snapshot, by decision. A verifier then checked the recorded resources: 29 confirmed gone, none present, none unverified.

By decision I retained the Route 53 hosted zone, which Terraform no longer manages, the Terraform state bucket and lock table, and two secrets in their seven-day recovery window. Retained resources may still incur charges, and I have not claimed any cost totals.

Production is not ready. The review listed ten blockers. Future improvements are real authentication, closing the six open Medium findings, a multi-AZ database, a registered production cluster with its own images and CI role, and a production database schema procedure. Thank you.
