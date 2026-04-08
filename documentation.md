# Hack & Juice Documentation

## Scope

This document summarizes the OWASP Juice Shop challenges solved by the team.

The per-challenge write-ups are in the `writeups/` folder, one markdown file per solved challenge.

## Team Summary

- Rank: 7
- Score: 40650
- Members: William Rouviere, Ismael Lucas de Leyssac
- Solved flags recorded in the challenge list: 78

## Methodology Used For This Report

1. I parsed the challenge export and kept every entry marked as solved by the team.
2. I excluded the initial start instance from the flag count because it is only the CTF bootstrap entry.
3. I grouped the solved challenges by vulnerability family to make the documentation easier to review.
4. For each solved flag, I recorded the challenge name, score value, category, and tags.

## Solved Flags

### Broken Access Control
Unauthorized access to protected actions, records, or privileged features.

- Web3 Sandbox - 100 points - Web3, With Coding Challenge
- Admin Section - 250 points - Good for Demos, With Coding Challenge
- Five-Star Feedback - 250 points - no tags
- View Basket - 250 points - Tutorial, Good for Demos
- Forged Feedback - 450 points - Tutorial
- Forged Review - 450 points - With Coding Challenge
- Manipulate Basket - 450 points - no tags
- Easter Egg - 700 points - Shenanigans, Contraption, Good for Demos

### Sensitive Data Exposure
Information disclosure through public data, logs, backups, metadata, or exposed endpoints.

- Confidential Document - 100 points - Good for Demos, With Coding Challenge
- Exposed Metrics - 100 points - Good Practice, With Coding Challenge
- NFT Takeover - 250 points - Contraption, Good for Demos, Web3, With Coding Challenge
- Login MC SafeSearch - 250 points - Shenanigans, OSINT
- Meta Geo Stalking - 250 points - OSINT
- Visual Geo Stalking - 250 points - OSINT
- Exposed credentials - 250 points - no tags
- Access Log - 700 points - With Coding Challenge
- Forgotten Developer Backup - 700 points - Contraption, Good for Demos, Prerequisite
- Forgotten Sales Backup - 700 points - Contraption
- GDPR Data Theft - 700 points - no tags
- Misplaced Signature File - 700 points - Good Practice, Contraption
- Reset Uvogin's Password - 700 points - OSINT, With Coding Challenge
- Email Leak - 1000 points - no tags
- Leaked Access Logs - 1000 points - OSINT
- Login Amy - 450 points - OSINT

### XSS
Client-side script injection that can lead to session theft, redirection, or page manipulation.

- DOM XSS - 100 points - Tutorial, Good for Demos, With Coding Challenge
- Bonus Payload - 100 points - Shenanigans, Tutorial, With Coding Challenge
- Reflected XSS - 250 points - Tutorial, Danger Zone, Good for Demos
- Server-side XSS Protection - 700 points - Danger Zone

### Security Misconfiguration
Unsafe defaults, exposed internals, weak error handling, or poorly protected deployment surfaces.

- Error Handling - 100 points - Prerequisite
- Deprecated Interface - 250 points - Contraption, Prerequisite
- Cross-Site Imaging - 1000 points - Contraption

### Unvalidated Redirects
Redirect or allowlist logic can be bypassed to send users to attacker-controlled locations.

- Outdated Allowlist - 100 points - Code Analysis, With Coding Challenge
- Allowlist Bypass - 700 points - Prerequisite, With Coding Challenge

### Miscellaneous
Mixed logic issues, app-specific abuse paths, and challenge-specific behavior.

- Privacy Policy - 100 points - Good Practice, Tutorial, Good for Demos
- Score Board - 100 points - Tutorial, Code Analysis, With Coding Challenge
- Bully Chatbot - 100 points - Shenanigans, Brute Force
- Mass Dispel - 100 points - no tags
- Security Policy - 250 points - Good Practice

### Improper Input Validation
Malformed input, empty fields, encoded payloads, upload checks, or other validation bypasses.

- Repetitive Registration - 100 points - no tags
- Zero Stars - 100 points - no tags
- Missing Encoding - 100 points - Shenanigans
- Empty User Registration - 250 points - no tags
- Admin Registration - 450 points - With Coding Challenge
- Deluxe Fraud - 450 points - no tags
- Expired Coupon - 700 points - no tags
- Poison Null Byte - 700 points - Prerequisite
- Upload Size - 450 points - no tags
- Upload Type - 450 points - no tags

### Injection
Input is interpreted as code, query text, or a structured payload by the backend.

- Login Admin - 250 points - Tutorial, Good for Demos, With Coding Challenge
- Database Schema - 450 points - With Coding Challenge
- Login Bender - 450 points - Tutorial, With Coding Challenge
- Login Jim - 450 points - Tutorial, With Coding Challenge
- User Credentials - 700 points - With Coding Challenge

### Broken Authentication
Weak login, password reset, or session handling allows identity abuse.

- Password Strength - 250 points - Brute Force, Tutorial, With Coding Challenge
- Bjoern's Favorite Pet - 450 points - OSINT, With Coding Challenge
- GDPR Data Erasure - 450 points - no tags
- Login Bjoern - 700 points - Code Analysis
- Reset Bender's Password - 700 points - OSINT, With Coding Challenge
- Change Bender's Password - 1000 points - no tags
- Reset Bjoern's Password - 1000 points - OSINT, With Coding Challenge
- Two Factor Authentication - 1000 points - no tags
- Reset Jim's Password - 450 points - OSINT, With Coding Challenge

### Broken Anti Automation
Rate limits, CAPTCHA, and replay controls can be bypassed or abused.

- CAPTCHA Bypass - 450 points - Brute Force
- Extra Language - 1000 points - Brute Force
- Reset Morty's Password - 1000 points - OSINT, Brute Force, With Coding Challenge
- Multiple Likes - 1350 points - no tags

### Cryptographic Issues
Weak or misused cryptography leads to forgery, confidentiality loss, or integrity issues.

- Weird Crypto - 250 points - no tags
- Nested Easter Egg - 700 points - Shenanigans, Good for Demos
- Forged Coupon - 1350 points - Good for Demos, Code Analysis

### Security through Obscurity
Hidden assets or weak concealment are treated as security controls.

- Steganography - 700 points - Shenanigans
- Blockchain Hype - 1000 points - Contraption, Code Analysis, Web3, With Coding Challenge

### XXE
XML external entities can expose local files or internal resources.

- XXE Data Access - 450 points - Danger Zone

### Vulnerable Components
Outdated, unsafe, or tampered dependencies and supply-chain surfaces.

- Legacy Typosquatting - 700 points - no tags
- Vulnerable Library - 700 points - OSINT
- Frontend Typosquatting - 1000 points - no tags
- Supply Chain Attack - 1000 points - OSINT
- Unsigned JWT - 1000 points - no tags
- Kill Chatbot - 1000 points - Code Analysis

## High-Level Risk Assessment

Across the solved set, the dominant risks were:
- unauthorized access to protected functions and user data;
- information leakage through logs, backups, metadata, and public endpoints;
- authentication and password reset abuse;
- injection and client-side script execution;
- bypass of automation and anti-abuse controls.

These issues can lead to account takeover, data exposure, unauthorized purchases or modifications, reputational damage, and loss of trust in the platform.

## Recommended Remediations

- Enforce server-side authorization checks on every sensitive action.
- Validate and sanitize all user inputs, including uploads and encoded payloads.
- Harden authentication flows with strong password policy, secure reset tokens, and rate limiting.
- Remove sensitive information from logs, backups, debug endpoints, and public metadata.
- Keep dependencies and client-side libraries updated, and verify integrity for supply-chain sensitive components.
- Treat CAPTCHA and anti-automation measures as defense-in-depth only, not as the only control.
- Prefer secure defaults, least privilege, and explicit allowlists over hidden or obscured behavior.

## Notes

This document is intentionally metadata-based. The workspace files provide the solved challenge list and leaderboard, but not the original exploit transcripts. The descriptions above therefore summarize the security theme of each solved flag rather than claiming exact payloads or step-by-step exploitation details.

The exported workspace does not include per-member solve attribution, so the per-challenge writeups should be read as team-level reproduction notes that either member can explain and re-run.