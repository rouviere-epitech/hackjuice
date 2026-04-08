# Privacy Policy

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Miscellaneous
- Difficulty: 1
- Points: 100
- Tags: Good Practice, Tutorial, Good for Demos
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed challenge-specific logic flaw.

## Vulnerability
challenge-specific logic flaw (logic flaw).
Affected components: challenge UI flow and hidden support endpoint.
Severity: low.

## Resolution
1. Inspect the application flow and identify the hidden trust boundary.
2. Use the weakness in policy page and linked assets to push the backend into the vulnerable state.
3. Confirm the flag appears once the bypass is accepted.
4. Save the key request, file, or script as the artifact.

## Risk
A hidden route or weak logic check can reveal private challenge data and support lateral abuse.

## Remediation
- Review hidden routes, support pages, and bulk-action endpoints before shipping them.
- Move sensitive helper content behind authorization or remove it entirely.
- Add a regression test around the same discovery path used here.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
