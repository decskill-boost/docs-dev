---
sidebar_position: 2
slug: /security/environments-and-change-management
title: Environments and Change Management
description: Separating environments, configuration, and getting changes safely into production
---

# Environments and Change Management

Production must be protected from mistakes made while developing and testing, and every change that reaches it must be reviewed, tested, approved and traceable.

## Environments

A typical project has these environments. Small projects MAY merge development and test. Production is always separate.

| Environment | Purpose | Data | Who deploys | Access |
|-------------|---------|------|-------------|--------|
| **Local** | Individual development | Synthetic only | Developer | Developer |
| **Development** | Integration of ongoing work | Synthetic | Pipeline, on merge | Project team |
| **Test / QA** | Functional and security testing | Synthetic or anonymised | Pipeline | Project team, testers |
| **Staging / pre-production** | Final validation, mirrors production | Anonymised; production data only if approved | Pipeline, with approval | Restricted |
| **Production** | Live service | Real data | Pipeline, with approval | Strictly limited, temporary elevation |

```mermaid
flowchart LR
    subgraph NP["Non-production"]
        direction LR
        L["Local"] --> DEV["Development"]
        DEV --> QA["Test / QA"]
        QA --> STG["Staging"]
    end
    subgraph P["Production"]
        PRD["Production"]
    end
    STG -->|"same artefact,<br/>approved release"| PRD
    style P stroke-width:3px
```

### Separation rules

- Production runs in **separate accounts, subscriptions or projects** from non-production, with separate networks and separate credentials.
- Non-production systems MUST NOT connect to production databases, queues or APIs.
- The **same artefact** (image, package) moves through the environments. Production is never built from a developer's machine.
- Developers do not have standing write access to production ([Access Management](./access-management#privileged-access)).
- Debug modes, test accounts, sample data and development tools are disabled or absent in production.
- Each environment's configuration and secrets are separate ([Secrets Management](./secrets-management)).
- Production data is not copied to non-production environments, unless anonymised or approved ([Data Protection](./data-protection#test-data)).

## Configuration and infrastructure

- Infrastructure is defined **as code** (Terraform, Bicep, ARM, CloudFormation, Helm, Kubernetes manifests), versioned and reviewed like application code.
- Manual changes to production infrastructure are not allowed, except in an [emergency](#emergency-changes). An emergency change is added to the code afterwards.
- Start from **hardened baselines**: provider security recommendations, CIS Benchmarks, minimal images. Close ports and remove services the system does not use.
- Network access follows deny by default: private endpoints for databases and storage, security groups or firewall rules limited to what is needed, a web application firewall (WAF) in front of internet-facing applications where available.
- Configuration drift SHOULD be detected, for example with a scheduled `terraform plan` or the cloud provider's policy tools.

### Containers and Kubernetes

- Build images from **official, minimal base images**, pinned to a version or digest, and rebuild them regularly to pick up patches ([Dependencies and Vulnerabilities](./dependencies-and-vulnerabilities#keeping-the-supply-chain-safe)).
- Use **multi-stage builds** so compilers, package managers and source code do not end up in the runtime image.
- Containers run as a **non-root user**, with a read-only root filesystem where possible, and without extra Linux capabilities.
- Never bake secrets into images or pass them as build arguments. Inject them at runtime from the secret manager.
- Images come only from **trusted registries** (the organisation's or the client's), and are scanned before deployment.
- In Kubernetes, set **resource requests and limits**, **network policies** that deny traffic by default, and a restrictive **security context**. Privileged containers, host networking and host path mounts are not allowed without an exception.
- Use separate namespaces per environment or application, with RBAC limited to what each team and pipeline needs.

```dockerfile
# Build stage: has the SDK and the source code
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

# Runtime stage: only what is needed to run
FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build --chown=node:node /app/dist ./dist
COPY --from=build --chown=node:node /app/node_modules ./node_modules
USER node
EXPOSE 8080
CMD ["node", "dist/server.js"]
```

```yaml
# Kubernetes deployment: container security settings
spec:
  template:
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          image: registry.example.com/project/api@sha256:<digest>
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests: { cpu: "100m", memory: "128Mi" }
            limits: { memory: "256Mi" }
```

## Change management

Every change to production, whether code, configuration, infrastructure or database, goes through this flow:

```mermaid
flowchart TD
    T["Ticket<br/>reason for the change"] --> PR["Pull request<br/>review + required checks"]
    PR --> M["Merge to main"]
    M --> B["Pipeline builds<br/>one artefact"]
    B --> NP["Deploy to test / staging<br/>automated + acceptance tests"]
    NP --> A{"Production approval<br/>by authorised person"}
    A -->|"rejected"| T
    A -->|"approved"| D["Deploy to production<br/>with rollback plan"]
    D --> V{"Post-deployment<br/>checks OK?"}
    V -->|"yes"| C["Close ticket<br/>release notes"]
    V -->|"no"| R["Roll back<br/>and analyse"]
```

### Rules

- Every change has a **reason** (a ticket), a **review** (pull request), a **test** (pipeline and test environments) and an **approval** before production.
- The production approval is given by an **authorised person who is not the author** of the change: the Tech Lead, a designated approver, or the client's change process. Use protected environments with required reviewers in the pipeline.
- When the client has a change advisory board (CAB) or change calendar, follow it and record the change reference.
- Every production release has a **rollback plan**: previous artefact, database migration rollback or forward fix, and feature flags.
- Releases include **release notes** listing the changes, so anyone can see what changed and when.
- After deployment, run **post-deployment checks**: health checks, smoke tests, error rates.

### Traceability

The record of a change is the combination of:

| Question | Evidence |
|----------|----------|
| Why was it changed? | Ticket |
| What changed? | Pull request and commits |
| Who reviewed it? | Pull request approvals |
| Was it tested? | Pipeline runs and test results |
| Who approved it for production? | Environment approval or client change record |
| When was it deployed? | Deployment history in the pipeline |

Keep tickets, pull requests and pipeline runs linked so this trail can be followed in both directions.

### Database changes

- Schema changes are versioned **migrations** in the repository (EF Core migrations, Flyway, Liquibase, Prisma, Alembic), reviewed like code.
- Destructive migrations (dropping columns or tables, data rewrites) are reviewed by the Tech Lead and preceded by a verified backup.
- Ad-hoc data fixes in production are scripted, reviewed, approved and logged like any other change.

### Emergency changes

When production is down or under attack, a change may need to go faster:

1. The change still goes through a pull request and the pipeline. The review MAY be done by the approver in real time.
2. The Tech Lead, or the client's on-call authority, approves it and records the reason.
3. Within **2 working days**, the change is fully reviewed, documented and, if it was made manually, added to code.
4. If the emergency came from an incident, the change is part of the [post-incident review](./incident-reporting#after-an-incident).

## How we check

- Pipeline deployment history and environment approvals show who approved each production release.
- Infrastructure code and its pull requests show every infrastructure change.
- Emergency changes have a ticket with the reason and the follow-up review.
