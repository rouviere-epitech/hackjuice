# Reset Bjoern's Password

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Broken Authentication
- Difficulty: 5
- Points: 1000
- Tags: OSINT, With Coding Challenge
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed predictable account recovery.

## Vulnerability
predictable account recovery (CWE-287 / CWE-620).
Affected components: password reset flow, recovery questions, identity verification.
Severity: high.

## Resolution
1. Capture the request in Burp Suite or DevTools and identify the parameter that controls the trust decision.
2. Modify the password reset or recovery flow and replay the request to test whether the backend enforces the expected check.
3. Confirm the backend accepts the bypass and exposes the flag path.
4. Save the working request or payload as the reproduction artifact.

## Risk
This can lead to account takeover, loss of session integrity, and unauthorized access to sensitive user data.

## Remediation
- Use server-side identity verification for resets, password changes, and factor enrollment.
- Strengthen session binding, rate limiting, and recovery-token validation.
- Add regression tests for the exact bypass path used here.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
