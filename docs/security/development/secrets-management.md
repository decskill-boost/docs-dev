---
sidebar_position: 4
slug: /security/secrets-management
title: Secrets Management
description: Storing, sharing and rotating credentials, and what to do when one leaks
---

# Secrets Management

A secret is any value that grants access or proves identity: passwords, API keys, access tokens, OAuth client secrets, private keys, certificates, connection strings, signing keys, webhook secrets, and encryption keys.

## Rules

### Storage

- Secrets MUST be stored in a **secret manager**: Azure Key Vault, AWS Secrets Manager, Google Secret Manager, HashiCorp Vault, or the pipeline platform's secret store.
- Secrets MUST NOT appear in source code, committed configuration files, container images, infrastructure code, logs, tickets, wikis, chat, email or screenshots.
- Each environment has **its own secrets**. A production secret is never reused in development or test.
- Production secrets are readable only by the services and pipelines that need them, and by as few people as possible.
- Prefer **managed identities** and workload identity federation, which need no stored secret at all.

### Sharing

- Share secrets between people only through the secret manager or the company password manager, with access limited to the people who need it.
- Never send secrets by email or chat, even "temporarily". If it happened, treat the secret as leaked.
- When a client provides credentials, ask them to use a secure channel. If they send them insecurely, store them properly and ask for rotation.

### Rotation

| Event | Action |
|-------|--------|
| Regular schedule | At least every 12 months, or as the client or provider requires. Automate rotation where the platform supports it. |
| Someone with access to a shared secret leaves | Rotate the secrets they could read |
| Suspected or confirmed leak | Revoke and rotate immediately |
| Certificate near expiry | Renew at least 30 days before expiry. Monitor expiry dates. |

### Ownership

- Each secret has an owner: the project, a named Tech Lead, or the client.
- Keep an inventory of the project's secrets (name, purpose, where stored, owner, rotation date) in the project security record, using the [secret inventory template](/docs/security/templates#secret-inventory). Never record the values themselves.

## In code

Read secrets from the environment or the secret manager at runtime. Do not hard-code them, not even defaults.

```javascript
// Bad
const apiKey = "sk_live_51H...";

// Good: injected at runtime by the platform
const apiKey = process.env.PAYMENTS_API_KEY;
if (!apiKey) throw new Error("PAYMENTS_API_KEY is not configured");
```

```csharp
// Good: Azure Key Vault with a managed identity, no secret needed to reach the vault
builder.Configuration.AddAzureKeyVault(
    new Uri($"https://{vaultName}.vault.azure.net/"),
    new DefaultAzureCredential());
```

## Local development

- Keep local secrets in a `.env` file (or user secrets for .NET) that is listed in `.gitignore`.
- Commit a `.env.example` with variable names and placeholder values only.
- Use development credentials with access to development resources only.

```bash
# .env.example – commit this file
DATABASE_URL=postgres://user:password@localhost:5432/app
PAYMENTS_API_KEY=replace-me
```

## What to do if a secret leaks

A secret is leaked if it was committed (even to a private repository, even if the commit was removed), pasted in chat or a ticket, shared with someone who should not have it, or found in logs.

```mermaid
flowchart TD
    A["Secret exposed"] --> B["1. Revoke or rotate it<br/>immediately"]
    B --> C["2. Report it<br/>Tech Lead + client<br/>security team"]
    C --> D["3. Check for misuse<br/>access logs of the<br/>affected system"]
    D --> E{"Signs of<br/>misuse?"}
    E -->|"yes"| F["Handle as a<br/>security incident"]
    E -->|"no"| G["4. Remove from history<br/>if in a repository"]
    F --> G
    G --> H["5. Fix the cause<br/>secret scanning, hooks,<br/>secret manager"]
```

1. **Revoke or rotate** the secret first. Removing the commit does not help: the secret has to be treated as known.
2. **Report** it to the Tech Lead and, when the secret gives access to client systems, to the client's security team following their procedure ([Reporting Incidents](./incident-reporting)). Decskill's Security Officer is also informed.
3. **Check** the access logs of the affected system for use of the secret since it was exposed.
4. **Clean up** after rotation: remove it from the repository history (for example with `git filter-repo`), the ticket or the chat.
5. **Prevent** a repeat: add the missing scanning, hooks or secret manager integration.

## How we check

- Secret scanning runs on every repository, and its alerts are closed with a reason.
- The project secret inventory shows owners and rotation dates.
- Secret manager audit logs show who read or changed each secret.
