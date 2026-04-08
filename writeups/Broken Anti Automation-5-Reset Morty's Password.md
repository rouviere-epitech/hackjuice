# Reset Morty's Password

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Broken Anti Automation
- Difficulty: 5
- Points: 1000
- Tags: OSINT, Brute Force, With Coding Challenge
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed anti-automation bypass.

## Vulnerability
anti-automation bypass (CWE-307 / CWE-799).
Affected components: CAPTCHA, rate limit, and replay-protection path.
Severity: high.

## Resolution
1. Capture the request in Burp Suite or DevTools and identify the parameter that controls the trust decision.
2. Modify the password reset or recovery flow and replay the request to test whether the backend enforces the expected check.
3. Confirm the backend accepts the bypass and exposes the flag path.
4. Save the working request or payload as the reproduction artifact.

## Risk
Weak bot controls can enable brute force, spam, scraping, and high-volume abuse.

## Remediation
- Keep server-side rate limits, CAPTCHA verification, and replay protection in the backend.
- Tie abuse controls to immutable server state instead of front-end checks only.
- Add a test that replays the same request repeatedly.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
