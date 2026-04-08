# Steganography

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Security through Obscurity
- Difficulty: 4
- Points: 700
- Tags: Shenanigans
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed security through obscurity.

## Vulnerability
security through obscurity (CWE-656).
Affected components: hidden asset, media file, or obscured route.
Severity: high.

## Resolution
1. Inspect the hidden asset with a file tool, browser view, or metadata extractor.
2. Recover the concealed value from the obscured content.
3. Use that value in the challenge flow and confirm the flag path opens.
4. Save the extracted file or lookup result as evidence.

## Risk
Relying on hidden location rather than real access control allows straightforward discovery and extraction.

## Remediation
- Do not rely on hidden paths as a security boundary.
- Protect sensitive data with real authorization, not just concealment.
- Remove any public artifact that can be enumerated in the same way as this challenge.

## Evidence
```bash
steghide extract -sf evidence.png
```

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
