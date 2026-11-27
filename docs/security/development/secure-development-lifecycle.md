---
sidebar_position: 1
slug: /security/secure-development-lifecycle
title: Secure Development Lifecycle
description: Security activities in every phase, from project kickoff to decommissioning
---

# Secure Development Lifecycle

Security work is spread across the whole life of a project. Each phase has a few security activities that are cheap when done at the right time and expensive when skipped. This page lists them. The detailed rules are in the linked guidelines.

```mermaid
flowchart TB
    subgraph PLAN["Plan"]
        direction LR
        K["1. Kickoff<br/>requirements, data,<br/>responsibilities"] --> R["2. Requirements<br/>security acceptance<br/>criteria"] --> D["3. Design<br/>threat model,<br/>architecture review"]
    end
    subgraph BUILD["Build"]
        direction LR
        I["4. Implementation<br/>secure coding,<br/>secrets, dependencies"] --> V["5. Review<br/>pull request with<br/>security checklist"] --> T["6. Testing<br/>automated scans,<br/>security tests"]
    end
    subgraph RUN["Ship and run"]
        direction LR
        L["7. Release<br/>release checklist,<br/>approval, rollback"] --> O["8. Operation<br/>monitoring, patching,<br/>incidents"] --> X["9. Decommission<br/>access, secrets,<br/>data deletion"]
    end
    PLAN --> BUILD --> RUN
```

The cycle repeats: every new feature or significant change in operation goes back to requirements and design.

## 1. Project kickoff

Before the first line of code:

- Identify the **engagement model** and agree the [shared responsibility matrix](./tech-lead-responsibilities#shared-responsibility-matrix) with the client.
- Collect the client's **security requirements**, policies and contractual clauses.
- Identify the **data** the system will handle and classify it ([Data Protection](./data-protection)). Flag personal data early: it changes the design.
- Define the **environments** and who can access each one ([Environments and Change Management](./environments-and-change-management)).
- Create the repository with the required protections ([Source Code and Repositories](./source-code-and-repositories)).
- Create the **project security record** and plan security work in the backlog.

Use the [project kickoff checklist](./checklists#project-kickoff).

## 2. Requirements

Security requirements are written and tracked like any other requirement: as user stories or acceptance criteria that can be tested.

Every feature that touches one of these areas SHOULD have explicit security acceptance criteria:

| Area | Example acceptance criteria |
|------|-----------------------------|
| Authentication | "Users sign in through the client's identity provider with MFA. Sessions expire after 30 minutes of inactivity." |
| Authorisation | "A user can only see invoices of their own company. Attempting to open another company's invoice returns 404 and is logged." |
| Input | "Uploaded files are limited to PDF and PNG, up to 10 MB, and are scanned before processing." |
| Data protection | "Tax numbers are masked in the UI and never written to logs." |
| Audit | "Changes to user roles record who made the change, when, and the old and new values." |
| Availability | "The public search endpoint is rate-limited per IP address." |

Also write **abuse cases** for sensitive features: "As an attacker, I try to reuse a password reset link", "As a logged-in user, I change the ID in the URL to see someone else's data". They become test cases.

The [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/) is a good catalogue of requirements to pick from. Level 1 is a reasonable baseline for most systems. Level 2 applies to systems that handle sensitive or personal data.

## 3. Design

### Architecture review

A design with security impact is reviewed by a second senior engineer before implementation. A review is required for:

- a new system or a new component exposed to the internet;
- a new integration with an external system;
- a new type of data, especially personal or confidential data;
- changes to authentication, authorisation, encryption or session handling;
- changes to network exposure or trust boundaries.

Record the decision as an architecture decision record (ADR) in the repository.

### Threat modelling

A threat model answers four questions: *What are we building? What can go wrong? What are we doing about it? Did we do a good job?*

Keep it lightweight: a diagram with trust boundaries and a table of threats is enough. Use **STRIDE** to look for threats at every point where data crosses a boundary:

| Threat | Question to ask | Typical mitigation |
|--------|-----------------|--------------------|
| **S**poofing | Can someone pretend to be another user or service? | Strong authentication, mutual TLS, managed identities |
| **T**ampering | Can someone change data in transit or at rest? | TLS, integrity checks, restricted write access |
| **R**epudiation | Can someone deny they did something? | Audit logs with user, time and action |
| **I**nformation disclosure | Can data leak to someone who should not see it? | Authorisation checks, encryption, data minimisation |
| **D**enial of service | Can someone make it unavailable? | Rate limits, timeouts, quotas, autoscaling |
| **E**levation of privilege | Can someone gain more rights than they should? | Server-side authorisation, least privilege, input validation |

Example of a simple threat model diagram, with trust boundaries as dashed boxes:

```mermaid
flowchart LR
    U(["User<br/>browser"])
    subgraph Internet["Trust boundary: Internet"]
        U
    end
    subgraph DMZ["Trust boundary: Public edge"]
        G["API gateway / WAF<br/>TLS, rate limiting"]
    end
    subgraph App["Trust boundary: Application network"]
        A["Application API<br/>authentication,<br/>authorisation"]
        DB[("Database<br/>encrypted at rest")]
        KV["Secret manager"]
    end
    IDP["Identity provider<br/>MFA"]
    EXT["External partner API"]
    U -- "HTTPS + token" --> G
    U -- "sign in" --> IDP
    G --> A
    A -- "private endpoint" --> DB
    A -- "managed identity" --> KV
    A -- "HTTPS, allow-listed" --> EXT
    style Internet stroke-dasharray: 5 5
    style DMZ stroke-dasharray: 5 5
    style App stroke-dasharray: 5 5
```

A threat model is required for new systems and SHOULD be updated whenever one of the architecture review triggers above happens. Store it in the project security record. Use the [threat model template](/docs/security/templates#threat-model).

### Secure design principles

- **Use the platform** – authenticate through an identity provider (Microsoft Entra ID, Keycloak, Amazon Cognito, the client's IdP). Do not build your own login, password storage or token handling.
- **Minimise exposure** – expose only what must be public. Databases, caches, queues and admin interfaces stay on private networks.
- **Use identities, not keys** – services authenticate with managed identities or workload identity federation instead of stored passwords.
- **Encrypt everywhere** – TLS for all traffic, including internal; encryption at rest for databases, storage and backups.
- **Separate duties** – administrative functions are separated from user functions, with their own permissions and audit trail.
- **Fail safely** – when something goes wrong, the system denies access rather than granting it ([Secure Coding](./secure-coding#error-handling-and-exceptional-conditions)).
- **Plan for logging** – decide early which events must be audited ([Logging and Monitoring](./logging-and-monitoring)).

## 4. Implementation

- Follow [Secure Coding](./secure-coding).
- Keep secrets out of code ([Secrets Management](./secrets-management)).
- Choose and update dependencies carefully ([Dependencies and Vulnerabilities](./dependencies-and-vulnerabilities)).
- Use only approved tools, including AI assistants ([Third Parties, Cloud and AI Tools](./third-parties-cloud-and-ai-tools)).

## 5. Code review

- Every change reaches the main branch through a pull request reviewed by at least one person other than the author.
- Reviewers use the [pull request checklist](./checklists#pull-request).
- Changes to authentication, authorisation, cryptography, pipelines or infrastructure SHOULD be reviewed by a code owner of that area.

## 6. Testing

- Automated security checks run on every pull request ([Security Testing](./security-testing)).
- Abuse cases and authorisation rules are covered by automated tests.
- Security acceptance criteria are verified before a feature is considered done.

## 7. Release

- The [release checklist](./checklists#release) is completed for every production release.
- No open critical or high vulnerability is released without an approved exception.
- Every release has a rollback plan.
- Production changes follow [change management](./environments-and-change-management#change-management).

## 8. Operation and maintenance

- Security events are logged and monitored ([Logging and Monitoring](./logging-and-monitoring)).
- Vulnerabilities are fixed within the agreed timelines ([Dependencies and Vulnerabilities](./dependencies-and-vulnerabilities#fix-timelines)).
- Backups and recovery are confirmed with their owner ([Operations and Resilience](./operations-and-resilience)).
- Incidents are reported and handled ([Reporting Incidents and Vulnerabilities](./incident-reporting)).

## 9. Decommissioning

When a system or engagement ends:

- remove all access of team members, service accounts and pipelines;
- revoke or hand over, and then rotate, every secret, key and certificate;
- return or delete code, data and backups as the contract requires, and record the confirmation;
- archive the repositories and delete local copies.

## Definition of Done – security

A user story is done only when:

- [ ] security acceptance criteria are met and tested;
- [ ] the code was reviewed using the pull request checklist;
- [ ] the quality gate passed, with no new critical or high findings from static analysis, dependency or secret scanning;
- [ ] no secrets, personal data or debug code were added;
- [ ] new security-relevant events are logged;
- [ ] documentation (threat model, ADRs, runbooks) is updated if the change affects them.
