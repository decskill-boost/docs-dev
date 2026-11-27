---
sidebar_position: 6
slug: /security/security-testing
title: Security Testing
description: Which security tests run, when, and what blocks a merge or a release
---

# Security Testing

Security testing combines automated checks on every change, security tests written by the team, and independent testing before important releases.

## Types of security testing

| Test | What it finds | Tool examples | When |
|------|---------------|---------------|------|
| **Static analysis (SAST)** | Insecure code patterns: injection, weak crypto, hard-coded secrets | SonarQube / SonarCloud, CodeQL, Semgrep | Every pull request |
| **Dependency scanning (SCA)** | Known vulnerabilities and licence issues in libraries | Dependabot, Renovate, OWASP Dependency-Check, Snyk | Every pull request, and scheduled |
| **Secret scanning** | Credentials in code and history | GitHub secret scanning, Gitleaks | Every push |
| **Container and IaC scanning** | Vulnerable images, insecure infrastructure settings | Trivy, Checkov | Every build touching images or infrastructure |
| **Security unit and integration tests** | Broken authorisation, missing validation, regressions | The project's test framework | Every pull request |
| **Dynamic analysis (DAST)** | Runtime issues: headers, cookies, injection, misconfiguration | OWASP ZAP, Burp Suite | Before major releases of web applications, and SHOULD run regularly in test environments |
| **Penetration test** | What a skilled attacker can actually do | Independent testers | See [Penetration testing](#penetration-testing) |

## Quality gate

A pull request cannot be merged when:

- the build or tests fail;
- static analysis reports **new critical or high** findings;
- dependency scanning reports a **new critical or high** vulnerability that has a fix available;
- secret scanning detects a secret.

A finding can be dismissed only with a recorded reason (false positive, not reachable, accepted risk with exception). A reviewer other than the author confirms the dismissal.

Existing findings in legacy code are tracked as a backlog with due dates based on the [fix timelines](./dependencies-and-vulnerabilities#fix-timelines). New code must not add to it.

## Writing security tests

Automated tests SHOULD prove that security rules hold, especially the ones that are easy to break during refactoring.

- **Authorisation:** a user cannot read or change another user's or tenant's data; a normal user cannot call admin endpoints; an anonymous user is rejected.
- **Validation:** invalid, oversized and malicious input is rejected.
- **Authentication:** expired, tampered and wrongly signed tokens are rejected.
- **Abuse cases** written during requirements become test cases.

```javascript
describe("GET /invoices/:id", () => {
  it("returns 404 when the invoice belongs to another company", async () => {
    const invoice = await createInvoice({ companyId: "company-b" });
    const token = await loginAs({ companyId: "company-a" });

    const res = await request(app)
      .get(`/invoices/${invoice.id}`)
      .set("Authorization", `Bearer ${token}`);

    expect(res.status).toBe(404);
  });

  it("rejects requests without a token", async () => {
    const res = await request(app).get("/invoices/any-id");
    expect(res.status).toBe(401);
  });
});
```

## Penetration testing

| System | Penetration test |
|--------|------------------|
| Internet-facing, handling personal or confidential data | Before first go-live, after major changes, and at least once a year |
| Internet-facing, public information only | Before first go-live; afterwards based on risk |
| Internal systems | Based on risk and client requirements |

- Penetration tests are done by **independent testers**: an external company, or a team not involved in building the system.
- Who commissions and pays for the test is agreed with the client ([shared responsibility matrix](./tech-lead-responsibilities#shared-responsibility-matrix)). When the client runs it, the Tech Lead asks for the findings that concern our work.
- Testing requires **written authorisation** from the system owner, with scope, dates and contacts. Never test a system, ours or anyone else's, without it.
- Findings are tracked as vulnerabilities with the same fix timelines. Critical and high findings are retested after the fix.

## Testing environments

- Security testing runs in **test or staging** environments that mirror production.
- Testing production requires written approval from the system owner and must be coordinated with whoever operates it.
- Test environments never contain real personal data unless approved ([Data Protection](./data-protection#test-data)).

## Acceptance before release

Before a release reaches production:

- security acceptance criteria of the included stories are verified;
- the quality gate passed for all included changes;
- there are no open critical or high findings without an approved exception;
- DAST or penetration testing results are addressed when the release required them.

These items are part of the [release checklist](./checklists#release).

## How we check

- Pipeline runs show the scans and the quality gate result for every pull request.
- Dismissed findings show who dismissed them and why.
- Penetration test reports and the status of their findings are kept in the project security record.
