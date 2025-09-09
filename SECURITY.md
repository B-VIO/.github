# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x     | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

**DO NOT** report security vulnerabilities through public GitHub issues.

Instead, please report them via email to: security@b-vio.org

You should receive a response within 48 hours. If for some reason you do not, please follow up via email.

Please include:
- Type of issue (e.g., buffer overflow, SQL injection, cross-site scripting)
- Full paths of source file(s) related to the issue
- Location of affected source code (tag/branch/commit or direct URL)
- Any special configuration required to reproduce
- Step-by-step instructions to reproduce
- Proof-of-concept or exploit code (if possible)
- Impact of the issue

## Security Features

### Violoop Security Model

- **Cryptographic Approval Chain**: Ed25519 signed DecisionEvents
- **End-to-End Encryption**: mTLS for all component communication
- **Hardware Isolation**: Separate security contexts for each component
- **Audit Trail**: Hash-chained event logs with tamper detection
- **Zero-Trust Architecture**: No implicit trust between components

## Preferred Languages

We prefer all communications to be in English.