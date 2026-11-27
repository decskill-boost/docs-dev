---
sidebar_position: 4
slug: /security/logging-and-monitoring
title: Logging and Monitoring
description: What to log, what never to log, and how we detect problems
---

# Logging and Monitoring

Logs let us detect attacks, investigate incidents and prove what happened. They are only useful if the right events are logged, logs are protected, and someone looks at the alerts.

## What to log

Applications MUST log these security events:

| Event | Examples |
|-------|----------|
| Authentication | Successful and failed logins, logouts, MFA failures, password resets, account lockouts |
| Authorisation failures | Access denied to a resource or function |
| Privileged actions | Admin operations, impersonation, configuration changes |
| Account and permission changes | User created, deleted or disabled; role or permission granted or removed |
| Sensitive data access | Exports, bulk reads, access to restricted records |
| Input validation failures | Rejected requests that suggest probing (repeated, malformed or malicious input) |
| Security-relevant errors | Token validation failures, signature mismatches, unexpected exceptions |
| System events | Start and stop, configuration loaded, failures of security controls (for example, the secret manager being unreachable) |

## What each entry contains

- **When:** UTC timestamp with timezone, for example `2026-11-27T10:15:30.123Z`
- **Who:** user or service identifier (an ID, not a name or email)
- **From where:** source IP address, user agent, client application
- **What:** the action or event type, and the target resource
- **Result:** success or failure, with a reason code
- **Correlation:** a request or trace ID to follow a request across services

Use **structured logs** (JSON) so they can be searched and alerted on.

```json
{
  "timestamp": "2026-11-27T10:15:30.123Z",
  "level": "warn",
  "event": "authz.denied",
  "userId": "u_8f3a21",
  "resource": "invoice",
  "resourceId": "inv_29481",
  "action": "read",
  "sourceIp": "203.0.113.24",
  "correlationId": "c1e0f6b2-4d5a-4b8e-9a77-0b6f1c2d3e4f"
}
```

## Never log

- Passwords, even wrong ones
- Tokens, API keys, session IDs, authorisation headers, cookies
- Private keys, connection strings, secrets of any kind
- Payment card numbers and bank details
- Personal data beyond what is needed to identify the actor. Never log special category data.
- Full request or response bodies of endpoints that handle personal or sensitive data

Configure **redaction** in the logging library rather than relying on every developer to remember:

```javascript
import pino from "pino";

const logger = pino({
  redact: {
    paths: [
      "req.headers.authorization",
      "req.headers.cookie",
      "*.password",
      "*.token",
      "*.iban",
    ],
    censor: "[REDACTED]",
  },
});
```

Also protect against **log injection**: structured logging handles this. If plain text must be used, strip line breaks from user input before logging it.

## Protecting logs

- Logs are sent to a **central platform** (Azure Monitor / Application Insights, AWS CloudWatch, Elastic, Grafana Loki, Datadog), not only kept on servers.
- Access to logs is restricted to the people who need it. Production logs can contain personal data and are protected as Confidential.
- Logs cannot be changed or deleted by the application or the people whose actions they record.
- Clocks are synchronised (NTP, or the cloud provider's time service), so events from different systems can be put in order.

## Retention

| Logs | Minimum retention |
|------|-------------------|
| Security events and audit logs | 12 months, unless the contract or law requires otherwise |
| Application and diagnostic logs | As defined per project, typically 30 to 90 days |

Retention periods are agreed with the client and recorded in the project security record. Logs containing personal data are not kept longer than needed.

## Monitoring and alerting

Logs that nobody looks at do not detect anything. **Security monitoring** (a SOC or a SIEM, and the people who respond to its alerts) is normally provided by the client. Our part is to make sure the application emits the events they need, and that every system we operate has someone responding to its alerts.

Each operated system has alerts for at least:

- spikes in failed logins or MFA failures;
- spikes in authorisation failures, or one user hitting many different resource IDs;
- use of admin, break-glass or service accounts outside normal patterns;
- error rate (5xx) and latency above normal;
- security control failures (secret manager unreachable, certificate expiry approaching);
- disabled or failed backups;
- unexpected changes to infrastructure, permissions or network rules (from cloud audit logs).

```mermaid
flowchart LR
    APP["Applications<br/>structured logs"] --> C["Central log<br/>platform"]
    CLOUD["Cloud audit logs<br/>infrastructure,<br/>identity"] --> C
    PIPE["Pipelines<br/>deployments"] --> C
    C --> R{"Alert rules"}
    R -->|"alert"| ON["On-call / owner<br/>named per system"]
    ON --> TRI{"Incident?"}
    TRI -->|"yes"| INC["Incident process"]
    TRI -->|"no"| TUNE["Close, tune rule<br/>if noisy"]
```

- Every alert goes to a **named owner** or on-call rotation, with agreed response hours. Alerts to an unmonitored mailbox do not count.
- Noisy alerts are tuned, not ignored.
- When the client runs monitoring, the Tech Lead confirms what is monitored and who responds, and makes sure our application emits the events they need.

## How we check

- Logging and redaction configuration is part of the code and reviewed in pull requests.
- Alert rules and their recipients are defined in code or documented in the project security record.
- Retention settings are visible in the log platform configuration.
