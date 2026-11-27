---
sidebar_position: 2
slug: /security/third-parties-cloud-and-ai-tools
title: Third Parties, Cloud and AI Tools
description: Subcontractors, client environments, online services and AI coding assistants
---

# Third Parties, Cloud and AI Tools

Our projects depend on people and services outside the core team: subcontractors, client teams, cloud providers, SaaS tools and AI assistants. Each one can access our code or data, so each one is a security decision.

## Subcontractors and freelancers

- Subcontractors follow **these guidelines** in full, and the client's rules when they work on client systems.
- Before getting access, they sign a **confidentiality agreement**, and the client has agreed to the use of subcontractors where the contract requires it.
- They use **named accounts** with MFA, limited to the projects they work on, with an end date ([Access Management](./access-management)).
- Their access is removed when their assignment ends, following the [leaving a project](./checklists#leaving-a-project) checklist.
- Their code goes through the same review, scanning and testing as anyone else's. Outsourced work is not trusted more, or less, than internal work.
- The Tech Lead SHOULD include delivery and quality checks in the subcontracting arrangement: code ownership, the right to review and test, and the obligation to report security incidents.

## Working in client environments

In the *Embedded* model, or when using client systems:

- Follow the **client's security policies and procedures**. If they are stricter than ours, theirs apply. If they are weaker, we still apply ours to our own work.
- Use only the accounts, devices, VPNs and tools the client provides or approves.
- Do not move client code or data out of the client's environment, for example to personal devices, Decskill tools or online services, unless the client explicitly allows it.
- Report security incidents both through the client's process and to Decskill ([Reporting Incidents](./incident-reporting)).

## Cloud services and SaaS tools

- Client or confidential data is processed only in **approved services**: those contracted by Decskill or by the client for the project.
- Before using a new service for project work, check with the Tech Lead:
  - Does it store or process client data or code?
  - Where is the data stored (region), and who can access it?
  - Is there a business contract, or only consumer terms?
  - Does the client allow it? Personal data needs the client's approval of the provider as a sub-processor ([Data Protection](./data-protection#privacy-by-design)).
- Avoid "free online tools" for project data: JSON formatters, diff tools, converters, diagram tools, file sharing, paste sites. Use local or approved alternatives.
- Cloud accounts and subscriptions belong to the organisation (Decskill or the client), never to individuals. Billing and admin access are tied to organisation accounts.

## AI coding assistants

AI assistants (code completion, chat assistants, coding agents) are useful and allowed under these rules:

### Approved tools only

- Use only AI tools **approved by Decskill**, under **business or enterprise terms** that do not use our prompts or code for training and that define data retention.
- Check that the **client contract allows** AI assistants on the project. Some clients forbid them or allow only their own tools. Record the answer in the project security record.

### What not to share

- Never paste **secrets**, credentials or keys.
- Never paste **personal data** or **production data**.
- Never share client code or documents with tools the client has not approved.

### Treat output as untrusted

- AI-generated code is reviewed, tested and scanned like any other code. The author of the pull request is responsible for it, whoever or whatever wrote it.
- Check suggested dependencies exist and are the right ones. AI tools can invent package names, and attackers register them.
- Check that generated code does not reproduce licensed code incompatible with the project.

### Coding agents

- Agents that run commands or change files run with **developer-level permissions only**: never with production credentials or admin tokens.
- Review every change an agent proposes before it is committed. Agents do not merge to protected branches.
- Do not let agents process untrusted content (web pages, issues, emails) and then act with broad permissions without review, because that content can contain instructions aimed at the agent (prompt injection).

## Building AI features

When a product we build uses large language models:

- Treat model output as **untrusted input**: validate and encode it before using it in queries, commands, HTML or decisions.
- Protect against **prompt injection**: separate instructions from user content, restrict what tools the model can call, and require confirmation for sensitive actions.
- Do not send more data to the model than needed, and only to providers approved for that data.
- Log and monitor usage, and set limits to control cost and abuse.
- Follow the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/).

## Open source

- Contributing to open-source projects on company time, or publishing internal code as open source, needs Tech Lead approval. If client code or knowledge is involved, the client's written permission is also needed.
- Never publish code, configuration or examples that contain client names, internal hostnames, data or secrets.

## How we check

- Subcontractor confidentiality agreements and access records are kept with the project.
- The project security record states which AI tools and cloud services the client has approved.
- Pull request reviews apply equally to all code, whatever its origin.
