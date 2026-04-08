# Reflected XSS

- Members: William Rouviere, Ismael Lucas de Leyssac
- Category: XSS
- Difficulty: 2
- Points: 250
- Tags: Tutorial, Danger Zone, Good for Demos
- Reproducibility: Shared team walkthrough; either member can re-run this path.

## What Was Exploited
This challenge exposed cross-site scripting.

## Vulnerability
cross-site scripting (CWE-79).
Affected components: browser sink, template output, and client-side rendering path.
Severity: medium.

## Resolution
1. Trace the sink in browser DevTools and confirm where untrusted input is rendered.
2. Inject a payload into the reflected parameter and verify that it executes in the browser context.
3. Use the execution to trigger the flag-bearing state or callback.
4. Save the payload and response as evidence.

## Risk
A successful script injection can steal sessions, alter the page, or phish users inside the application context.

## Remediation
- Encode untrusted output, sanitize HTML, and keep a strict Content Security Policy.
- Avoid inserting raw user input into DOM sinks or templates.
- Add a test that submits the same payload used in the writeup.

## Notes
Summary of the expected path for this OWASP Juice Shop challenge. Captured requests are not included.
