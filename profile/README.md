<div align="center">

# ⚡ Rayos

### Seedless. Passkey-Native. Smart Wallets for Stellar.

*No seed phrases. No passwords. Just your face, fingerprint, or device PIN.*

[![Apache-2.0 License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Built on Stellar](https://img.shields.io/badge/Built%20on-Stellar%20%2F%20Soroban-7c3aed)](https://stellar.org)
[![Open Source](https://img.shields.io/badge/Open%20Source-100%25-22c55e)](https://github.com/Rayos-Org)

</div>

---

## 🎥 Watch the Demo

See Rayos in action! This demo video walks through the entire experience — from creating a passkey wallet to signing a gasless transaction, all without a single seed phrase.

[![Rayos Demo Video](https://img.youtube.com/vi/TBoJpv0-9N0/maxresdefault.jpg)](https://youtu.be/TBoJpv0-9N0)

---

## 🌟 What is Rayos?

Rayos is an **open-source smart wallet system** built on the [Stellar](https://stellar.org) blockchain — designed so that anyone, technical or not, can own and control their digital assets **without ever writing down a secret phrase**.

Traditional crypto wallets make you write down a "seed phrase" — a string of 12–24 random words that, if lost or stolen, means losing everything forever. **Rayos eliminates this entirely.**

Instead, your wallet is secured by the same technology that unlocks your phone:
- 🍎 **Face ID** (iPhone / Mac)
- 👆 **Touch ID** (fingerprint)
- 🪟 **Windows Hello** (face or PIN)

These are called **passkeys** — a modern, phishing-resistant standard already trusted by Apple, Google, and Microsoft. Rayos brings that same level of security to blockchain.

---

## 🔐 How It Works — Simply Put

```
You tap "Send"
  → Your device asks for Face ID / fingerprint
  → Your phone signs the transaction locally (your key never leaves your device)
  → The transaction is submitted on-chain via Stellar
  → Done. No passwords. No seed phrases. No browser extensions.
```

Beyond basic sending and receiving, Rayos supports:

| Feature | What it means for you |
|---|---|
| 🔒 **Spend Limits** | Set a daily maximum — no single transaction can drain your wallet |
| 🗝️ **Session Keys** | Let apps act on your behalf temporarily, within strict limits you define |
| 🛡️ **Guardian Recovery** | Designate trusted people or devices to help you recover access if you lose your phone |
| ⛽ **Fee Sponsorship** | Transaction fees are handled behind the scenes — no need to hold XLM just to pay gas |

---

## 📦 Repositories

Every repository in this organization is one piece of the same system, built to work together.

| Repository | What it does | Who it's for |
|---|---|---|
| [`wallet-contracts`](https://github.com/Rayos-Org/wallet-contracts) | The on-chain smart contracts — the core logic of your wallet living on Stellar | Rust / blockchain devs |
| [`wallet-sdk`](https://github.com/Rayos-Org/wallet-sdk) | TypeScript library to integrate Rayos wallets into any web or mobile app | App developers |
| [`relay-backend`](https://github.com/Rayos-Org/relay-backend) | The backend service handling fee sponsorship, session keys, and guardian recovery | Backend / infra devs |
| [`web-dashboard`](https://github.com/Rayos-Org/web-dashboard) | Browser smart wallet dashboard & `/admin` console ([rayos-web.vercel.app](https://rayos-web.vercel.app/)) | End users & operators |
| [`mobile-app`](https://github.com/Rayos-Org/mobile-app) | Native iOS & Android app *(Experimental / Alpha — Frozen pending SDK v0.3.0 parity)* | Early testers |
| [`demo-app`](https://github.com/Rayos-Org/demo-app) | Live passkey checkout showcase with 1-click wallet creation ([rayos-demo-app.vercel.app](https://rayos-demo-app.vercel.app/)) | Everyone |
| [`infra`](https://github.com/Rayos-Org/infra) | CI/CD pipelines, deployment configs, and environment management | DevOps / infra devs |
| [`docs`](https://github.com/Rayos-Org/docs) | The public developer documentation site | Everyone |

> **Not sure where to start?** Try [`demo-app`](https://github.com/Rayos-Org/demo-app) to see it live, or [`docs`](https://github.com/Rayos-Org/docs) to understand how it all fits together.

---

## 🛠️ Technology Stack

Rayos is built entirely with open-source tools, from the blockchain layer up to the UI.

| Layer | Technologies |
|---|---|
| **Smart Contracts** | Rust · Soroban (Stellar's smart contract platform) |
| **SDK & Frontend** | TypeScript · Next.js · Tailwind CSS · shadcn/ui |
| **Mobile** | React Native · Expo |
| **Backend** | Node.js · Neon (serverless Postgres) |
| **Deployment** | Vercel · GitHub Actions |

Every single dependency is open source — no black boxes, no proprietary lock-in.

---

## 🤝 Contributing

We welcome contributors of **all experience levels** — whether you're a seasoned Rust developer, a frontend engineer, or just getting started.

1. **Explore** — Browse the repos above and find one that matches your skills or interests.
2. **Read first** — Each repo has an `ARCHITECTURE.md` explaining its structure before you dive in.
3. **Find an issue** — Look for issues tagged `good first issue` for a friendly starting point.
4. **Follow the conventions** — See `CONTRIBUTING.md` for branch naming, commit style, and PR guidelines.

**Found a security vulnerability?** Please do **not** open a public issue. Follow the responsible disclosure process described in [`SECURITY.md`](https://github.com/Rayos-Org/.github/blob/main/SECURITY.md).

---

## 📄 License

All Rayos repositories use open-source licenses (`Apache-2.0` for contracts, infra, and docs; `MIT` for SDK, relay, dashboard, demo, and mobile). See each repository's `LICENSE` file for exact terms.

---

<div align="center">

*Building open, non-custodial wallet infrastructure for the Stellar ecosystem.*

**[Live Dashboard](https://rayos-web.vercel.app/) · [Demo](https://github.com/Rayos-Org/demo-app) · [Docs](https://github.com/Rayos-Org/docs) · [Security](https://github.com/Rayos-Org/.github/blob/main/SECURITY.md) · [Contributing](https://github.com/Rayos-Org/.github/blob/main/CONTRIBUTING.md)**

</div>
