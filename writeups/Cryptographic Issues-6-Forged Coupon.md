# Forged Coupon

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Cryptographic Issues
- Difficulty: 5
- Points: 1350
- Tags: Good for Demos, Code Analysis
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed weak cryptography or forgeable token handling.

## Vulnerability
weak cryptography or forgeable token handling (CWE-327 / CWE-347).
Affected components: token format, encoding layer, and integrity check.
Severity: critical.

## Resolution
1. Inspect the token or ciphertext with CyberChef, jwt.io, or a small Python script.
2. Exploit the weak encoding or signature design until the hidden value becomes readable or forgeable.
3. Replay the recovered or forged value and confirm the challenge completes.
4. Save the decode chain or forgery helper as the artifact.

## Risk
Weak cryptography or reversible encoding can let an attacker forge trusted data or recover protected values.

## Remediation
- Use authenticated encryption or signed data formats for any trusted token or coupon value.
- Do not roll custom crypto or rely on reversible encodings for security decisions.
- Verify that tampering the token no longer works after remediation.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
