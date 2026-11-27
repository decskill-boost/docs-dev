---
sidebar_position: 1
slug: /security/access-management
title: Access Management
description: Accounts, authentication, least privilege, and granting and removing access
---

# Access Management

These rules cover access to everything a project uses: repositories, pipelines, cloud accounts, environments, databases, servers, project tools (issue trackers, wikis, chat) and client systems.

## Rules

### Accounts

- Every person uses a **named, individual account**. Shared accounts and shared passwords MUST NOT be used.
- Accounts on client systems are requested through the client's process and are used only for that client's work.
- **Service accounts** (for pipelines, integrations and applications) have a named human owner, are used by one system only, and cannot be used to sign in interactively.
- Generic administrator accounts, such as `admin` or `root`, are disabled or kept for documented emergency use only ([break-glass access](#privileged-access)).

### Authentication

- **Multi-factor authentication (MFA)** is mandatory on the repository platform, cloud consoles, password managers, email and any system with production or confidential data.
- Sign in through single sign-on (SSO) whenever the system supports it.
- Passwords that cannot be avoided are unique, generated, and stored in the company password manager.
- Personal access tokens are scoped to the minimum permissions, have an expiry date, and are never shared.

### Least privilege

- Access is granted **per role**, through groups or teams, not to individuals one by one.
- Default to **read** access. Write, maintain and admin rights are given only when the role requires them.
- Each repository and cloud subscription has at least two administrators (to avoid lock-out) and as few as possible beyond that.
- Developers do not have **standing write access to production**. See [Privileged access](#privileged-access).

| Role | Repositories | Pipelines | Non-production | Production |
|------|--------------|-----------|----------------|------------|
| Developer | Write | Run | Deploy, read logs | Read logs or dashboards, if agreed |
| Tech Lead | Maintain | Edit, approve | Admin | Approve releases; temporary access on request |
| Operations / platform engineer | Read | Edit | Admin | Admin, with temporary elevation |
| Subcontractor | Write, limited to project | Run | Limited to project | None, unless approved in writing |
| Service account / pipeline | Only what the pipeline needs | – | Deploy | Deploy |

Adjust this table per project and record it in the [project security record](./tech-lead-responsibilities#project-security-record).

### Privileged access

Privileged access means admin rights, production access, access to secrets, and any access to personal or confidential data in bulk.

- It is granted **temporarily** (just-in-time) whenever the platform supports it, for example Microsoft Entra Privileged Identity Management, AWS IAM Identity Center or temporary role assumption.
- Every elevation has a reason, such as a ticket or an incident number, and is logged.
- **Break-glass accounts** for emergencies have long random credentials stored in a sealed vault entry. Using one triggers an alert and is reviewed afterwards.

## Access lifecycle

```mermaid
flowchart LR
    REQ["Request<br/>ticket with role<br/>and reason"] --> APR["Approve<br/>Tech Lead<br/>(client, if their system)"]
    APR --> GRANT["Grant<br/>add to group,<br/>least privilege"]
    GRANT --> USE["Use<br/>MFA, named account,<br/>logged"]
    USE --> REV{"Periodic<br/>review"}
    REV -->|"still needed"| USE
    REV -->|"no longer needed"| REMOVE
    USE -->|"changes role"| MOD["Adjust<br/>remove old rights,<br/>add new"]
    MOD --> USE
    USE -->|"leaves project<br/>or company"| REMOVE["Remove<br/>all accounts, tokens,<br/>keys; rotate shared secrets"]
```

### Joining

- Access is requested by the Project or Delivery Manager or the Tech Lead, with the role needed.
- Before access is granted, the person has read these guidelines and, for subcontractors, signed the confidentiality agreement.
- Use the [joining a project](./checklists#joining-a-project) checklist.

### Changing role

- When someone changes role or moves to another project, access that is no longer needed is removed at the same time as new access is added. People must not accumulate rights.

### Leaving

| Situation | Access removed |
|-----------|----------------|
| Leaves Decskill | By the end of their last working day, on all Decskill and client systems |
| Leaves a project | Within 1 working day, on that project's systems |
| Dismissal or security concern | Immediately |

- Secrets the person knew and that cannot be tied to their own account (shared passwords, API keys, break-glass credentials) are rotated.
- Use the [leaving a project](./checklists#leaving-a-project) checklist.

## Access reviews

The Tech Lead reviews who has access to what and removes anything that is no longer justified.

| Scope | Frequency |
|-------|-----------|
| Production, admin rights, secret stores, break-glass accounts | Every 3 months |
| Repositories, pipelines, non-production environments, project tools | Every 6 months |
| Service accounts and personal access tokens | Every 6 months |

Record each review: date, scope, reviewer, and changes made, using the [access review record](/docs/security/templates#access-review-record). A short record with the list of removals is enough.

On client systems, the client usually runs the review. The Tech Lead confirms that the client's list of Decskill people is correct and asks for removals when needed.

## How we check

- Repository platform and cloud audit logs show who was granted access and when.
- Access review records are kept in each project security record.
- The joining and leaving checklists are completed for every team change.
