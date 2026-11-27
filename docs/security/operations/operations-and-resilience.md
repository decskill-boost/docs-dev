---
sidebar_position: 3
slug: /security/operations-and-resilience
title: Operations and Resilience
description: Backups, recovery, capacity, patching and keeping systems available
---

# Operations and Resilience

These rules apply when Decskill hosts or operates a system (*Build and run*). When the client operates it, the Tech Lead confirms with the client that each topic on this page is covered, and records who owns it ([Tech Lead Responsibilities](./tech-lead-responsibilities)).

## Backups

- Every system with data that cannot be rebuilt from code has **automated backups**.
- Backups are **encrypted**, stored in a **separate location** (another region, account or storage account), and protected from deletion by the same credentials that run the system (immutable or soft-delete backups).
- Retention follows the contract and legal requirements. Personal data in backups follows the same retention rules as the live data ([Data Protection](./data-protection)).
- Access to backups is restricted like access to production.

| Item | To define per system |
|------|----------------------|
| What is backed up | Databases, file storage, configuration that is not in code, secrets that cannot be recreated |
| Frequency | Based on the recovery point objective (RPO) |
| Retention | Contract and legal requirements |
| Location | Separate region or account from the primary system |
| Owner | Who monitors backup jobs and acts on failures |

## Restore tests

A backup that has never been restored is not a backup.

- Restores are **tested at least once a year**, and after significant changes to the data platform.
- The test restores to a non-production, isolated environment. It measures how long recovery takes and checks the data is complete.
- The result (date, scope, time taken, issues found) is recorded in the project security record, using the [restore test record](/docs/security/templates#restore-test-record).

## Recovery objectives

Agree with the client, for each system:

| Objective | Meaning | Example |
|-----------|---------|---------|
| **RPO** – recovery point objective | Maximum acceptable data loss, measured in time | 24 hours: daily backups are enough |
| **RTO** – recovery time objective | Maximum acceptable time to restore service | 8 hours: restore procedure must take less than that |

The backup frequency, the architecture (single zone, multi-zone, multi-region) and the recovery procedure must make these objectives achievable, and restore tests must confirm them.

## Disaster recovery

- A **recovery runbook** describes how to restore the system from scratch: infrastructure from code, data from backups, secrets, DNS and certificates, and validation steps.
- The runbook is stored where it can be reached even if the system and its cloud account are unavailable.
- Critical systems SHOULD run on more than one availability zone.
- The recovery procedure is exercised at least once a year, at least as a walkthrough.

## Patching

| Layer | Who | Timeline |
|-------|-----|----------|
| Application code and dependencies | Project team | [Fix timelines](./dependencies-and-vulnerabilities#fix-timelines) |
| Container base images | Project team | Rebuilt at least monthly, and on critical vulnerabilities |
| Operating systems and runtimes (VMs) | Platform owner | Security updates at least monthly; critical ones following the fix timelines |
| Managed services (PaaS) | Cloud provider, configured by the platform owner | Automatic updates and maintenance windows enabled |

Prefer managed services: they move patching to the provider.

## Capacity and availability

- Monitor resource usage (CPU, memory, storage, connections, quotas) and alert **before** limits are reached.
- Configure autoscaling or documented scaling procedures for systems with variable load.
- Protect public endpoints with rate limiting and, where available, DDoS protection from the cloud provider.
- Health checks must be cheap and must not depend on non-critical components, so a slow dependency does not take the whole service down.
- Monitor certificate and domain expiry.

## Runbooks

Each operated system SHOULD have runbooks for:

- deployment and rollback;
- restoring from backup;
- rotating secrets and certificates;
- scaling;
- the most likely failure scenarios, with their symptoms and fixes;
- who to contact on the client side and at the providers.

## How we check

- Backup job history and alerts in the platform.
- Restore test and recovery exercise records in the project security record.
- Patch and image rebuild history in the pipeline and the platform.
