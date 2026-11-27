---
sidebar_position: 3
slug: /security/workstations-and-remote-work
title: Workstations and Remote Work
description: Protecting the laptops, accounts and places where we write code
---

# Workstations and Remote Work

A developer's laptop holds source code, credentials, tokens and sometimes client data. It is often the easiest way into a project. These rules apply wherever you work: the office, home, a client site or while travelling.

## Devices

- Use **company-managed devices**, or devices provided by the client, for project work. Personal devices are not used to access client code or data unless the client and Decskill have both approved it.
- **Full-disk encryption** is enabled (BitLocker, FileVault, LUKS).
- The **screen locks automatically** after at most 5 minutes of inactivity, and you lock it manually whenever you step away.
- The operating system, browsers and development tools receive **security updates** promptly. Do not postpone restarts for weeks.
- Endpoint protection (antivirus or EDR) provided by the company or the client stays enabled.
- Local administrator rights are used only when needed.
- Lost or stolen devices are reported **immediately** as a security incident ([Reporting Incidents](./incident-reporting)), so access can be revoked and the device wiped.

## Accounts and credentials on the device

- Use the company password manager. Do not store passwords in browsers on shared machines, text files or notes.
- Protect SSH keys with a passphrase, or use keys stored in hardware or the operating system's secure enclave.
- Personal access tokens and cloud CLI credentials are scoped and time-limited. Sign out of cloud CLIs you are not using.
- Do not keep production credentials on your laptop.

## Development tools

- Install tools, IDE extensions and packages only from official sources. Extensions can read your code and credentials, so keep them to what you use.
- Keep containers and local services bound to `localhost` unless they need to be reached from elsewhere.
- Do not disable security features (TLS verification, firewall, endpoint protection) to make something work. Ask for help instead.

## Working remotely

- Use the **VPN** or zero-trust access required by the company or the client to reach internal systems.
- Avoid untrusted public Wi-Fi for project work. Use a mobile hotspot or the VPN.
- Make sure others cannot see your screen or hear confidential calls, especially in public places. Use a privacy filter when travelling.
- Do not leave devices unattended in cars, cafés or hotel rooms.

## Clean desk and screen

- Do not leave confidential documents, notes with credentials, or unlocked screens unattended.
- When sharing your screen, close what others should not see: other clients' work, chats, password managers and terminals with secrets.

## Phishing and social engineering

- Be suspicious of unexpected messages asking for credentials, MFA approvals, payments or urgent action, even when they seem to come from colleagues or the client.
- Never approve an MFA request you did not start. Report it, because it means someone has your password.
- Verify unusual requests through a second channel: call the person on a known number.
- If you clicked a suspicious link or entered credentials, report it immediately. Reporting quickly matters far more than having made the mistake.

## Leaving a project or the company

- Delete client code and data from your devices.
- Return company and client devices.
- Hand over any credentials, documentation or knowledge the team still needs. Do not take copies.
