# User Credentials

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Injection
- Difficulty: 4
- Points: 700
- Tags: With Coding Challenge
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed SQL or query injection on exposed secret or bundle.

## Vulnerability
SQL or query injection on exposed secret or bundle (CWE-89).
Affected components: query engine, login handler, and backend data access layer.
Severity: high.

## Resolution
1. Capture the request in Burp Suite or DevTools and identify the parameter that controls the trust decision.
2. Modify the exposed secret or bundle and replay the request to test whether the backend enforces the expected check.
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
