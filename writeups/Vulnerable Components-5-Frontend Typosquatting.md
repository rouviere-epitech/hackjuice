# Frontend Typosquatting

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: Vulnerable Components
- Difficulty: 5
- Points: 1000
- Tags: none
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed unsafe third-party component trust.

## Vulnerability
unsafe third-party component trust (CWE-1104 / CWE-494).
Affected components: third-party package, dependency chain, and token verifier.
Severity: high.

## Resolution
1. Inspect the dependency surface with npm audit, the browser, or a token decoder.
2. Use the weakness in the frontend package dependency to reach the challenge state.
3. Confirm the vulnerable component behaves exactly as expected and exposes the flag.
4. Save the manifest, token, or audit output as evidence.

## Risk
Unsafe dependencies can enable remote compromise, token forgery, or supply-chain trust failure.

## Remediation
- Pin and review dependencies, then keep them patched with regular vulnerability scanning.
- Verify integrity for packages, tokens, and build inputs before trusting them.
- Add a check that would have caught the exact dependency or token flaw used here.

## Evidence
```bash
npm audit
```

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
