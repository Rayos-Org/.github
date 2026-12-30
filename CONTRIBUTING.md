# Contributing to Rayos

Thank you for helping build seedless, passkey-native smart wallets for Stellar.

## Getting Started

1. Pick an open issue (look for `good first issue` or `help wanted` across `Rayos-Org` repositories).
2. Read the repository's `README.md` and `docs/` before making changes.
3. Fork the repository, create a feature branch, and keep pull requests focused and well-tested.

## Development Standards

- **Commits:** Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`, `test:`, `docs:`).
- **Verification before PR:** Run the repository's CI checks locally before pushing:
  - `wallet-contracts`: `cargo fmt --all --check`, `cargo wasm-build`, `cargo clippy --all-targets -- -D warnings`, `cargo test --workspace`
  - TypeScript / Next.js repos: `pnpm tsc --noEmit`, `pnpm lint`, `pnpm test --run` (where configured), `pnpm build`
  - `docs`: `npm run build` (`onBrokenLinks: 'throw'`)
- **No mock data in production paths:** Never fake balances, transaction hashes, or on-chain checks in application code.
- **No secrets:** Never commit `.env` files, sponsor keys, or credentials.

## Code of Conduct

All contributors are expected to uphold our [Code of Conduct](CODE_OF_CONDUCT.md).
