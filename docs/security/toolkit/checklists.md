---
sidebar_position: 1
slug: /security/checklists
title: Security Checklists
description: Ready-to-use checklists for kickoff, pull requests, releases and team changes
---

# Security Checklists

Copy these checklists into tickets, pull request templates or the project security record. Each item links to the guideline that explains it. For the complete list of what a Tech Lead must ensure, see [Tech Lead Responsibilities](./tech-lead-responsibilities#checklist-by-area). Templates for the records these checklists produce are in [Templates](./templates).

## Project kickoff

- [ ] Engagement model identified: Build, Build and run, or Embedded ([Tech Lead Responsibilities](./tech-lead-responsibilities#engagement-models))
- [ ] Shared responsibility matrix agreed with the client and recorded
- [ ] Client security policies and contractual clauses collected
- [ ] Data handled by the system identified and classified; personal data and controller/processor roles identified ([Data Protection](./data-protection))
- [ ] Environments defined, with who hosts them and who can access each one
- [ ] Repository created: private, branch protection, CODEOWNERS, secret scanning and push protection ([Source Code and Repositories](./source-code-and-repositories))
- [ ] Security tools provided by the client identified and connected to the pipelines, with a quality gate; if there are none, the gap raised in writing and the fallback in place ([Security Testing](./security-testing#when-the-client-has-no-security-tools))
- [ ] Client security team and contacts identified: who reviews findings, accepts risks and leads incident response
- [ ] Secret manager defined for each environment ([Secrets Management](./secrets-management))
- [ ] AI assistants and cloud services agreed with the client ([Third Parties, Cloud and AI Tools](./third-parties-cloud-and-ai-tools))
- [ ] Incident contacts and notification process agreed with the client ([Reporting Incidents](./incident-reporting))
- [ ] Penetration testing, backups and monitoring responsibilities agreed
- [ ] Project security record created
- [ ] Security work planned in the backlog

## Pull request

Add this to `.github/pull_request_template.md` (or the equivalent on your platform):

```markdown
## Security checklist
- [ ] Input from users or other systems is validated on the server
- [ ] Queries are parameterised; no string concatenation with input
- [ ] Output is encoded; no unsafe HTML rendering
- [ ] Every new endpoint or action checks authentication and authorisation
- [ ] Access to objects is scoped to the current user or tenant
- [ ] No secrets, credentials or personal data in code, config, tests or logs
- [ ] Errors return generic messages; details go to the logs only
- [ ] New dependencies are needed, maintained, licence-compatible and free of known critical/high vulnerabilities
- [ ] Security-relevant events are logged
- [ ] Tests cover the security behaviour of the change (including "cannot access" cases)
- [ ] Pipeline, infrastructure or permission changes reviewed by a code owner
- [ ] N/A – this change has no security impact (explain why)
```

Reviewers check these items rather than only ticking them. See [Secure Coding](./secure-coding).

## Release

- [ ] All included changes were reviewed and passed the quality gate
- [ ] Security acceptance criteria of the included stories verified
- [ ] No open critical or high vulnerabilities without an approved exception ([Dependencies and Vulnerabilities](./dependencies-and-vulnerabilities#fix-timelines))
- [ ] DAST or penetration test findings addressed, if required for this release ([Security Testing](./security-testing#penetration-testing))
- [ ] Production configuration reviewed: debug off, security headers, secrets from the secret manager
- [ ] Database migrations reviewed; backup verified before destructive changes
- [ ] Rollback plan defined and tested where possible
- [ ] Production approval given by an authorised person other than the author, or client change reference recorded ([Change Management](./environments-and-change-management#change-management))
- [ ] Release notes written
- [ ] Post-deployment checks done: health, smoke tests, error rates, alerts working

## Go-live (first release of a new system)

All release items, plus:

- [ ] Threat model up to date and reviewed ([Secure Development Lifecycle](./secure-development-lifecycle#threat-modelling))
- [ ] Penetration test done by the client for internet-facing systems with personal or confidential data (or recommended in writing), and critical/high findings in our code fixed
- [ ] Security events emitted for the client's monitoring; alert owners confirmed with the client ([Logging and Monitoring](./logging-and-monitoring))
- [ ] Backups configured and a restore tested; recovery objectives agreed ([Operations and Resilience](./operations-and-resilience))
- [ ] Production access limited and reviewed; break-glass procedure defined ([Access Management](./access-management#privileged-access))
- [ ] Test accounts, sample data and non-production integrations removed from production
- [ ] Runbooks available for deployment, rollback, restore and common failures
- [ ] Operations handover done, if the client operates the system

## Joining a project

- [ ] Has read these security guidelines and the project's specific requirements
- [ ] Subcontractors: confidentiality agreement signed and client approval obtained where required
- [ ] Named accounts created with MFA, through groups or teams, with least privilege ([Access Management](./access-management))
- [ ] Device meets [Workstations and Remote Work](./workstations-and-remote-work) requirements
- [ ] Knows where secrets are stored and how to request access
- [ ] Knows how to report an incident on this project, internally and to the client
- [ ] Access recorded in the project security record

## Leaving a project

- [ ] Access removed from repositories, pipelines, cloud accounts, environments and project tools
- [ ] Access removed from client systems (removal requested and confirmed by the client)
- [ ] Personal access tokens, SSH keys and service credentials created by the person revoked
- [ ] Shared secrets the person could read rotated
- [ ] Client code and data deleted from the person's devices
- [ ] Devices returned, if they were provided by the client
- [ ] Ownership of alerts, tickets, secrets and service accounts transferred
- [ ] Removal recorded in the project security record

## Periodic review (Tech Lead)

- [ ] **Weekly:** vulnerability and scanning alerts triaged
- [ ] **Monthly:** security backlog, exceptions and dependency updates reviewed
- [ ] **Every 3 months:** production, admin and secret store access reviewed and recorded
- [ ] **Every 6 months:** repository, pipeline, environment and service account access reviewed and recorded
- [ ] **Every year:** threat model updated; restore test and recovery exercise confirmed; secrets rotation checked; responsibility matrix reviewed with the client; supported versions of the stack checked
