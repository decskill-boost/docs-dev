---
sidebar_position: 6
title: Reporting Incidents and Vulnerabilities
description: What to report, how to report it, and what to do in the first minutes
---

# Reporting Incidents and Vulnerabilities

A security event is anything that could affect the confidentiality, integrity or availability of our systems, our clients' systems or the data in them. **Report it immediately, even if you are not sure.** A false alarm costs a few minutes. A late report can cost far more. Nobody is blamed for reporting.

## What to report

- A secret, password or token exposed in a repository, chat, ticket, log or screenshot
- A lost or stolen laptop, phone or security key
- An MFA prompt you did not start, or signs that someone else used your account
- A phishing email you clicked, or one where you entered credentials
- Data sent to the wrong person, or made public by mistake
- Unexpected access, changes or behaviour in a system: unknown users, unexpected deployments, disabled logs
- A vulnerability found in a system we build or operate
- Malware or suspicious software on a device
- Production or personal data found where it should not be, such as a test environment, a laptop or a shared folder
- A supplier or client telling us about an incident that may affect us

## How to report

1. **Tell your Tech Lead** straight away. Do not wait for the next working day.
2. If it involves a **client system or client data**, follow the **client's incident procedure** and report it to the client's security team, as agreed in the [project security record](./tech-lead-responsibilities#project-security-record). The client's security team leads the response on its systems.
3. **Inform Decskill's Security Officer** through the security contact listed in the company's internal directory, so Decskill can support the client and meet its own obligations. For incidents on Decskill's own systems, devices or accounts, the Security Officer leads the response. If you cannot reach anyone, escalate to your manager.
4. If **personal data** may be involved, the Data Protection Officer is informed immediately ([Personal data breaches](#personal-data-breaches)).

Include what you know, and do not wait to have everything:

- what happened, and when you noticed it;
- which systems, data, accounts or clients may be affected;
- what you have already done;
- how to reach you.

## In the first minutes

| Do | Don't |
|----|-------|
| Report it | Wait until you are sure |
| Contain it if it is safe and simple: revoke a leaked token, disconnect a compromised laptop from the network | Investigate on your own beyond basic containment |
| Write down what you saw and did, with times | Delete logs, files, emails or commits. They are evidence. |
| Keep the information within the people handling the incident | Discuss it in public channels, with other clients, or on social media |
| Follow the instructions of whoever leads the response | Try to "hack back" or test the attacker's access |

## Severity

The client's security team confirms the severity of incidents on client systems. Decskill's Security Officer does so for incidents on Decskill's own systems, devices and accounts.

| Severity | Description | Examples |
|----------|-------------|----------|
| **Critical** | Confirmed compromise of production or of confidential or restricted data; major service outage | Attacker access to production, client data exfiltrated, ransomware |
| **High** | Likely compromise, or exposure of sensitive data or credentials with access to production | Production secret leaked, compromised developer account, personal data sent to the wrong client |
| **Medium** | Limited exposure with no evidence of misuse | Non-production secret leaked, lost encrypted laptop, vulnerability found before exploitation |
| **Low** | Security event with no real impact | Phishing reported without clicking, blocked attack attempts |

## How incidents are handled

```mermaid
flowchart TD
    A["Detect<br/>anyone notices<br/>something"] --> B["Report<br/>Tech Lead + client<br/>security team"]
    B --> C["Triage<br/>client security team<br/>sets severity, leads"]
    C --> N{"Personal data<br/>involved?"}
    N -->|"yes"| NOT["Inform DPOs<br/>within agreed deadlines"]
    N -->|"no"| D
    NOT --> D["Contain<br/>stop the damage:<br/>revoke, isolate, block"]
    D --> E["Eradicate<br/>remove the cause:<br/>patch, clean, rotate"]
    E --> F["Recover<br/>restore service,<br/>monitor closely"]
    F --> G["Post-incident review<br/>lessons and actions"]
```

- The **incident lead**, normally from the client's security team, coordinates the response, keeps a timeline of events and decisions, and communicates with the people involved. On Decskill's own systems, the Security Officer appoints the incident lead and the timeline is kept in an [incident report](/docs/security/templates#incident-report).
- The Decskill team **supports** the response: provides information about the code and the system, preserves evidence, and implements and deploys fixes.
- **Evidence** (logs, affected files, screenshots, commits) is preserved before systems are cleaned or rebuilt.
- Decskill's communication with the client is coordinated by the Project or Delivery Manager, not by individual team members.

## Personal data breaches

A personal data breach is any security incident that leads to personal data being lost, destroyed, changed, disclosed or accessed without authorisation.

- The **Data Protection Officer is informed immediately** of any suspected breach.
- When Decskill is the **processor**, we notify the client (the controller) **without undue delay**, within the deadline set in the contract or data processing agreement, with the information they need to meet their own obligations.
- When Decskill is the **controller**, the DPO assesses whether the supervisory authority must be notified, which must happen **within 72 hours** of becoming aware of the breach, and whether the affected people must be informed.
- Every breach is recorded, whether it was notified or not: what happened, the effects and the actions taken.

## Playbooks

### Leaked secret

Follow [What to do if a secret leaks](./secrets-management#what-to-do-if-a-secret-leaks): revoke first, report, check for misuse, clean up, prevent.

### Lost or stolen device

1. Report it immediately to the Security Officer and IT. If the device was provided by the client, report it to the client too, following their procedure.
2. IT locks or wipes the device remotely and revokes its sessions and certificates.
3. Change passwords and revoke tokens, SSH keys and cloud CLI sessions that were on the device.
4. The Tech Lead assesses which client code or data was on the device and informs the client if needed.

### Compromised account

1. Reset the password and revoke all sessions and tokens of the account.
2. Check and reset MFA methods.
3. Review the account's recent activity in the audit logs: sign-ins, repository access, changes, deployments.
4. Revert unauthorised changes and rotate any secret the account could read.

### Vulnerability in a system we deliver

1. Report it to the Tech Lead and the client's security team. Do not discuss it publicly.
2. Assess severity and whether it has been exploited, by checking the logs.
3. Inform the client as agreed, and fix it within the [fix timelines](./dependencies-and-vulnerabilities#fix-timelines). If it has been exploited, handle it as an incident.

## Reports from outside Decskill

If you are not part of Decskill and believe you have found a security vulnerability in a system we build or operate, please contact us through the [Decskill contact page](https://www.decskill.com/contact) and ask for the security team. Please give us reasonable time to fix the issue before disclosing it, and do not access or change data that is not yours.

## After an incident

- Every critical and high incident has a **post-incident review** within 10 working days. Medium incidents SHOULD have one.
- The review is **blameless**: it looks at what happened, why, and what would prevent it. It does not look for someone to blame.
- It records the timeline, root cause, impact, what went well, what did not, and **actions with owners and due dates**, using the [post-incident review template](/docs/security/templates#post-incident-review).
- Actions are tracked until closed. If the review shows that these guidelines need to change, a pull request is opened.

## How we check

- Every reported incident has a record: report, severity, timeline, actions and closure.
- Post-incident reviews and their actions are kept and followed up.
- Notifications to clients and authorities are recorded, with their dates.
