# Exposed credentials

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Sensitive Data Exposure
- Difficulty: 2
- Points: 250
- Tags: none
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed information disclosure via exposed secret or bundle.

## Vulnerability
information disclosure via exposed secret or bundle (CWE-200).
Affected components: exposed secret or bundle, public storage, and disclosure path.
Severity: medium.

## Resolution
1. Enumerate the exposed exposed secret or bundle with the browser, curl, or a quick search.
2. Open the returned file, log, archive, or metadata and look for the hidden clue or secret.
3. Reuse the recovered value in the intended flow and confirm the flag appears.
4. Save the file path, response, or extracted clue as evidence.

## Risk
Leaked files can expose secrets, tokens, and internal details that support further compromise and incident response.

## Remediation
- Remove secrets from public files, logs, backups, and frontend bundles.
- Protect telemetry, exports, and metadata behind authenticated access.
- Add automated checks for exposed files and unauthenticated endpoints.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
