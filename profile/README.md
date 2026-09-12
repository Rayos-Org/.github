# Rayos Organisation

**Seedless, passkey-native smart wallets for Stellar.**

Rayos builds open-source smart account infrastructure on Stellar/Soroban — wallets secured
by device passkeys (Face ID / Touch ID / Windows Hello) instead of seed phrases, with
on-chain spend limits, session keys, and guardian-based recovery.

This organization is dedicated entirely to this project — every repo below is part of one
coherent, open-source system.

---

### 📦 Repositories

| Repo | What it is |
|---|---|
| [`wallet-contracts`](https://github.com/Rayos-Org/wallet-contracts) | Soroban smart contracts — wallet, factory, and policy logic |
| [`wallet-sdk`](https://github.com/Rayos-Org/wallet-sdk) | TypeScript SDK for passkey signing and contract interaction |
| [`relay-backend`](https://github.com/Rayos-Org/relay-backend) | Fee sponsorship, session keys, guardian recovery, indexing |
| [`web-dashboard`](https://github.com/Rayos-Org/web-dashboard) | Web app for wallet management |
| [`mobile-app`](https://github.com/Rayos-Org/mobile-app) | React Native / Expo mobile app |
| [`demo-app`](https://github.com/Rayos-Org/demo-app) | End-to-end product demo built on the SDK |
| [`infra`](https://github.com/Rayos-Org/infra) | CI/CD, environments, deployment configs |
| [`docs`](https://github.com/Rayos-Org/docs) | Public developer documentation site |


---

### 🛠️ Built With

Rust · Soroban · TypeScript · Next.js · React Native · Expo · Tailwind CSS · shadcn/ui · Neon · Vercel

Every dependency in this project is open source, end to end — contracts to backend to UI.

---

### 🤝 Contributing

We welcome contributors of all experience levels.

1. Pick any repo above and read its `ARCHITECTURE.md` first — it explains structure,
   conventions, and where things live before you start reading code.
2. Check open issues labeled `good-first-issue` for a low-friction way in.
3. See each repo's `CONTRIBUTING.md` for setup and PR conventions.

Found a security issue? Please see `SECURITY.md` — do not open a public issue for
vulnerabilities.

---

### 📄 License

All Rayos repositories are released under the **Apache-2.0 License**.

---

<sub>Building open, non-custodial wallet infrastructure for the Stellar ecosystem.</sub>
