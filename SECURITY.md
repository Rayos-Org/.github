# Security Policy

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

If you discover a security vulnerability in any Rayos repository (`wallet-contracts`, `wallet-sdk`, `relay-backend`, `web-dashboard`, `demo-app`, `mobile-app`, or `infra`), report it privately via:

- **GitHub Security Advisories:** Open a private advisory in the affected repository (`Security -> Advisories -> Report a vulnerability`), or
- **Email:** `security@rayos.org`

Please include:
1. Affected repository, contract, or endpoint
2. Clear reproduction steps or proof-of-concept
3. Potential impact assessment

We aim to acknowledge reports within **48 hours** and coordinate remediation before public disclosure.

## Scope & Environments

- **In scope:** Soroban contracts (`wallet`, `policy`, `factory`), WebAuthn/P-256 verification logic, `relay-backend` sponsorship & recovery endpoints, `/admin` auth/session handling, and `@rayos/wallet-sdk`.
- **Testnet posture:** All public deployments currently target **Stellar Testnet**. Independent contract audits and formal threat-model sign-off are required prior to any mainnet deployment.
