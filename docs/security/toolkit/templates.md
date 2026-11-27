---
sidebar_position: 2
slug: /security/templates
title: Templates
description: Ready-to-copy templates for the project security record
---

# Templates

Copy these templates into the project's [security record](/docs/security/tech-lead-responsibilities#project-security-record), usually `docs/security/` in the project repository or the project wiki. Keep them short and current. A filled-in table is worth more than a long document nobody updates.

| Template | Used for | Guideline |
|----------|----------|-----------|
| [Security responsibilities](#security-responsibilities) | Who owns each security topic: Decskill, the client, or both | [Tech Lead Responsibilities](/docs/security/tech-lead-responsibilities) |
| [Data inventory](#data-inventory) | What data the system handles, and how it is classified | [Data Protection](/docs/security/data-protection) |
| [Asset inventory](#asset-inventory) | Repositories, environments, cloud accounts, domains and services | [Tech Lead Responsibilities](/docs/security/tech-lead-responsibilities#project-security-record) |
| [Threat model](#threat-model) | Threats and mitigations of a system or feature | [Secure Development Lifecycle](/docs/security/secure-development-lifecycle#threat-modelling) |
| [Exception request](#exception-request) | Approval to deviate from a MUST rule | [Security Overview](/docs/security/overview#exceptions) |
| [Access review record](#access-review-record) | Evidence of each periodic access review | [Access Management](/docs/security/access-management#access-reviews) |
| [Secret inventory](#secret-inventory) | Secrets, their owners and rotation dates (never the values) | [Secrets Management](/docs/security/secrets-management#ownership) |
| [Restore test record](#restore-test-record) | Evidence that backups can be restored | [Operations and Resilience](/docs/security/operations-and-resilience#restore-tests) |
| [Incident report](#incident-report) | First report and timeline of a security incident | [Reporting Incidents](/docs/security/incident-reporting) |
| [Post-incident review](#post-incident-review) | Root cause, lessons and actions after an incident | [Reporting Incidents](/docs/security/incident-reporting#after-an-incident) |

## Security responsibilities

```markdown
# Security responsibilities – <project name>

Engagement model: Build | Build and run | Embedded
Client: <client>            Tech Lead: <name>
Last reviewed: <date> by <name>, with <client contact>

| Area                                   | Owner (Decskill / Client / Shared) | Contact | Notes / agreement reference |
|----------------------------------------|------------------------------------|---------|-----------------------------|
| Security tools (SAST, SCA, secrets)    |                                    |         |                             |
| Client security team / contacts        |                                    |         |                             |
| Security monitoring (SOC / SIEM)       |                                    |         |                             |
| Security requirements                  |                                    |         |                             |
| Threat modelling, architecture review  |                                    |         |                             |
| Repository platform and access         |                                    |         |                             |
| CI/CD pipelines                        |                                    |         |                             |
| Hosting, cloud accounts, network       |                                    |         |                             |
| OS, runtime and platform patching      |                                    |         |                             |
| Production access                      |                                    |         |                             |
| Production secrets and keys            |                                    |         |                             |
| Application users and roles            |                                    |         |                             |
| Availability monitoring                |                                    |         |                             |
| Backups, restore tests, DR             |                                    |         |                             |
| Penetration testing                    |                                    |         |                             |
| Incident notification                  |                                    |         |                             |
| Personal data (controller / processor) |                                    |         |                             |
| Production change approval             |                                    |         |                             |
| End of project: data return / deletion |                                    |         |                             |

## Open gaps raised with the client
| Date | Gap | Raised with | Proposed solution | Status |
|------|-----|-------------|-------------------|--------|
```

## Data inventory

```markdown
# Data inventory – <system>

Last reviewed: <date> by <name>

| Data set         | Examples of fields       | Classification | Personal data? | Special category? | Where stored         | Retention     | Source / recipients     |
|------------------|--------------------------|----------------|----------------|-------------------|----------------------|---------------|-------------------------|
| Customer profile | name, email, phone       | Confidential   | Yes            | No                | Main DB (EU region)  | Contract + 2y | Web app; CRM export     |
| Payment status   | invoice id, amount       | Confidential   | No             | No                | Main DB              | 10y (legal)   | Billing API             |

Controller: <client>      Processor: Decskill      Data processing agreement: <reference>
Sub-processors approved by the client: <list>
```

## Asset inventory

```markdown
# Asset inventory – <project>

Last reviewed: <date> by <name>

| Asset type        | Name / identifier            | Environment | Owner      | Notes                         |
|-------------------|------------------------------|-------------|------------|-------------------------------|
| Repository        | org/project-api              | –           | Tech Lead  | Branch protection on main     |
| Cloud account     | subscription / account name  | Production  | Client     | Decskill has read-only access |
| Domain / cert     | app.example.com              | Production  | Client     | Expires <date>                |
| Service account   | svc-project-deploy           | Production  | Tech Lead  | Used by pipeline only         |
| Third-party SaaS  | <service>                    | All         | Client     | Approved on <date>            |
```

## Threat model

```markdown
# Threat model – <system or feature>

Version / date: <date>        Authors: <names>        Reviewed by: <name>

## 1. What are we building?
Short description, main users, data handled and its classification.
Diagram with components, data flows and trust boundaries.

## 2. What can go wrong?
| # | Component / flow | STRIDE | Threat description | Likelihood (L/M/H) | Impact (L/M/H) |
|---|------------------|--------|--------------------|--------------------|----------------|

## 3. What are we doing about it?
| # | Mitigation | Status (done / planned / accepted) | Ticket |
|---|------------|------------------------------------|--------|

## 4. Did we do a good job?
Open risks, accepted risks (with approver) and date of next review.
```

## Exception request

```markdown
# Security exception – <short title>

ID: EXC-<project>-<number>        Requested by: <Tech Lead>        Date: <date>

Rule affected:        <link to the guideline and the rule>
Scope:                <system, environment, repository>
Reason:               <why the rule cannot be followed>
Risk:                 <what could happen, likelihood and impact>
Compensating measures:<what reduces the risk in the meantime>
Plan to comply:       <what would remove the need for this exception, and when>
Expiry date:          <date, at most 12 months>

Client decision (if the reason is a client decision): <what, by whom, date>
Decision:  Approved | Rejected        By: <Security Officer>        Date: <date>
```

## Access review record

```markdown
# Access review – <project> – <date>

Reviewer: <Tech Lead>        Scope: Production and admin | Repositories and environments | Service accounts and tokens

| System             | Account / group        | Access level | Still needed? | Action taken     |
|--------------------|------------------------|--------------|---------------|------------------|
| GitHub org/repo    | jane.doe               | Write        | Yes           | –                |
| Azure subscription | john.smith             | Contributor  | No (left)     | Removed <date>   |

Summary: <n> accounts reviewed, <n> removed, <n> reduced.
Next review due: <date>
```

## Secret inventory

```markdown
# Secret inventory – <project>

Never write secret values here.

| Secret                  | Purpose                    | Environment | Stored in              | Owner      | Last rotated | Next rotation |
|-------------------------|----------------------------|-------------|------------------------|------------|--------------|---------------|
| payments-api-key        | Calls to payment provider  | Production  | Key Vault kv-prod-app  | Tech Lead  | 2026-03-01   | 2027-03-01    |
| tls-app-example-com     | Public TLS certificate     | Production  | Key Vault kv-prod-app  | Client     | 2026-06-10   | Auto-renewed  |
```

## Restore test record

```markdown
# Restore test – <system> – <date>

Performed by: <name>        Backup used: <backup id / date>        Target environment: <isolated environment>

| Check                                  | Result |
|----------------------------------------|--------|
| Restore completed without errors       |        |
| Time to restore (vs RTO of <x> hours)  |        |
| Data age at restore (vs RPO of <x>)    |        |
| Application started and smoke-tested   |        |
| Data complete (row counts / checksums) |        |

Issues found and actions: <list>
Restored environment deleted on: <date>
```

## Incident report

```markdown
# Incident report – <short title>

ID: INC-<number>        Reported by: <name>        Reported at: <date and time, UTC>
Severity: Critical | High | Medium | Low        Incident lead: <name>

## What happened
<What was noticed, when and how.>

## Affected
Systems: <list>    Data: <type, classification, personal data yes/no>    Clients: <list>

## Timeline (UTC)
| Time  | Event / decision / action | By |
|-------|---------------------------|----|

## Notifications
| Who (client, DPO, authority, users) | When | By | Reference |
|-------------------------------------|------|----|-----------|

## Status
Contained: <date>    Eradicated: <date>    Recovered: <date>    Closed: <date>
```

## Post-incident review

```markdown
# Post-incident review – INC-<number>

Date of review: <date>        Participants: <names>        Facilitator: <name>

## Summary
<Two or three sentences: what happened and the impact.>

## Root cause
<Why it happened. Ask "why" until you reach something that can be fixed.>

## What went well
- 

## What did not go well
- 

## Actions
| # | Action | Owner | Due date | Status |
|---|--------|-------|----------|--------|

## Changes to guidelines
<Pull requests opened to update these guidelines, if any.>
```
