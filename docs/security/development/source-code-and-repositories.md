---
sidebar_position: 3
slug: /security/source-code-and-repositories
title: Source Code and Repositories
description: Where code lives, who can access it, branch protection and pipelines
---

# Source Code and Repositories

Source code is one of our most valuable assets, and very often it belongs to a client. These rules protect it from leaks, unauthorised changes and loss. General Git conventions are in the [Git Guideline](/docs/category/git-guideline).

## Where code lives

- Code MUST be stored only in **organisation-managed repositories**: the Decskill organisation on GitHub, or the client's own platform (Azure DevOps, GitLab, Bitbucket, GitHub).
- Code MUST NOT be stored in personal accounts, personal cloud drives, public gists, paste sites or online formatters.
- Repositories are **private by default**. Making a repository public requires approval from the Tech Lead and the Security Officer (and the client's written permission for client code), after checking that it contains no secrets, client information or personal data in its full history.
- Forking a private repository into a personal account is not allowed.
- Client code is never reused in another client's project without the original client's written permission.

## Repository access

- Access is managed through teams or groups, following [Access Management](./access-management).
- MFA is mandatory for every account in the organisation.
- Outside collaborators are added only to the repositories they need, with an end date.
- Each repository has at least two and as few as possible administrators.
- Repository access is reviewed every 6 months, and whenever someone leaves the project.

## Branch protection

The main branch, and release branches where they exist, MUST be protected:

| Setting | Value |
|---------|-------|
| Direct pushes | Blocked, administrators included |
| Pull request required | Yes |
| Required approvals | At least 1, from someone other than the author |
| Approvals dismissed on new commits | Yes |
| Required status checks | Build, tests, static analysis, dependency and secret scanning |
| Conversations resolved before merge | Yes |
| Force pushes and branch deletion | Blocked |
| Code owners review | Required for paths listed in `CODEOWNERS` |

```mermaid
flowchart LR
    B["Feature branch"] --> PR["Pull request"]
    PR --> CI{"Required checks<br/>pass?"}
    CI -->|"fail"| FIX["Fix and push"]
    FIX --> PR
    CI -->|"pass"| REV{"Review by someone<br/>other than author"}
    REV -->|"changes requested"| FIX
    REV -->|"approved"| M["Merge to main"]
    M --> DEP["Pipeline deploys<br/>(see change management)"]
```

### CODEOWNERS

Use a `CODEOWNERS` file so that sensitive areas are always reviewed by the right people:

```text
# Pipelines and infrastructure
/.github/                @org/project-leads
/infra/                  @org/platform-team
/helm/                   @org/platform-team

# Security-sensitive code
/src/auth/               @org/project-leads
/src/**/security/        @org/project-leads
```

## Commits

- Commits are made with an identity linked to your organisation account. Do not commit as someone else.
- Signed commits (GPG, SSH or S/MIME) SHOULD be enabled. Projects MAY require them.
- Commit messages explain the change and reference the ticket, so every change can be traced to a reason.
- Never rewrite the history of shared branches, except to remove leaked data as part of an [incident](./incident-reporting).

## What must never be committed

- Secrets: passwords, API keys, tokens, private keys, certificates, connection strings ([Secrets Management](./secrets-management))
- `.env` files and local configuration with real values
- Personal data, production data, database dumps or exports
- Client documents that the code does not need
- Build outputs, binaries and dependencies directories (`node_modules`, `bin`, `obj`, `target`)

Every repository has a `.gitignore` that covers these files for its stack.

## Secret scanning

- **Secret scanning** and **push protection** MUST be enabled on every repository (GitHub secret scanning, GitLab secret detection, or an equivalent such as Gitleaks in the pipeline). On client platforms this is the client's tooling. If it is not available, raise it with the client and use the pre-commit hook below as a minimum.
- Developers SHOULD also run a pre-commit hook, so secrets are caught before they leave the laptop:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```

- A detected secret is treated as leaked, even if the commit was removed. Follow [What to do if a secret leaks](./secrets-management#what-to-do-if-a-secret-leaks).

## Pipelines (CI/CD)

Pipelines can deploy to production, so they are protected like production.

- Pipeline definitions are code. They live in the repository and are reviewed like any other change, by a code owner.
- Credentials are stored in the platform's secret store (GitHub Actions secrets and environments, Azure DevOps variable groups linked to Key Vault, GitLab protected variables), never in pipeline files.
- Prefer **OpenID Connect (OIDC) federation** to cloud providers over long-lived access keys.
- Pipeline tokens get the **minimum permissions**. For GitHub Actions, set `permissions` explicitly at workflow or job level.
- Pin third-party actions and tasks to a **full commit SHA** or an immutable version. Use only actions from trusted publishers.
- Pull requests from forks never get access to secrets.
- Production deployments use protected environments with required approvers ([Environments and Change Management](./environments-and-change-management)).
- Build agents and runners are kept up to date. Self-hosted runners are not used for public repositories.

```yaml
permissions:
  contents: read      # least privilege by default
  id-token: write     # only if OIDC federation is used

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      # Pinned to a full commit SHA, with the version as a comment
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
```

## Local copies and devices

- Clone repositories only on company-managed devices, or on devices that meet [Workstations and Remote Work](./workstations-and-remote-work).
- Delete local copies of a client's code when you leave the project.
- Do not copy code to USB drives, personal storage or unapproved online services.

## End of project

- Archive repositories that are no longer active, so they become read-only.
- Remove team members' and service accounts' access.
- Return or delete code as the contract requires, and record the confirmation in the project security record.

## How we check

- Branch protection and repository settings are visible in the repository platform and reviewed by the Tech Lead at project start and in each access review.
- Pull request history shows the review and the checks for every change.
- Secret scanning alerts are reviewed and closed with a reason.
