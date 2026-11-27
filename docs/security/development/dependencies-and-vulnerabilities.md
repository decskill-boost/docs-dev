---
sidebar_position: 5
slug: /security/dependencies-and-vulnerabilities
title: Dependencies and Vulnerabilities
description: Choosing libraries, scanning them, and fixing vulnerabilities on time
---

# Dependencies and Vulnerabilities

Most of the code we ship was written by someone else: frameworks, libraries, container base images, pipeline actions. This page covers how we choose that code, how we keep track of its vulnerabilities, and how fast we fix them. The same timelines apply to vulnerabilities found in our own code.

## Choosing dependencies

Before adding a new dependency, check that it:

- is **needed**: a few lines of our own code may be safer than a package for a trivial task;
- is **maintained**: recent releases, active maintainers, issues answered;
- is **widely used** and comes from the **official registry** (npm, NuGet, Maven Central, PyPI, Packagist). Check the exact name, because typosquatted packages imitate popular ones;
- has **no known critical or high vulnerabilities**;
- has a **licence** compatible with the project and the client contract.

| Licence type | Examples | Use |
|--------------|----------|-----|
| Permissive | MIT, Apache-2.0, BSD-2/3-Clause, ISC | Allowed |
| Weak copyleft | LGPL, MPL-2.0, EPL | Allowed with care; check how it is linked and distributed |
| Strong copyleft | GPL, AGPL | Not allowed in client deliverables without written approval |
| No licence or unknown | – | Not allowed |

Significant new dependencies, such as a new framework, an authentication library or anything that handles cryptography, are discussed with the Tech Lead before adoption.

## Keeping the supply chain safe

- **Commit lockfiles** (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `packages.lock.json`, `poetry.lock`, `composer.lock`) and use them in the pipeline (`npm ci`, `yarn install --frozen-lockfile`).
- Pin versions. Avoid ranges that pull new major versions automatically.
- Install packages only from official registries or the client's approved mirror.
- Review install scripts of new packages. Disable them where possible (`npm ci --ignore-scripts`) if the project does not need them.
- Pin pipeline actions to a commit SHA ([Source Code and Repositories](./source-code-and-repositories#pipelines-cicd)).
- Use official, minimal base images (distroless, `-slim` or `-alpine`), pinned to a version or digest.
- Generate a **software bill of materials (SBOM)** for releases in CycloneDX or SPDX format when the client requires it. It SHOULD be generated for every production release.

## Scanning

The scanning tools are normally provided by the client ([Security Testing](./security-testing)). The team connects them to every repository and acts on their results. If the client has none, apply the [minimum fallback](./security-testing#when-the-client-has-no-security-tools).

| What | Common tools | When |
|------|---------------|------|
| Application dependencies | Dependabot, Renovate, `npm audit`, OWASP Dependency-Check, Snyk | Every pull request, and daily or weekly on the main branch |
| Container images | Trivy, Grype, registry scanning (ACR, ECR, Harbor) | Every image build, and continuously in the registry |
| Infrastructure as code | Checkov, Trivy, tfsec | Every pull request touching infrastructure |
| Runtimes and OS | Cloud provider recommendations, OS update tooling | Continuously, by the platform owner |

- Automated update pull requests (Dependabot or Renovate) SHOULD be enabled, grouped to keep noise low.
- Scans run in the pipeline and fail the build on new critical or high findings ([Security Testing](./security-testing#quality-gate)).

## Fix timelines

Vulnerabilities are fixed within these timelines, counted from when the vulnerability is known to us (alert, report or advisory):

| Severity | CVSS score | Fix in production within |
|----------|------------|--------------------------|
| **Critical** | 9.0 – 10.0 | 7 days |
| **High** | 7.0 – 8.9 | 30 days |
| **Medium** | 4.0 – 6.9 | 90 days |
| **Low** | 0.1 – 3.9 | Next planned maintenance, at most 180 days |

- A vulnerability that is **actively exploited** (for example, listed in the [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)) and **reachable** in our system is mitigated within **72 hours**, even if the full fix comes later.
- Severity can be adjusted after analysis, for example when the vulnerable function is never called. Record the reason in the alert or ticket.
- If the client contract defines other timelines, the stricter ones apply.
- If a timeline cannot be met, record an [exception](./overview#exceptions) with a mitigation and a new date before the deadline passes.

## Triage process

```mermaid
flowchart TD
    A["New alert<br/>scanner, advisory,<br/>report"] --> B["Tech Lead triages<br/>at least weekly"]
    B --> C{"Affects us?<br/>used and reachable"}
    C -->|"no"| D["Dismiss with reason<br/>recorded in the alert"]
    C -->|"yes"| E["Confirm severity<br/>and create ticket<br/>with due date"]
    E --> F{"Actively exploited<br/>and reachable?"}
    F -->|"yes"| G["Mitigate within 72h<br/>inform client<br/>security team"]
    F -->|"no"| H["Plan fix within<br/>timeline"]
    G --> H
    H --> I{"Can meet<br/>timeline?"}
    I -->|"yes"| J["Fix, test,<br/>release, close"]
    I -->|"no"| K["Record exception<br/>with mitigation<br/>and new date"]
    K --> J
```

- The Tech Lead triages new alerts **at least weekly**, together with the client's security team when it reviews the same findings. Critical alerts are looked at the same day.
- Every confirmed vulnerability has a ticket with its severity and due date.
- Dismissed alerts always have a reason ("not reachable", "false positive", "development dependency only").
- When the client owns the platform or runtime, the Tech Lead reports platform vulnerabilities to the client and records it.

## Supported versions

- Use only runtimes, frameworks, databases and operating systems that are **supported** (receiving security updates): Node.js LTS, supported .NET, Java LTS, Python and PHP versions, and so on.
- Track end-of-support dates for the project's stack in the project security record, and plan upgrades **before** support ends.
- Running an unsupported version requires an exception with compensating measures.

## Advisories

Tech Leads SHOULD subscribe to the security advisories of the project's main frameworks and platforms, through GitHub advisories, vendor mailing lists or release notes, so they hear about critical issues before scanners pick them up.

## How we check

- Dependency and image scanning results are visible in the repository platform and in pipeline runs.
- Vulnerability tickets show severity, due dates and closure dates.
- Exceptions for missed timelines are recorded in the project security record.
