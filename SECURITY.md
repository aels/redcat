# Security Policy

## Supported versions

| Version | Supported |
|---|---:|
| 1.3.x | Yes |
| < 1.3 | No |

## Reporting a vulnerability

Use GitHub private vulnerability reporting:

<https://github.com/aels/redcat/security/advisories/new>

Do not open a public issue for a security vulnerability.

Include:

- affected version or commit;
- reproduction steps;
- expected and actual behavior;
- impact;
- whether exploitation requires local files, a malicious library skill, or operator action.

Do not include real credentials, unauthorized target data, third-party exploit traffic, or evidence from systems you are not authorized to test.

## Scope

This policy covers RedCat glue code, scripts, routing metadata, plugin manifests, and release packaging.

For vulnerabilities in an upstream library skill, report the issue to the upstream repository listed in `library/LINKS.tsv` or `NOTICE.md`.
Open a RedCat issue only if RedCat should remove, replace, or clearly mark that skill.

## Dual-use boundary

RedCat is a defensive and authorized-testing framework.
Reports that only ask for stronger offensive capability are enhancement requests, not security vulnerabilities.
