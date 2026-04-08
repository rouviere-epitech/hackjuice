# Admin Registration

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Improper Input Validation
- Difficulty: 3
- Points: 450
- Tags: With Coding Challenge
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed validation bypass on role field in registration.

## Vulnerability
validation bypass on role field in registration (CWE-20).
Affected components: role field in registration, request parser, and business rule checks.
Severity: medium.

## Resolution
1. Capture the request in Burp Suite or DevTools and identify the parameter that controls the trust decision.
2. Modify the role field in registration and replay the request to test whether the backend enforces the expected check.
3. Confirm the backend accepts the bypass and exposes the flag path.
4. Save the working request or payload as the reproduction artifact.

## Risk
Malformed input can break business rules, corrupt order state, or enable file-handling abuse.

## Remediation
- Validate all business-critical fields on the server side and never trust client-side constraints alone.
- Apply explicit type, size, and format checks before processing uploads, coupons, and registration data.
- Add tests for the malformed request used in this writeup.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
