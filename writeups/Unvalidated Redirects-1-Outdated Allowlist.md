# Outdated Allowlist

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Unvalidated Redirects
- Difficulty: 1
- Points: 100
- Tags: Code Analysis, With Coding Challenge
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed open redirect / allowlist bypass.

## Vulnerability
open redirect / allowlist bypass (CWE-601).
Affected components: redirect parameter and allowlist logic.
Severity: low.

## Resolution
1. Capture the request in Burp Suite or DevTools and identify the parameter that controls the trust decision.
2. Modify the challenge-specific component and replay the request to test whether the backend enforces the expected check.
3. Confirm the backend accepts the bypass and exposes the flag path.
4. Save the working request or payload as the reproduction artifact.

## Risk
Open redirects can support phishing, token leakage, and trust-boundary abuse during navigation flows.

## Remediation
- Use strict destination allowlists and canonicalize redirect targets before comparison.
- Reject relative or encoded bypass variants that point outside the approved set.
- Add tests for the bypass payload used in this challenge.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
