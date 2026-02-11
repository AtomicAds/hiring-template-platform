# Platform/DevOps Engineer Assignment

## Problem Statement

Design and implement **Infrastructure as Code** for deploying a microservices application with proper observability and CI/CD.

AtomicAds runs 12+ microservices on Kubernetes. We need infrastructure that is reproducible, observable, secure, and easy to deploy across environments.

---

## Requirements

### Core Deliverables

1. **Infrastructure as Code**
   - Define infrastructure using Terraform, Pulumi, or similar
   - Support multiple environments (dev, staging, prod)
   - Parameterized configuration (no hardcoded values)
   - Modular, reusable components

2. **Kubernetes Manifests**
   - Deploy a sample application (any simple HTTP server)
   - Include: Deployment, Service, ConfigMap, Secret, Ingress
   - Resource requests and limits
   - Health checks (liveness, readiness)
   - Environment-specific overlays (Kustomize or Helm)

3. **CI/CD Pipeline**
   - GitHub Actions workflow
   - Stages: Lint → Build → Test → Deploy
   - Environment promotion strategy
   - Rollback capability

4. **Observability (Configuration Only)**
   - Structured logging configuration
   - Health check endpoints
   - Prometheus metrics scraping config

---

## Tech Stack

| Requirement | Specification |
|-------------|---------------|
| IaC | Terraform, Pulumi, or CloudFormation |
| Containers | Docker |
| Orchestration | Kubernetes (Kustomize or Helm) |
| CI/CD | GitHub Actions |

---

## Sample Application

Use any simple application for deployment:
- Basic HTTP server returning JSON
- Public sample apps (nginx, httpbin, echo-server)
- Your own simple "hello world" service

**The focus is on infrastructure, not application code.**

---

## Expected Structure

```
your-submission/
├── terraform/           # or pulumi/, cloudformation/
│   ├── modules/
│   └── environments/
│       ├── dev/
│       ├── staging/
│       └── prod/
├── kubernetes/
│   ├── base/
│   └── overlays/
│       ├── dev/
│       ├── staging/
│       └── prod/
├── .github/
│   └── workflows/
├── docker/
│   └── Dockerfile
└── README.md
```

---

## Evaluation Criteria

| Criteria | Weight | What We Look For |
|----------|--------|------------------|
| IaC Quality | 25% | Modularity, reusability, no hardcoded values |
| Kubernetes Best Practices | 25% | Resource limits, probes, security context, labels |
| CI/CD Pipeline | 20% | Complete workflow, environment promotion |
| Security | 15% | Secrets handling, RBAC, no credentials in code |
| Documentation | 15% | Architecture overview, deployment guide |

---

## Submission Checklist

- [ ] IaC validates without errors
- [ ] Kubernetes manifests are valid YAML
- [ ] CI/CD pipeline is syntactically correct
- [ ] README with:
  - [ ] Architecture diagram (ASCII or image)
  - [ ] How to deploy to each environment
  - [ ] How to add a new service
  - [ ] Security considerations
- [ ] No secrets in code
- [ ] (Bonus) Working deployment to local cluster

---

## What We're Looking For

**Modularity**
- Reusable Terraform modules
- DRY Kubernetes manifests
- Clear separation of concerns

**Security**
- Secrets in proper secret stores
- Non-root containers
- Network policies (bonus)

**Best Practices**
- Resource requests AND limits
- Liveness AND readiness probes
- Consistent labeling scheme
- Proper RBAC

**Automation**
- Everything deployable via CI/CD
- No manual steps required

---

## What to Avoid

- Hardcoded secrets or credentials
- Single monolithic IaC file
- No environment separation
- Missing resource limits
- No health checks
- No documentation

---

## Bonus Points

- GitOps setup (ArgoCD or Flux)
- Sealed Secrets or External Secrets Operator
- Network policies
- Pod Disruption Budgets
- Service mesh configuration
- Monitoring stack configuration
- Cost optimization annotations
- Multi-cluster considerations

---

## Validation

You don't need to deploy to a real cloud. Demonstrate with:

```bash
# Terraform
terraform fmt -check
terraform validate
terraform plan

# Kubernetes
kubectl apply --dry-run=client -f kubernetes/
kustomize build kubernetes/overlays/dev | kubectl apply --dry-run=client -f -

# GitHub Actions
# Ensure workflow syntax is valid
```

Optional: Deploy to Minikube, Kind, or a free tier cloud account.

---

## Time Expectation

This assignment is designed to take **2-3 hours**.

Focus on structure and best practices over completeness.

---

Good luck! We're excited to see your approach.
