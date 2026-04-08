# XXE Data Access

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: XXE
- Difficulty: 3
- Points: 450
- Tags: Danger Zone
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed XML external entity injection.

## Vulnerability
XML external entity injection (CWE-611).
Affected components: XML parser, entity resolver, and file access path.
Severity: medium.

## Resolution
1. Capture the request in Burp Suite or DevTools and identify the parameter that controls the trust decision.
2. Modify the XML entity expansion and replay the request to test whether the backend enforces the expected check.
3. Confirm the backend accepts the bypass and exposes the flag path.
4. Save the working request or payload as the reproduction artifact.

## Risk
XXE can expose local files or internal endpoints and sometimes pivot into broader server-side compromise.

## Remediation
- Disable external entity resolution in XML parsers.
- Prefer safer serialization formats unless XML is strictly required.
- Add a regression test that submits the same XXE payload.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
