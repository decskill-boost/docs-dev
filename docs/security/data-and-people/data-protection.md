---
sidebar_position: 1
slug: /security/data-protection
title: Data Protection
description: Classifying and handling client and personal data, test data and encryption
---

# Data Protection

We often handle data that belongs to our clients and their customers. This page explains how to classify it, how to protect it, and the rules for personal data and test data.

## Classification

Classify the data a system handles at [project kickoff](./secure-development-lifecycle#1-project-kickoff) and record it in a [data inventory](/docs/security/templates#data-inventory). If the client has its own classification scheme, use theirs and map it to these levels.

| Level | Examples | Handling in development |
|-------|----------|-------------------------|
| **Public** | Published content, marketing pages, open-source code | No restrictions |
| **Internal** | Internal documentation, non-sensitive project information | Organisation-managed tools only; not shared outside Decskill and the client |
| **Confidential** | Client source code, architecture, business data, contracts, personal data | Need-to-know access; encrypted in transit and at rest; never on personal accounts or unapproved tools |
| **Restricted** | Credentials and keys, special category personal data (health, biometric), financial and payment data, national ID numbers, large personal data sets | Confidential rules, plus: strictly named access, audit logging of access, masking in user interfaces and logs, never in non-production without anonymisation |

When in doubt, treat data as Confidential.

## Personal data

Personal data is any information about an identifiable person: names, emails, phone numbers, IDs, IP addresses, location, photos, and combinations of data that identify someone.

### Roles

Under the GDPR, the client is usually the **controller**: they decide why and how personal data is processed. Decskill is usually a **processor**: we process it on the client's behalf and under their instructions. The roles and obligations are defined in the contract or data processing agreement. The Tech Lead knows which apply and records them in the [project security record](./tech-lead-responsibilities#project-security-record).

### Privacy by design

- **Minimise:** collect and store only the personal data the feature needs.
- **Purpose:** use data only for the purpose it was collected for.
- **Retention:** define how long data is kept, and implement deletion or anonymisation when that period ends.
- **Rights:** design so that data about a person can be found, exported, corrected and deleted. This makes access and erasure requests possible.
- **Pseudonymise** where full identity is not needed, for example in analytics and reporting.
- **Location:** keep personal data in the EU/EEA unless the client has approved otherwise and the transfer is covered by the contract.
- **Sub-processors:** any new service that will receive personal data (email providers, analytics, AI services, monitoring) must be approved by the client first.

### In the application

- Mask personal data in user interfaces when the full value is not needed, for example `***-***-789`.
- Never write personal data to logs, error messages, URLs or analytics events ([Logging and Monitoring](./logging-and-monitoring#never-log)).
- Restrict exports and bulk queries, and log them.
- Protect personal data in caches, search indexes, queues and backups, not only in the main database.

## Test data

- Non-production environments use **synthetic data** by default. Use data generators (Faker, Bogus, factories) and maintain seed scripts in the repository.
- Production personal data MUST NOT be used in development or test environments.
- If production-like data is truly needed, for example to reproduce a defect or for performance testing, it is **anonymised** or masked so people cannot be re-identified, before it leaves production.
- Using real personal data outside production is allowed only with **written approval** from the client (as data controller), and:
  - the environment gets the same protection as production;
  - access is limited to named people;
  - the data is deleted when the purpose is fulfilled, and the deletion is recorded.

```mermaid
flowchart TD
    A["Need data for<br/>non-production"] --> B{"Can synthetic<br/>data do the job?"}
    B -->|"yes"| S["Use synthetic data<br/>(default)"]
    B -->|"no"| C{"Can it be<br/>anonymised?"}
    C -->|"yes"| AN["Anonymise inside<br/>production, then copy"]
    C -->|"no"| D["Written approval<br/>from the client"]
    D --> E["Production-level protection,<br/>named access, delete<br/>after use, record it"]
```

## Encryption

| Data | Requirement |
|------|-------------|
| In transit | TLS 1.2 or higher on all connections, internal ones included |
| At rest | Encryption enabled for databases, file and object storage, disks, backups and queues. Platform-managed keys are the minimum; customer-managed keys when the client requires them. |
| Restricted fields | Consider field-level encryption for the most sensitive data, such as national IDs and health data |
| Keys | Stored in a key vault, with restricted access and planned rotation ([Secrets Management](./secrets-management)) |

## Preventing data leaks

- Work with client data only in organisation-managed or client-approved tools and environments.
- Do not download client data to laptops unless it is necessary and the client allows it. Delete it when you no longer need it.
- Do not paste client data, personal data or code into unapproved online tools, including AI chat tools, formatters, converters and paste sites ([Third Parties, Cloud and AI Tools](./third-parties-cloud-and-ai-tools)).
- Mask personal data in screenshots, tickets, presentations and documentation.
- Removable media (USB drives) are not used for client data.
- Sending data to the wrong recipient is a security incident. Report it ([Reporting Incidents](./incident-reporting)).

## End of project

When the engagement ends, client data in Decskill environments, laptops, backups and tools is returned or deleted as the contract requires. The Tech Lead records the confirmation.

## How we check

- The data inventory and classification are recorded in each project security record.
- Approvals for use of real data outside production are recorded, together with the deletion date.
- Encryption settings are part of the infrastructure code and visible in its review.
