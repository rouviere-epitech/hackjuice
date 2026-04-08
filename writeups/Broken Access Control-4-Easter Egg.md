# Easter Egg

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Broken Access Control
- Difficulty: 4
- Points: 700
- Tags: Shenanigans, Contraption, Good for Demos
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed broken authorization on a protected route.

## Vulnerability
broken authorization on a protected route (CWE-284 / CWE-639).
Affected components: protected route and authorization middleware.
Severity: high.

## Resolution
1. Capture the request in Burp Suite or DevTools and identify the parameter that controls the trust decision.
2. Modify the hidden route and replay the request to test whether the backend enforces the expected check.
3. Confirm the backend accepts the bypass and exposes the flag path.
4. Save the working request or payload as the reproduction artifact.

## Risk
This can expose customer data, mutate other users' records, and reveal administrative actions that should remain private.

## Remediation
- Enforce server-side authorization on every sensitive route and object lookup.
- Bind object references to the authenticated user instead of trusting client-provided identifiers.
- Add regression tests that replay the same request under a low-privilege session.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
