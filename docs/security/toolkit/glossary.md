---
sidebar_position: 3
slug: /security/glossary
title: Glossary
description: Security terms used in these guidelines
---

# Glossary

| Term | Meaning |
|------|---------|
| **Abuse case** | A user story written from an attacker's point of view, used to design and test defences. |
| **ADR** | Architecture decision record: a short document recording a design decision, its context and its consequences. |
| **Break-glass account** | An emergency account with high privileges, kept sealed and used only when normal access is unavailable. Its use is alerted and reviewed. |
| **CODEOWNERS** | A repository file that names who must review changes to specific paths. |
| **Controller / processor** | Under the GDPR, the controller decides why and how personal data is processed; the processor processes it on the controller's behalf. |
| **CSP** | Content Security Policy: a browser header that restricts where scripts, styles and other resources can be loaded from. |
| **CVSS** | Common Vulnerability Scoring System: a 0–10 score for the severity of a vulnerability. |
| **DAST** | Dynamic application security testing: testing a running application from the outside, as an attacker would. |
| **Defence in depth** | Using several independent layers of protection, so that one failure does not expose the system. |
| **DPO** | Data Protection Officer: the person responsible for advising on and overseeing personal data protection. |
| **Engagement model** | How Decskill works with a client on a project: Build, Build and run, or Embedded. Defines who owns each security topic. |
| **Exception** | An approved, time-limited deviation from a MUST rule, with compensating measures. |
| **IaC** | Infrastructure as code: defining infrastructure in versioned files (Terraform, Bicep, Helm) instead of manual changes. |
| **IDOR** | Insecure direct object reference: accessing another user's data by changing an identifier, because ownership is not checked. |
| **Just-in-time access** | Privileged access granted temporarily, on request, instead of permanently. |
| **Least privilege** | Giving people and systems only the access they need, for only as long as they need it. |
| **Managed identity** | An identity given to a cloud resource by the platform, so it can authenticate to other services without stored secrets. |
| **MFA** | Multi-factor authentication: signing in with something you know plus something you have or are. |
| **OIDC federation** | Letting a pipeline obtain short-lived cloud credentials using OpenID Connect, instead of storing long-lived keys. |
| **OWASP** | Open Worldwide Application Security Project: a non-profit that publishes the Top 10, ASVS and the Cheat Sheet Series. |
| **Penetration test** | An authorised, simulated attack by independent testers to find exploitable weaknesses. |
| **Personal data breach** | A security incident leading to personal data being lost, destroyed, altered, disclosed or accessed without authorisation. |
| **Project security record** | The set of short documents in each project that records security responsibilities, decisions and evidence. |
| **Prompt injection** | Content that contains instructions aimed at an AI model or agent, trying to make it act against its intended rules. |
| **Push protection** | A repository feature that blocks a push when it detects a secret in the commits. |
| **RPO** | Recovery point objective: the maximum acceptable data loss, measured in time. |
| **RTO** | Recovery time objective: the maximum acceptable time to restore a service. |
| **SAST** | Static application security testing: analysing source code for vulnerabilities without running it. |
| **SBOM** | Software bill of materials: the list of components and versions included in a release. |
| **SCA** | Software composition analysis: scanning dependencies for known vulnerabilities and licence issues. |
| **Secret** | Any value that grants access or proves identity: passwords, keys, tokens, certificates, connection strings. |
| **Secret manager** | A service that stores secrets securely and controls and logs access to them, such as Azure Key Vault or AWS Secrets Manager. |
| **SIEM** | Security information and event management: a platform that collects logs from many systems and raises security alerts. |
| **SOC** | Security operations centre: the team that monitors security alerts and responds to them, usually provided by the client or a specialised supplier. |
| **SSO** | Single sign-on: signing in once through a central identity provider to access many systems. |
| **SSRF** | Server-side request forgery: making a server send requests to destinations chosen by an attacker, often internal ones. |
| **STRIDE** | A threat categorisation: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. |
| **Supply chain** | Everything that goes into our software that we did not write: dependencies, base images, build tools and pipeline actions. |
| **Threat model** | A structured analysis of what can go wrong in a system and what is done about it. |
| **Trust boundary** | A point where data or control passes between parts of a system with different levels of trust, such as the internet and the API. |
| **WAF** | Web application firewall: a filter in front of a web application that blocks common attacks. |
