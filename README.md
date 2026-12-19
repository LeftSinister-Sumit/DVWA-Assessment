# DVWA: Vulnerability Assessment

Manual penetration test of Damn Vulnerable Web Application (DVWA), an intentionally vulnerable app built for security training. Tested in a local lab (Apache2 and MySQL on Linux).

## Summary

5 vulnerabilities found and exploited manually: 1 Critical, 2 High, 2 Medium. Overall risk: High.

## Findings

| ID | Finding | Category | Severity | CVSS | CWE |
|----|---------|----------|----------|------|-----|
| F-01 | SQL Injection (Blind) | A03 Injection | High | 8.1 | CWE-89 |
| F-02 | Stored XSS | A03 Injection | High | 7.4 | CWE-79 |
| F-03 | Cross-Site Request Forgery (CSRF) | A01 Broken Access Control | Medium | 6.5 | CWE-352 |
| F-04 | Command Injection | A03 Injection | Critical | 9.8 | CWE-78 |
| F-05 | Open HTTP Redirect | A01 Broken Access Control | Medium | 6.1 | CWE-601 |

## Highlights

- **Command injection to RCE:** executed OS commands through the ping utility, then bypassed the blacklist filters at Low, Medium and High security levels.
- **Blind SQL injection:** confirmed boolean-based injection and extracted the database name length manually.
- **CSRF:** built a malicious HTML page that silently changed the admin password.

## What each finding includes

Description, steps to reproduce, impact, remediation, and screenshot evidence.

## Methodology

- Security levels tested: Low, Medium, High
- Approach: white-box, with manual payload crafting and browser-based testing
- No automated scanners used; every finding was manually verified

## Tools

Burp Suite Community, Firefox DevTools, manual testing

## Report

[Full PDF report](DVWA_Report_SumitKumar.pdf)

## Disclaimer

This work was done in an isolated lab against an intentionally vulnerable application, for learning purposes only. Do not test systems you don't own or have written permission to test.
