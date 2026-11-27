---
sidebar_position: 1
title: Security Overview
description: How Decskill teams build, change and operate software securely
---

# Security Overview

These guidelines describe how Decskill teams build, change and operate software securely. They apply to every project, internal or for a client, from the first commit until the system is decommissioned.

Security is part of how we deliver software, not a phase at the end. Everyone who writes, reviews, deploys or operates code is responsible for following these rules, and for speaking up when they cannot.

:::info Public page
This documentation site is public. It describes how we work and contains no confidential information: no client names, internal contacts, network details or credentials. Project-specific security information lives in each project's own (private) repository.
:::

## The essentials

If you read nothing else, follow these ten rules.

1. **Use named accounts with MFA.** Never share accounts or passwords.
2. **Keep secrets out of code, chat and email.** Use the secret manager. If a secret leaks, revoke it first.
3. **Every change goes through a pull request,** reviewed by someone else, with the security checks passing.
4. **Validate input and authorise every request on the server.** Check that the user may access *this* object.
5. **Use parameterised queries and the framework's output encoding.** Never build queries or HTML from strings.
6. **Fix vulnerabilities on time:** critical in 7 days, high in 30.
7. **Never use real personal data outside production** unless it is anonymised or the client approved it in writing.
8. **Deploy to production only through the pipeline,** with an approval and a rollback plan.
9. **Use only approved tools,** including AI assistants and online services, for client code and data.
10. **Report anything suspicious immediately.** Reporting is never wrong. Waiting is.

## Where to start

| You are | Read first |
|---------|------------|
| **New to a project** | [The essentials](#the-essentials), [Workstations and Remote Work](./workstations-and-remote-work), [Reporting Incidents](./incident-reporting), [Joining a project](./checklists#joining-a-project) |
| **Developer** | [Secure Coding](./secure-coding), [Secrets Management](./secrets-management), [Source Code and Repositories](./source-code-and-repositories), [Pull request checklist](./checklists#pull-request) |
| **Reviewer** | [Secure Coding](./secure-coding), [Pull request checklist](./checklists#pull-request), [Security Testing](./security-testing) |
| **Tech Lead** | [Tech Lead Responsibilities](./tech-lead-responsibilities), [Secure Development Lifecycle](./secure-development-lifecycle), [Templates](./templates) |
| **Operating a system** | [Access Management](./access-management), [Environments and Change Management](./environments-and-change-management), [Operations and Resilience](./operations-and-resilience), [Logging and Monitoring](./logging-and-monitoring) |
| **Project or Delivery Manager** | [Tech Lead Responsibilities](./tech-lead-responsibilities#what-to-agree-with-the-client), [Third Parties, Cloud and AI Tools](./third-parties-cloud-and-ai-tools), [Data Protection](./data-protection) |

## Scope

These guidelines apply to:

- employees, contractors and subcontractors who develop, maintain or operate software for Decskill or its clients;
- source code, pipelines, infrastructure as code, environments, and the data used while developing and testing;
- internal tools and client projects alike.

When a client has its own security requirements, apply both. If they conflict, follow the stricter rule and record the decision in the project documentation. When in doubt, ask your Tech Lead.

## How to read these guidelines

| Keyword | Meaning |
|---------|---------|
| **MUST / MUST NOT** | Mandatory. Not following it requires an approved [exception](#exceptions). |
| **SHOULD / SHOULD NOT** | Expected practice. If you deviate, record the reason in the pull request or project documentation. |
| **MAY** | Optional, at the team's discretion. |

## Principles

1. **Least privilege** – people, services and pipelines get only the access they need, for as long as they need it.
2. **Deny by default** – access, network traffic and features are closed unless explicitly allowed.
3. **Defence in depth** – never rely on a single control; assume any one layer can fail.
4. **Security from the start** – security requirements are defined with the functional ones, not added before go-live.
5. **Never trust input** – validate everything that crosses a trust boundary: users, APIs, files, queues, other services.
6. **Keep it simple** – less code, fewer dependencies and fewer exposed endpoints mean fewer ways in.
7. **Traceability** – every change can be traced to a person, a reason and a review.
8. **Fix fast** – known vulnerabilities are fixed within defined timelines, not when convenient.

## Guidelines

### Governance

| Page | What it covers |
|------|----------------|
| [Security Overview](./overview) | This page: scope, principles, roles, exceptions and ownership |
| [Tech Lead Responsibilities](./tech-lead-responsibilities) | What every Tech Lead must ensure on a project, and what to agree with the client |

### Secure development

| Page | What it covers |
|------|----------------|
| [Secure Development Lifecycle](./secure-development-lifecycle) | Security activities in every phase, from project kickoff to decommissioning |
| [Secure Coding](./secure-coding) | OWASP Top 10 and the coding rules that prevent the most common vulnerabilities |
| [Source Code and Repositories](./source-code-and-repositories) | Where code lives, who can access it, branch protection and pipelines |
| [Secrets Management](./secrets-management) | Storing, sharing and rotating credentials, and what to do when one leaks |
| [Dependencies and Vulnerabilities](./dependencies-and-vulnerabilities) | Choosing libraries, scanning them and fixing vulnerabilities on time |
| [Security Testing](./security-testing) | Which security tests run, when, and what blocks a merge or a release |

### Access and operations

| Page | What it covers |
|------|----------------|
| [Access Management](./access-management) | Accounts, MFA, least privilege, privileged access, and granting and removing access |
| [Environments and Change Management](./environments-and-change-management) | Separating environments, hardening, and getting changes safely into production |
| [Operations and Resilience](./operations-and-resilience) | Backups, restore tests, recovery objectives, patching and availability |
| [Logging and Monitoring](./logging-and-monitoring) | What to log, what never to log, and how we detect problems |

### Data, people and suppliers

| Page | What it covers |
|------|----------------|
| [Data Protection](./data-protection) | Classifying and handling client and personal data, test data and encryption |
| [Third Parties, Cloud and AI Tools](./third-parties-cloud-and-ai-tools) | Subcontractors, client environments, online services and AI assistants |
| [Workstations and Remote Work](./workstations-and-remote-work) | Protecting laptops, credentials and the places where we work |

### Response and toolkit

| Page | What it covers |
|------|----------------|
| [Reporting Incidents and Vulnerabilities](./incident-reporting) | What to report, how, and what to do in the first minutes |
| [Security Checklists](./checklists) | Ready-to-use checklists for kickoff, pull requests, releases and team changes |
| [Templates](./templates) | Templates for the project security record: responsibilities, inventories, exceptions, reviews, incidents |
| [Glossary](./glossary) | Security terms used in these guidelines |

## Roles and responsibilities

| Role | Responsibilities |
|------|------------------|
| **Developer** | Follows these guidelines; writes and reviews code with security in mind; keeps local tools and devices up to date; reports incidents and vulnerabilities immediately. |
| **Reviewer** | Checks every pull request against the [pull request checklist](./checklists#pull-request); does not approve changes they do not understand. |
| **Tech Lead** | Accountable for security on the project: makes sure every topic has an owner, including the ones the client owns. See [Tech Lead Responsibilities](./tech-lead-responsibilities). |
| **Project / Delivery Manager** | Plans time for security work; captures the client's security and contractual requirements; makes sure access is granted and removed when people join or leave the project. |
| **Security Officer** (Decskill) | Owns these guidelines; approves exceptions to Decskill's MUST rules; is informed of every incident and leads the response on Decskill's own systems, devices and accounts; is the contact point for clients' security teams. |
| **Client security team** | Provides the security tools (analysis, testing, monitoring) and specialists; reviews findings; accepts risks on the client's systems; leads incident response on the client's systems. |
| **Data Protection Officer** | Advises on personal data; is informed immediately of any suspected personal data breach. |

## Onboarding and awareness

- Before receiving access to a project repository, every new team member reads these guidelines. The Tech Lead confirms this as part of [joining a project](./checklists#joining-a-project).
- When these guidelines change significantly, the change is announced to the development teams.
- Teams SHOULD discuss real findings (from reviews, scans or incidents) in retrospectives, so lessons spread across projects.

## Exceptions

When a MUST rule cannot be followed (for example, a client platform does not support a required control):

1. The Tech Lead documents the rule affected, the reason, the risk, the compensating measures and an expiry date, using the [exception request template](/docs/security/templates#exception-request).
2. The Security Officer approves or rejects it. When the reason is a client decision, for example the client does not provide a security tool or accepts a risk on its own system, the client's decision is recorded too: what was decided, by whom and when.
3. The approved exception is stored with the project documentation.
4. Exceptions last at most 12 months. They are reviewed when they expire, or earlier if the situation changes.

An exception is not needed for a SHOULD rule. Recording the reason is enough.

## Document ownership and review

| | |
|---|---|
| **Owner** | Security Officer |
| **Applies to** | Everyone listed in [Scope](#scope) |
| **Review** | At least once a year, and after a significant security incident, a major change in tooling, or a new client requirement that affects all projects |
| **How to change** | Open a pull request in this repository. Changes to MUST rules need approval from the owner. |
| **Change history** | The Git history of this repository is the record of every change, who made it and when. |

Suggestions are welcome from everyone. If a rule is unclear, impractical or outdated, open a pull request or raise it with your Tech Lead.
