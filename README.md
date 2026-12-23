# Secure CI/CD Pipeline on AWS

**Cloud Security / DevSecOps Portfolio Project**

A security-focused CI/CD and deployment platform for a containerized Python API on AWS, designed to demonstrate how application code can move from a protected GitHub repository to a private Amazon ECS Fargate runtime through **identity federation, supply-chain security, least-privilege IAM, deployment governance, runtime monitoring, and auditable evidence**.

> **Portfolio status:** Complete and comprehensively validated in a NonProd AWS environment.  
> This project is intentionally presented as a security-engineering portfolio, not as a production or regulated healthcare service.

## What This Project Demonstrates

```text
Developer / Pull Request
        │
        ▼
Protected GitHub main branch
        │
        ├── Python tests
        ├── Container validation
        ├── Bandit SAST
        ├── pip-audit
        ├── Gitleaks
        ├── Checkov
        └── Trivy HIGH/CRITICAL gate
        │
        ▼
Hash-locked application dependencies
        │
        ▼
Trusted-main image publication
        │
        ▼
Immutable private Amazon ECR digest
        │
        ▼
GitHub Environment approval
        │
        ▼
GitHub OIDC
        │
        ▼
Management AWS broker role
        │
        ▼
Dedicated NonProd deployment role
        │
        ▼
Digest-pinned Amazon ECS Fargate deployment
        │
        ├── Private networking
        ├── Non-root container
        ├── Read-only filesystem
        ├── Least-privilege execution IAM
        ├── Deployment circuit breaker
        └── Automatic rollback controls
        │
        ▼
Sanitized deployment evidence + human alerting
```

## Security Engineering Highlights

| Area | Implemented Control |
|---|---|
| **Source governance** | Protected `main` branch with pull-request enforcement, seven required CI/Security checks, strict branch freshness, deletion protection, and force-push protection |
| **AWS authentication** | GitHub OIDC federation with no static AWS credentials in GitHub |
| **Cross-account security** | Separate Management and NonProd accounts with dedicated publication and deployment role chains |
| **Least privilege** | Publication authority separated from ECS deployment authority; scoped `iam:PassRole` and controlled ECS mutation |
| **Software supply chain** | Immutable GitHub Action SHAs, digest-pinned Docker base, SHA-256 hash-locked Python dependency graphs, immutable ECR image identity |
| **Vulnerability management** | Bandit, pip-audit, Checkov, Gitleaks, Trivy and Amazon Inspector with HIGH/CRITICAL fail-closed gates |
| **Container security** | Non-root `10001:10001`, read-only root filesystem, non-privileged execution, all Linux capabilities dropped |
| **Network security** | Private Fargate task, no public task IP, no NAT-based runtime internet path, VPC endpoints for required AWS services |
| **Deployment governance** | Protected GitHub `nonprod` Environment with human approval and administrator bypass disabled |
| **Rollback safety** | ECS deployment circuit breaker, automatic rollback observation, serving-revision verification and fail-closed ambiguous-state handling |
| **Audit evidence** | Canonical sanitized deployment manifest, SHA-256 checksum and 90-day GitHub evidence artifact design |
| **Monitoring & response** | CloudWatch + EventBridge → source-restricted SNS → confirmed human-owned alert destination and response runbook |

## Validation Evidence

The completed portfolio was validated with:

- **7/7 governed CI/Security checks passing**
- **303 Checkov controls passed, 0 failed**
- **30/30 external GitHub Actions pinned to immutable commit SHAs**
- **Production Python graph: 14/14 packages hash protected**
- **Development Python graph: 23/23 packages hash protected**
- **4/4 Terraform roots validated**
- **4/4 normal Terraform plans: NO CHANGES**
- **CloudWatch alerts: 4/4 validated**
- **EventBridge security/runtime rules: 2/2 validated**
- **Human SNS alert delivery: confirmed**
- **Complete Git-history secret scans: no leaks**
- **Runtime: 1 desired / 1 running / 0 pending, healthy target, no public task IP**

## Architecture

The solution separates trust and deployment authority across AWS accounts:

```text
GitHub Actions
     │
     │ OIDC
     ▼
Management AWS Account
     │
     ├── Publication Broker
     │          │
     │          ▼
     │    NonProd ECR Publisher
     │
     └── Deployment Broker
                │
                ▼
         NonProd ECS Deployer
                │
                ▼
       Private ECS Fargate Runtime
```

The deployment role cannot publish images, and the publication role cannot deploy ECS workloads.

This separation limits the blast radius of a compromised workflow or AWS role.

## Key Design Decisions

**No static CI credentials**  
GitHub authenticates to AWS through OIDC and short-lived role sessions.

**Immutable deployment identity**  
Application deployments use ECR `sha256` digests rather than `latest` or another mutable tag.

**Fail closed rather than fail open**  
Untrusted provenance, HIGH/CRITICAL vulnerabilities, unhealthy runtime state, ambiguous rollback state, or invalid deployment inputs stop the workflow.

**Deployment authority does not imply repository-write authority**  
The deployment workflow can produce sanitized evidence artifacts but cannot commit evidence back to the repository. Durable evidence must pass through the normal protected pull-request path.

**Human notification endpoints stay private**  
Terraform manages the SNS topic and routing controls, while the private human subscription is kept outside Terraform state and the public repository.

## Project Scope

This project is intentionally a **NonProd security-engineering portfolio environment**.

The architecture and control implementation are complete and validated. The first mutating ECS promotion and a deliberately induced live rollback exercise remain optional operational demonstrations rather than prerequisites for project completeness.

## What I Practiced

This project gave me practical experience designing and validating:

**AWS IAM · GitHub OIDC · Cross-account role chaining · Terraform · GitHub Actions · Docker · Amazon ECR · Amazon ECS Fargate · VPC security · Supply-chain security · DevSecOps · SAST/SCA/IaC scanning · Runtime monitoring · Incident/rollback analysis · Security evidence engineering**

## License

This project uses the **MIT + NO CLAUDE License (MITNC-1.0)** to support learning and reuse while reserving rights against the parties identified in Section 2. Eligible users may use, modify, and share the work, including for commercial purposes, subject to the license terms.

The exclusion applies to Anthropic, its affiliates, and the other parties and systems defined in Section 2, including covered Claude services. It covers activities such as scraping, model training, and evaluation. When redistributing the work, preserve the required notices and carry forward the exclusion.

See [LICENSE](LICENSE) for the full terms.
