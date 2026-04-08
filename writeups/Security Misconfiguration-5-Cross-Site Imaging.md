# Cross-Site Imaging

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Security Misconfiguration
- Difficulty: 5
- Points: 1000
- Tags: Contraption
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed unsafe exposure or verbose debug configuration.

## Vulnerability
unsafe exposure or verbose debug configuration (CWE-16 / CWE-209).
Affected components: error handling, route exposure, and deployment configuration.
Severity: high.

## Resolution
1. Capture the request in Burp Suite or DevTools and identify the parameter that controls the trust decision.
2. Modify the image-handling misconfiguration and replay the request to test whether the backend enforces the expected check.
3. Confirm the backend accepts the bypass and exposes the flag path.
4. Save the working request or payload as the reproduction artifact.

## Risk
The misconfiguration can reveal internal implementation details and open a door to further compromise.

## Remediation
- Turn off verbose debug output and remove deprecated endpoints from production exposure.
- Harden routing, headers, and file-serving rules before deployment.
- Verify the same route no longer reveals internal details after the fix.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
