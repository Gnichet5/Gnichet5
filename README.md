# Guilherme Peniche

Systems Analyst and Computer Science graduate based in Bahia, Brazil. I build and support institutional applications, automate operational processes in Python, and work with PostgreSQL, Laravel and Vue.js. I am transitioning into Cloud Engineering, DevOps and Site Reliability Engineering with a focus on AWS.

[Professional Portfolio](https://portfolio-guilherme-peniche.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/guilhermepeniche/)

## Featured Projects

### 1. ReleaseDiff (`v0.3.0`)

Python library and CLI for comparing releases across Git repositories (`releasediff snapshot` & `releasediff compare`). It generates v1 manifests from local checkouts, detects partial rollbacks and divergent histories, flags exited commits touching database migrations, enforces CI/CD policy gates (`--fail-on rollback|diverged|migration`), and writes GitHub Actions step summaries with zero third-party runtime dependencies. GitHub Actions runs 167 automated tests across Windows and Linux (Python 3.11 & 3.14).

[Repository](https://github.com/Gnichet5/releaseDiff) · [Interactive Demo](https://gnichet5.github.io/releaseDiff/) · [Latest Release](https://github.com/Gnichet5/releaseDiff/releases/latest) · [CI/CD Pipeline](https://github.com/Gnichet5/releaseDiff/actions/workflows/ci.yml)

### 2. DevOps Observability & SRE Lab

Personal lab with two Spring Boot services and correlated metrics, logs and distributed traces. In a controlled Game Day, the first alert fired after 41 seconds. Recovery was validated after 185 seconds with 326 requests, zero failures and p95 latency of 13.6 ms. CI validates Docker Compose, `promtool` rules/tests, `amtool`, Grafana JSON dashboards and Java 21 service tests.

[Repository](https://github.com/Gnichet5/devops-observability-lab) · [Incident Report](https://github.com/Gnichet5/devops-observability-lab/blob/main/docs/incidents/INC-LAB-001.md) · [CI/CD Pipeline](https://github.com/Gnichet5/devops-observability-lab/actions/workflows/ci.yml)

### 3. Terraform DevSecOps CI/CD & Keyless OIDC Lab

Modular Terraform (`>= 1.10`) AWS lab using dual-role GitHub Actions OIDC federation (read-only `plan` role restricted to `*.tflock` state locks vs. environment-gated `apply` role), FinOps VPC with a zero-cost S3 Gateway Endpoint, and SSM/IMDSv2/encrypted `gp3` compute. Validated with Terraform v1.10.5 (`hashicorp/aws v5.100.0`) in Docker and GitHub Actions alongside a zero-dependency Python Policy-as-Code scanner (`POL-001..POL-011`, 13 unit/mutation tests).

[Repository](https://github.com/Gnichet5/terraform-cicd-oidc-lab) · [Validation Evidence](https://github.com/Gnichet5/terraform-cicd-oidc-lab/blob/main/evidence/terraform-validation.txt) · [CI/CD Pipeline](https://github.com/Gnichet5/terraform-cicd-oidc-lab/actions/workflows/terraform-cicd.yml)

### 4. Kubernetes Zero-Downtime Rollout, Safe Rollback & DevSecOps Lab

Kubernetes v1.31 + Kustomize v5 lab (`base`, `staging`, `production`) packaging a zero-dependency HTTP/SQLite service (`v2` → safe `v1.1` rollback with feature flags and `SIGTERM` `/readyz` draining) under Pod Security Admission `restricted`, non-root read-only containers (`UID 10001`, `cap-drop ALL`), `preStop` delay, `PDB`, `HPA` and default-deny `NetworkPolicy`. Validated via Docker smoke testing, Kustomize v5.4.3 + Kubeconform v0.6.7 `-strict` (`27/27` rendered resources valid), and a Python Policy-as-Code scanner (`K8S-001..K8S-012`, 16 compatibility & mutation tests).

[Repository](https://github.com/Gnichet5/k8s-rollout-security-lab) · [Validation Evidence](https://github.com/Gnichet5/k8s-rollout-security-lab/blob/main/evidence/k8s-validation.txt) · [CI/CD Pipeline](https://github.com/Gnichet5/k8s-rollout-security-lab/actions/workflows/k8s-ci.yml)

### 5. [AWS CloudFormation IaC Lab](https://github.com/Gnichet5/aws-cloudformation-iac-lab)

Reconstructed templates from an AWS exercise that evolved a VPC stack into an EC2 web server using a CloudFormation Change Set. Includes IAM, security groups, teardown instructions and automated `cfn-lint` + `shellcheck` [CI](https://github.com/Gnichet5/aws-cloudformation-iac-lab/actions/workflows/ci.yml).

### 6. [Deployment & Rollback Lab](https://github.com/Gnichet5/deployment-rollback-lab)

Local experiment on application rollback and data compatibility across three versions. Separates read and write capabilities with feature flags to demonstrate a staged migration, backed by automated `pytest` and container smoke-test [CI](https://github.com/Gnichet5/deployment-rollback-lab/actions/workflows/ci.yml).

### 7. [AWS EC2 & Networking Lab](https://github.com/Gnichet5/aws-ec2-networking-lab)

AWS lab covering VPC routing, security groups, EC2 web server troubleshooting and administrative access through Systems Manager Session Manager, with automated ShellCheck, PowerShell AST and security hygiene [CI](https://github.com/Gnichet5/aws-ec2-networking-lab/actions/workflows/ci.yml).

### 8. [Credit Card Fraud Detection](https://github.com/Gnichet5/Produto-TCC)

Undergraduate thesis on detecting fraud in imbalanced datasets. The prototype connects a LightGBM model to a FastAPI backend and a React interface for file uploads.

### 9. [Award-winning AI Research — XI SIINTEC](https://github.com/Gnichet5/SIINTEC)

Our award-winning XI SIINTEC research compared training strategies for deep reinforcement learning agents in a simulated industrial temperature-control environment. This conference paper is separate from my undergraduate fraud detection thesis.

## Certifications & Education

- AWS Certified Cloud Practitioner
- Bachelor's degree in Computer Science, UNIJORGE
- Cloud computing training, Escola da Nuvem

I use AI tools to assist implementation and documentation in personal projects. Each lab explicitly records how its results were validated (local experiments, Terraform/Kubeconform CLI validation or automated CI runs) without overstating production scope.
