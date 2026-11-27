---
sidebar_position: 2
title: Tech Lead Responsibilities
description: What every Tech Lead must ensure on a project, including what must be agreed with the client
---

# Tech Lead Responsibilities

The Tech Lead is accountable for security on their project. That does not mean doing everything personally. It means making sure that **every security topic has an owner**, that the owner is doing it, and that there is a record of it.

Many topics belong to the client: hosting, production access, backups, monitoring, and in particular **security tools and security specialists**. They still appear on this page. When the client owns a topic, the Tech Lead's job is to **confirm it is in place, know who owns it, and record what was agreed**. When nobody owns a topic, the Tech Lead raises it with the client in writing. An unowned gap is a project risk, not someone else's problem.

:::info Security tools and specialists are the client's
Security analysis tools (static analysis, dependency, secret and container scanning, dynamic scanning), penetration testing, security monitoring (SOC, SIEM) and the security team itself are normally provided by the client, in every engagement model. Decskill teams **use** those tools, **act on** their findings in the code we deliver, give the client's security team what it needs, and **raise it in writing** when something is missing. See [When the client has no security tools](./security-testing#when-the-client-has-no-security-tools).
:::

## Engagement models

Who does what depends on how we work with the client. Identify the model at kickoff. Large projects may mix models, for example building one component and operating another.

| Model | Description |
|-------|-------------|
| **Build** | Decskill develops the software. The client hosts and operates it. |
| **Build and run** | Decskill develops, hosts and/or operates the software as a managed service. |
| **Embedded** | Decskill professionals work inside the client's team, using the client's tools, processes and environments. |

## Shared responsibility matrix

Default owners per model. **D** = Decskill, **C** = Client, **S** = Shared (both have tasks; agree on the split). The defaults only apply until the client contract says otherwise. Confirm every row with the client and record the outcome in the [project security record](#project-security-record).

| Area | Build | Build and run | Embedded |
|------|:-----:|:-------------:|:--------:|
| **Security tools and specialists** | | | |
| Security analysis tools: static analysis, dependency, secret and container scanning | C | C | C |
| Dynamic scanning and penetration testing | C | C | C |
| Security monitoring (SOC, SIEM) and response to security alerts | C | C | C |
| Client security team: reviewing findings, accepting risks on client systems | C | C | C |
| Leading security incident response on client systems | C | C | C |
| **Development** | | | |
| Security requirements and acceptance criteria | S | S | C |
| Threat modelling and architecture review | D | D | S |
| Secure coding and code review | D | D | S |
| Integrating the client's security tools in the pipeline and acting on their findings | D | D | S |
| Fixing vulnerabilities in our code and dependencies | D | D | S |
| Security events emitted by our application (audit and security logging) | D | D | S |
| Reporting incidents and supporting the client's response | D | D | D |
| **Platform and operations** | | | |
| Repository platform and repository access | S | D | C |
| CI/CD pipelines | S | D | C |
| Hosting, cloud accounts and network | C | D | C |
| Operating system, runtime and platform patching | C | D | C |
| Production access | C | D | C |
| Production secrets and keys | C | D | C |
| Application user and role management | C | S | C |
| Availability and performance monitoring | C | D | C |
| Backups, restore tests and disaster recovery | C | D | C |
| **Governance** | | | |
| Personal data protection (controller / processor roles) | S | S | S |
| Change approval for production releases | C | S | C |
| Decommissioning and data return or deletion | S | S | C |

## What to agree with the client

Raise these topics at kickoff and record the answers. If the client has no answer, propose one based on these guidelines and record that it was proposed.

1. **Security requirements** – the client's security policies, standards and contractual clauses that apply to the project.
2. **Data** – what data the system handles, its classification, whether it includes personal or sensitive data, and the roles of each party under data protection law (who is controller, who is processor).
3. **Environments** – which environments exist, who hosts them, and who can access each one.
4. **Access** – how Decskill people get and lose access to the client's systems, and who approves it.
5. **Production** – who deploys to production, who approves releases, and whether a change board is involved.
6. **Secrets** – who creates, stores and rotates production credentials and certificates.
7. **Vulnerabilities** – who monitors and patches the platform, runtime and infrastructure, and the agreed fix timelines.
8. **Security tools** – which analysis tools the client provides (static analysis, dependency, secret and container scanning, dynamic scanning), how they are connected to the project's repositories and pipelines, and which team members can see the findings.
9. **Security testing** – whether penetration tests are required, when the client schedules them, and how findings that concern our work are handed over and retested.
10. **Security team** – the client's security contacts: who reviews findings, who accepts risks and exceptions on the client's systems, who leads incident response, and how to reach them outside working hours.
11. **Monitoring** – who runs security monitoring and who receives alerts, during which hours, how quickly they respond, and which events our application must emit for them.
12. **Backups and recovery** – what is backed up, how often, retention, recovery targets, and when restores were last tested.
13. **Incidents** – how each party notifies the other, contact points on both sides, and notification deadlines.
14. **Subcontractors and tools** – whether the client allows subcontractors, offshore access, cloud services or AI assistants on the project.
15. **Regulation** – sector rules and laws that apply to the client and therefore to the project: the GDPR, NIS2 (for essential and important entities, such as energy, health, transport and digital infrastructure), DORA (for financial entities and their ICT providers), and any sector-specific requirements. These often impose incident notification deadlines, supplier obligations and audit rights.
16. **End of project** – what happens to code, data, accounts and documentation when the engagement ends.

## Checklist by area

Use this list at kickoff, before go-live, and in every periodic review. Each item points to the detailed guideline.

### Project setup

- [ ] Engagement model identified and responsibility matrix agreed with the client
- [ ] Client security requirements and contract clauses collected and shared with the team
- [ ] Applicable regulation identified (GDPR, NIS2, DORA, sector rules) and its impact on the project understood
- [ ] Data handled by the system identified and classified ([Data Protection](./data-protection))
- [ ] Project security record created in the project repository
- [ ] Security work (threat model, scans, tests, reviews) planned in the backlog and estimates
- [ ] Security contacts on both sides identified and written down, including the client's security team
- [ ] Security tools provided by the client identified; if there are none, the gap raised in writing

### Team and access

- [ ] Every team member has read these guidelines before getting access
- [ ] Every person uses a named, individual account, with no shared accounts
- [ ] Multi-factor authentication enforced on the repository platform, cloud consoles and client systems
- [ ] Access granted through groups or teams, following least privilege ([Access Management](./access-management))
- [ ] Production and admin access limited to the people who really need it
- [ ] Access reviewed on schedule, with the review recorded
- [ ] Access removed promptly when someone leaves the project ([leaving a project](./checklists#leaving-a-project))
- [ ] Subcontractors have confidentiality agreements in place before getting access

### Source code and pipelines

- [ ] Code stored only in organisation-managed repositories, private by default ([Source Code and Repositories](./source-code-and-repositories))
- [ ] Main and release branches protected: pull requests, required reviews and required checks
- [ ] CODEOWNERS set for sensitive paths (pipelines, infrastructure, authentication)
- [ ] Secret scanning and push protection enabled on the client's platform, or a pre-commit fallback in place
- [ ] Pipeline credentials stored in the pipeline secret store, with least privilege
- [ ] Third-party pipeline actions or tasks pinned to a version or commit

### Design and development

- [ ] Security requirements written as acceptance criteria ([Secure Development Lifecycle](./secure-development-lifecycle))
- [ ] Threat model created for new systems and updated on significant changes
- [ ] Architecture decisions with security impact recorded
- [ ] Team follows [Secure Coding](./secure-coding) rules; reviewers use the pull request checklist
- [ ] Use of AI coding assistants agreed with the client and limited to approved tools ([Third Parties, Cloud and AI Tools](./third-parties-cloud-and-ai-tools))

### Dependencies and vulnerabilities

- [ ] Dependency scanning (the client's tool, or the fallback) active on every repository ([Dependencies and Vulnerabilities](./dependencies-and-vulnerabilities))
- [ ] New alerts triaged at least weekly
- [ ] Fix timelines met, or an exception recorded
- [ ] Runtimes, frameworks and base images on supported versions, with an upgrade plan before end of support
- [ ] Licences of dependencies compatible with the project and the contract

### Testing and release

- [ ] The client's analysis tools run on every pull request with a quality gate, and the team can see the findings ([Security Testing](./security-testing))
- [ ] Security tests for authentication and authorisation in the test suite
- [ ] Penetration tests and dynamic scans scheduled by the client when required; findings that concern our work received, fixed and retested
- [ ] Release checklist completed for every production release ([Security Checklists](./checklists#release))
- [ ] Rollback plan defined for every production release

### Environments and operations

- [ ] Development, test and production environments separated ([Environments and Change Management](./environments-and-change-management))
- [ ] No production personal data in non-production environments, unless anonymised or explicitly approved
- [ ] Infrastructure defined as code and reviewed like application code
- [ ] Changes reach production only through the pipeline; emergency changes reviewed afterwards
- [ ] Backups, restore tests and recovery targets confirmed with whoever owns them ([Operations and Resilience](./operations-and-resilience))
- [ ] Our application emits the security events the client's monitoring needs; who responds to alerts confirmed with the client ([Logging and Monitoring](./logging-and-monitoring))

### Incidents

- [ ] Team knows how to report an incident and who to call ([Reporting Incidents and Vulnerabilities](./incident-reporting))
- [ ] Incident notification process and contacts agreed with the client
- [ ] Post-incident reviews held and actions tracked

### End of project

- [ ] Access of all team members removed from Decskill and client systems
- [ ] Project secrets revoked or handed over and rotated
- [ ] Code, data and documentation returned or deleted as the contract requires, with confirmation recorded
- [ ] Repositories archived and local copies deleted

## Recurring activities

| When | Activity |
|------|----------|
| **Every pull request** | Security review using the pull request checklist; quality gate passes |
| **Weekly** | Triage new vulnerability and scanning alerts |
| **Monthly** | Review the security backlog, open exceptions and dependency updates |
| **Every 3 months** | Review production and admin access |
| **Every 6 months** | Review repository, pipeline and environment access |
| **Every year** | Update the threat model; confirm backup restore tests and recovery plans with the owner; check secret rotation; review the responsibility matrix with the client |
| **Someone joins or leaves** | Run the [joining](./checklists#joining-a-project) or [leaving](./checklists#leaving-a-project) checklist |
| **Before go-live and major releases** | Release checklist, security testing, rollback plan |
| **New integration, new data type or architecture change** | Update the threat model and the project security record |
| **After an incident** | Post-incident review and follow-up actions |

## Project security record

Each project keeps a short security record in its repository (for example `docs/security/`) or project wiki. It is the single place to find what was agreed and what was done. It SHOULD contain:

| Document | Content |
|----------|---------|
| **Responsibilities** | Engagement model, the agreed responsibility matrix, and contacts on both sides |
| **Client requirements** | Applicable client policies and contractual security clauses |
| **Data inventory** | Data handled, classification, personal data, controller and processor roles |
| **Asset inventory** | Repositories, environments, cloud accounts, domains and certificates, service accounts and third-party services used by the project |
| **Secret inventory** | Secrets, where they are stored, owners and rotation dates (never the values) |
| **Threat model** | Current threat model and architecture decisions with security impact |
| **Access** | Who has access to what, and records of each access review |
| **Exceptions** | Approved exceptions with expiry dates |
| **Testing** | Scan reports, penetration test reports and the status of their findings |
| **Resilience** | Backup configuration, restore test records and recovery objectives |
| **Releases** | Completed release checklists, or links to them |
| **Incidents** | Incident reports and post-incident reviews |
| **End of project** | Confirmation of access removal and data return or deletion |

Templates for each of these documents are in [Templates](/docs/security/templates).

## When something is not right

If you find a gap you cannot close, such as missing backups, shared accounts on the client side, or production data in a test environment:

1. Raise it with the client in writing and propose a solution.
2. Record it in the project security record, with the date and who was informed.
3. If it is a security gap, tell the client's security team. If it affects the security of our own work, people or data, also inform Decskill's Security Officer.

Raising a risk and recording it protects the client, the team and Decskill, even when the fix is outside our control.
