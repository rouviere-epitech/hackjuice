# Forgotten Developer Backup

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Sensitive Data Exposure
- Difficulty: 4
- Points: 700
- Tags: Contraption, Good for Demos, Prerequisite
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed information disclosure via public backup archive.

## Vulnerability
information disclosure via public backup archive (CWE-200).
Affected components: public backup archive, public storage, and disclosure path.
Severity: high.

## Resolution
1. Enumerate the exposed public backup archive with the browser, curl, or a quick search.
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
