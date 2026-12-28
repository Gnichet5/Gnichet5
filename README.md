# Guilherme Peniche

Systems Analyst and Computer Science graduate based in Bahia, Brazil. I build and support institutional applications, automate operational processes in Python, and work with PostgreSQL, Laravel and Vue.js. I am transitioning into Cloud Engineering, DevOps and Site Reliability Engineering with a focus on AWS.

[Professional Portfolio](https://portfolio-guilherme-peniche.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/guilhermepeniche/)

## Featured Projects

### 1. ReleaseDiff

Python library and CLI for comparing releases across Git repositories. It detects partial rollbacks and divergent histories, and flags incomplete evidence from shallow clones. It produces terminal, Markdown and JSON reports and has no third-party Python runtime dependencies. GitHub Actions runs automated tests on Windows and Linux.

[Repository](https://github.com/Gnichet5/releaseDiff) · [Interactive Demo](https://gnichet5.github.io/releaseDiff/) · [Latest Release](https://github.com/Gnichet5/releaseDiff/releases/latest) · [CI/CD Pipeline](https://github.com/Gnichet5/releaseDiff/actions/workflows/ci.yml)

### 2. [DevOps Observability & SRE Lab](https://github.com/Gnichet5/devops-observability-lab)

Personal lab with two Spring Boot services and correlated metrics, logs and distributed traces. In a controlled Game Day, the first alert fired after 41 seconds. Recovery was validated after 185 seconds with 326 requests, zero failures and p95 latency of 13.6 ms. [Incident report](https://github.com/Gnichet5/devops-observability-lab/blob/main/docs/incidents/INC-LAB-001.md)

### 3. Terraform DevSecOps CI/CD & Keyless OIDC Lab

Modular Terraform (`>= 1.10`) AWS lab using dual-role GitHub Actions OIDC federation (read-only `plan` role restricted to `*.tflock` state locks vs. environment-gated `apply` role), FinOps VPC with a zero-cost S3 Gateway Endpoint, and SSM/IMDSv2/encrypted `gp3` compute. Validated with Terraform v1.10.5 (`hashicorp/aws v5.100.0`) in Docker and GitHub Actions alongside a zero-dependency Python Policy-as-Code scanner (`POL-001..POL-011`, 13 unit/mutation tests).

[Repository](https://github.com/Gnichet5/terraform-cicd-oidc-lab) · [Validation Evidence](https://github.com/Gnichet5/terraform-cicd-oidc-lab/blob/main/evidence/terraform-validation.txt) · [CI/CD Pipeline](https://github.com/Gnichet5/terraform-cicd-oidc-lab/actions/workflows/terraform-cicd.yml)

### 4. [AWS CloudFormation IaC Lab](https://github.com/Gnichet5/aws-cloudformation-iac-lab)

Reconstructed templates from an AWS exercise that evolved a VPC stack into an EC2 web server using a CloudFormation Change Set. Includes IAM, security groups and teardown instructions.

### 5. [Deployment & Rollback Lab](https://github.com/Gnichet5/deployment-rollback-lab)

Local experiment on application rollback and data compatibility across three versions. Separates read and write capabilities with feature flags to demonstrate a staged migration.

### 6. [AWS EC2 & Networking Lab](https://github.com/Gnichet5/aws-ec2-networking-lab)

AWS lab covering VPC routing, security groups, EC2 web server troubleshooting and administrative access through Systems Manager Session Manager.

### 7. [Credit Card Fraud Detection](https://github.com/Gnichet5/Produto-TCC)

Undergraduate thesis on detecting fraud in imbalanced datasets. The prototype connects a LightGBM model to a FastAPI backend and a React interface for file uploads.

### 8. [Award-winning AI Research — XI SIINTEC](https://github.com/Gnichet5/SIINTEC)

Our award-winning XI SIINTEC research compared training strategies for deep reinforcement learning agents in a simulated industrial temperature-control environment. This conference paper is separate from my undergraduate fraud detection thesis.

## Certifications & Education

- AWS Certified Cloud Practitioner
- Bachelor's degree in Computer Science, UNIJORGE
- Cloud computing training, Escola da Nuvem

I use AI tools to assist implementation and documentation in personal projects. Each lab explicitly records how its results were validated (local experiments, Terraform CLI validation or automated CI runs) without overstating production scope.
