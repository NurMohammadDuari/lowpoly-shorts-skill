# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| `main` (latest) | ✅ |
| Older commits | ❌ |

This repository contains documentation and skill instructions. It ships no
executable service, but the guidance can still cause harm if it is wrong (for
example, an install command that runs untrusted code). We treat those reports
seriously.

## Reporting a vulnerability

**Please do not open a public issue for security problems.**

Report privately through GitHub's private vulnerability reporting:

<https://github.com/NurMohammadDuari/lowpoly-shorts-skill/security/advisories/new>

Include:

- what is affected (file, section or command),
- how to reproduce it,
- the impact you expect,
- any suggested fix.

You can expect an acknowledgement within **72 hours** and a status update within
**7 days**. If the report is valid we will fix it, credit you unless you prefer
to stay anonymous, and publish an advisory.

## Scope

In scope:

- Dangerous or misleading install and setup commands.
- Instructions that could leak credentials, tokens or personal data.
- Links to malicious downloads or impersonating domains.
- Shader or code samples with a real security impact.

Out of scope:

- Vulnerabilities in Claude Code, Three.js, HyperFrames, ffmpeg or any other
  third-party tool — report those to the upstream project.
- Issues that require the user to run untrusted code they added themselves.
- Missing licence headers on third-party assets.

## Safe harbour

We will not pursue or support legal action against researchers who:

- make a good-faith effort to avoid privacy violations and service disruption,
- only interact with accounts they own or have permission to test,
- report findings privately and give us reasonable time to fix them before
  public disclosure.
