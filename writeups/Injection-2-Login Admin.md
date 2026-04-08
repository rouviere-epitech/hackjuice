# Login Admin

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Injection
- Difficulty: 2
- Points: 250
- Tags: Tutorial, Good for Demos, With Coding Challenge
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed SQL or query injection on authentication input path.

## Vulnerability
SQL or query injection on authentication input path (CWE-89).
Affected components: query engine, login handler, and backend data access layer.
Severity: medium.

## Resolution
1. Capture the request in Burp Suite or DevTools and identify the parameter that controls the trust decision.
2. Modify the authentication input path and replay the request to test whether the backend enforces the expected check.
3. Confirm the backend accepts the bypass and exposes the flag path.
4. Save the working request or payload as the reproduction artifact.

## Risk
Injection can expose backend data, bypass authentication, or execute attacker-controlled query logic.

## Remediation
- Use parameterized queries or safe APIs instead of concatenating attacker-controlled strings.
- Treat login, export, and schema paths as high-risk sinks and test them separately.
- Add a regression test for the same payload family used here.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
