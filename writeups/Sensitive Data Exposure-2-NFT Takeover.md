# NFT Takeover

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Sensitive Data Exposure
- Difficulty: 2
- Points: 250
- Tags: Contraption, Good for Demos, Web3, With Coding Challenge
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed information disclosure via ownership metadata.

## Vulnerability
information disclosure via ownership metadata (CWE-200).
Affected components: ownership metadata, public storage, and disclosure path.
Severity: medium.

## Resolution
1. Enumerate the exposed ownership metadata with the browser, curl, or a quick search.
2. Open the returned file, log, archive, or metadata and look for the hidden clue or secret.
3. Reuse the recovered value in the intended flow and confirm the flag appears.
4. Save the file path, response, or extracted clue as evidence.

## Risk
The disclosure can expose private records, internal paths, or secrets that should not be public.

## Remediation
- Remove secrets from public files, logs, backups, and frontend bundles.
- Protect telemetry, exports, and metadata behind authenticated access.
- Add automated checks for exposed files and unauthenticated endpoints.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
