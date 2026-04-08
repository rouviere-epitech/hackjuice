# Flag Explanations

This file gives a short explanation for every solved flag from the Juice Shop challenge set.

## Web3 Sandbox

- Category: Broken Access Control
- Difficulty: 1
- Points: 100

A weak Web3 transaction or ownership check lets you alter the expected flow.

## Confidential Document

- Category: Sensitive Data Exposure
- Difficulty: 1
- Points: 100

A document is exposed through a predictable path or leak.

## DOM XSS

- Category: XSS
- Difficulty: 1
- Points: 100

A client-side DOM sink executes your payload in the browser.

## Error Handling

- Category: Security Misconfiguration
- Difficulty: 1
- Points: 100

The error response leaks stack or debug information.

## Outdated Allowlist

- Category: Unvalidated Redirects
- Difficulty: 1
- Points: 100

The redirect allowlist can be bypassed with a parser trick.

## Privacy Policy

- Category: Miscellaneous
- Difficulty: 1
- Points: 100

The policy page contains the clue or link needed for the flag.

## Repetitive Registration

- Category: Improper Input Validation
- Difficulty: 1
- Points: 100

Duplicate registration triggers the validation bug.

## Score Board

- Category: Miscellaneous
- Difficulty: 1
- Points: 100

The scoreboard page leaks a clue in its metadata or hidden references.

## Zero Stars

- Category: Improper Input Validation
- Difficulty: 1
- Points: 100

A boundary rating value bypasses the intended validation.

## Missing Encoding

- Category: Improper Input Validation
- Difficulty: 1
- Points: 100

A value is rendered without proper encoding.

## Exposed Metrics

- Category: Sensitive Data Exposure
- Difficulty: 1
- Points: 100

A monitoring endpoint is publicly reachable and leaks internal information.

## Bonus Payload

- Category: XSS
- Difficulty: 1
- Points: 100

An alternate payload variant bypasses the filter and executes anyway.

## Bully Chatbot

- Category: Miscellaneous
- Difficulty: 1
- Points: 100

The chatbot can be pushed into revealing the needed response.

## Mass Dispel

- Category: Miscellaneous
- Difficulty: 1
- Points: 100

A hidden mass-action branch exposes the flag when triggered correctly.

## Admin Section

- Category: Broken Access Control
- Difficulty: 2
- Points: 250

A privileged admin route is reachable once the authorization check is bypassed.

## NFT Takeover

- Category: Sensitive Data Exposure
- Difficulty: 2
- Points: 250

An NFT ownership or minting weakness lets you take over the asset flow.

## Deprecated Interface

- Category: Security Misconfiguration
- Difficulty: 2
- Points: 250

An older route still works and exposes the expected data.

## Empty User Registration

- Category: Improper Input Validation
- Difficulty: 2
- Points: 250

Blank registration fields are accepted when they should not be.

## Five-Star Feedback

- Category: Broken Access Control
- Difficulty: 2
- Points: 250

The feedback object can be rewritten so the request affects a different review target.

## Login Admin

- Category: Injection
- Difficulty: 2
- Points: 250

Injection or credential abuse leads to the admin login.

## Login MC SafeSearch

- Category: Sensitive Data Exposure
- Difficulty: 2
- Points: 250

OSINT reveals the identity clues needed to reach the account.

## Password Strength

- Category: Broken Authentication
- Difficulty: 2
- Points: 250

A weak password can be brute-forced.

## Reflected XSS

- Category: XSS
- Difficulty: 2
- Points: 250

The page reflects user input into HTML and executes the injected script.

## Security Policy

- Category: Miscellaneous
- Difficulty: 2
- Points: 250

The security policy page leaks a useful configuration clue.

## View Basket

- Category: Broken Access Control
- Difficulty: 2
- Points: 250

The basket identifier can be swapped to read another user basket.

## Weird Crypto

- Category: Cryptographic Issues
- Difficulty: 2
- Points: 250

Weak token or message handling makes forgery or decoding possible.

## Meta Geo Stalking

- Category: Sensitive Data Exposure
- Difficulty: 2
- Points: 250

Metadata leaks the location clue hidden in the file.

## Visual Geo Stalking

- Category: Sensitive Data Exposure
- Difficulty: 2
- Points: 250

Visual clues in the media are enough to identify the location.

## Exposed credentials

- Category: Sensitive Data Exposure
- Difficulty: 2
- Points: 250

Credentials are left in a file or response that should never have been public.

## Admin Registration

- Category: Improper Input Validation
- Difficulty: 3
- Points: 450

The signup flow can be manipulated to create an elevated account.

## Bjoern's Favorite Pet

- Category: Broken Authentication
- Difficulty: 3
- Points: 450

The pet name is discoverable through OSINT and used in the reset flow.

## CAPTCHA Bypass

- Category: Broken Anti Automation
- Difficulty: 3
- Points: 450

The anti-automation gate can be replayed or skipped.

## Database Schema

- Category: Injection
- Difficulty: 3
- Points: 450

The schema exposure reveals the backend structure needed for abuse.

## Forged Feedback

- Category: Broken Access Control
- Difficulty: 3
- Points: 450

The feedback payload can be forged so the server accepts an action from the wrong context.

## Forged Review

- Category: Broken Access Control
- Difficulty: 3
- Points: 450

The review payload can be forged by changing object references and ownership fields.

## GDPR Data Erasure

- Category: Broken Authentication
- Difficulty: 3
- Points: 450

The erasure workflow accepts the wrong target or can be abused.

## Login Amy

- Category: Sensitive Data Exposure
- Difficulty: 3
- Points: 450

OSINT identifies Amy and unlocks the login or reset path.

## Login Bender

- Category: Injection
- Difficulty: 3
- Points: 450

The login query can be manipulated to authenticate as Bender.

## Login Jim

- Category: Injection
- Difficulty: 3
- Points: 450

The login query can be manipulated to authenticate as Jim.

## Manipulate Basket

- Category: Broken Access Control
- Difficulty: 3
- Points: 450

Client-controlled basket values are accepted even though they should be server-side.

## Reset Jim's Password

- Category: Broken Authentication
- Difficulty: 3
- Points: 450

The flag is obtained by abusing login, reset, or session logic to impersonate or unlock an account.

## Upload Size

- Category: Improper Input Validation
- Difficulty: 3
- Points: 450

The upload size limit can be bypassed with a crafted request or file.

## Upload Type

- Category: Improper Input Validation
- Difficulty: 3
- Points: 450

The upload MIME or extension validation can be bypassed.

## XXE Data Access

- Category: XXE
- Difficulty: 3
- Points: 450

An XML entity is used to make the parser disclose data.

## Deluxe Fraud

- Category: Improper Input Validation
- Difficulty: 3
- Points: 450

The upgrade or purchase flow trusts client-controlled values.

## Access Log

- Category: Sensitive Data Exposure
- Difficulty: 4
- Points: 700

The access log contains a token or clue that should have stayed internal.

## Easter Egg

- Category: Broken Access Control
- Difficulty: 4
- Points: 700

A hidden route or asset chain reveals the final easter egg flag.

## Expired Coupon

- Category: Improper Input Validation
- Difficulty: 4
- Points: 700

An expired coupon can be replayed or revived.

## Forgotten Developer Backup

- Category: Sensitive Data Exposure
- Difficulty: 4
- Points: 700

An old backup exposes secrets or internal data.

## Forgotten Sales Backup

- Category: Sensitive Data Exposure
- Difficulty: 4
- Points: 700

A sales backup exposes hidden sensitive information.

## GDPR Data Theft

- Category: Sensitive Data Exposure
- Difficulty: 4
- Points: 700

The privacy/export workflow can be abused to pull another user's data.

## Legacy Typosquatting

- Category: Vulnerable Components
- Difficulty: 4
- Points: 700

A lookalike dependency or legacy package path is abused.

## Login Bjoern

- Category: Broken Authentication
- Difficulty: 4
- Points: 700

Code analysis reveals a login weakness or hidden secret.

## Misplaced Signature File

- Category: Sensitive Data Exposure
- Difficulty: 4
- Points: 700

A signature file is exposed in a location where it can be downloaded directly.

## Nested Easter Egg

- Category: Cryptographic Issues
- Difficulty: 4
- Points: 700

A chain of hidden clues leads to the final hidden object.

## Reset Bender's Password

- Category: Broken Authentication
- Difficulty: 4
- Points: 700

OSINT reveals the password-reset answer for Bender.

## Server-side XSS Protection

- Category: XSS
- Difficulty: 4
- Points: 700

The sanitizer can be bypassed with an encoding or HTML variant.

## Steganography

- Category: Security through Obscurity
- Difficulty: 4
- Points: 700

The flag is hidden inside a media file or metadata.

## User Credentials

- Category: Injection
- Difficulty: 4
- Points: 700

Exposed data or a weak check reveals usable credentials.

## Vulnerable Library

- Category: Vulnerable Components
- Difficulty: 4
- Points: 700

A known weak third-party library is the attack surface.

## Allowlist Bypass

- Category: Unvalidated Redirects
- Difficulty: 4
- Points: 700

A URL parsing edge case defeats the redirect validation.

## Reset Uvogin's Password

- Category: Sensitive Data Exposure
- Difficulty: 4
- Points: 700

OSINT provides the recovery clue needed to reset the account.

## Poison Null Byte

- Category: Improper Input Validation
- Difficulty: 4
- Points: 700

A null-byte style trick bypasses a file or extension check.

## Blockchain Hype

- Category: Security through Obscurity
- Difficulty: 5
- Points: 1000

The blockchain or contract logic leaks or trusts the wrong data.

## Change Bender's Password

- Category: Broken Authentication
- Difficulty: 5
- Points: 1000

The password-change flow trusts an insufficient check.

## Email Leak

- Category: Sensitive Data Exposure
- Difficulty: 5
- Points: 1000

A leaked email resource reveals the flag or the next clue.

## Extra Language

- Category: Broken Anti Automation
- Difficulty: 5
- Points: 1000

The language-selection logic can be abused to bypass a control.

## Frontend Typosquatting

- Category: Vulnerable Components
- Difficulty: 5
- Points: 1000

A typo-squatted frontend dependency exposes the weakness.

## Leaked Access Logs

- Category: Sensitive Data Exposure
- Difficulty: 5
- Points: 1000

Leaked logs reveal a restricted request, token, or path.

## Reset Bjoern's Password

- Category: Broken Authentication
- Difficulty: 5
- Points: 1000

OSINT plus password-reset logic reveals the account recovery weakness.

## Reset Morty's Password

- Category: Broken Anti Automation
- Difficulty: 5
- Points: 1000

OSINT and weak reset logic expose Morty's account.

## Supply Chain Attack

- Category: Vulnerable Components
- Difficulty: 5
- Points: 1000

A compromised package or dependency path is the issue.

## Two Factor Authentication

- Category: Broken Authentication
- Difficulty: 5
- Points: 1000

The 2FA step can be bypassed or short-circuited.

## Unsigned JWT

- Category: Vulnerable Components
- Difficulty: 5
- Points: 1000

A JWT can be altered because signature verification is weak.

## Cross-Site Imaging

- Category: Security Misconfiguration
- Difficulty: 5
- Points: 1000

A passive image-based request can trigger a state change.

## Kill Chatbot

- Category: Vulnerable Components
- Difficulty: 5
- Points: 1000

The bot termination path can be reached through code or API abuse.

## Forged Coupon

- Category: Cryptographic Issues
- Difficulty: 6
- Points: 1350

The coupon format can be altered so the backend accepts it.

## Multiple Likes

- Category: Broken Anti Automation
- Difficulty: 6
- Points: 1350

Repeated requests inflate the like counter.
