# Privacy Policy — Pinace Wallet

**Last updated:** June 19, 2026

## What Pinace Wallet does

Pinace Wallet is a Chrome extension that manages Sui blockchain private keys and delegates trading permissions to AI agents via on-chain smart contracts.

## Data we store

- **Encrypted private key:** Your wallet private key is encrypted with AES-256-GCM using a password you choose. It is stored locally in `chrome.storage.local` on your device only.
- **Wallet preferences:** Lock state, account address, and agent bindings are stored locally.

## Data we do NOT collect

- We do not collect names, emails, IP addresses, or any personal information.
- We do not track browsing history or user activity.
- We do not use analytics, telemetry, or third-party tracking services.
- No data is sent to our servers.

## Network connections

The extension connects to:

- **Sui blockchain RPC nodes** (fullnode.testnet.sui.io, fullnode.mainnet.sui.io) to submit transactions and query balances.
- **Pinace indexer API** to display agent status and transaction history.

These connections transmit only blockchain-related data (transaction bytes, public addresses). No personal data is included.

## Third-party sharing

We do not sell, transfer, or share any user data with third parties.

## Security

- Private keys are encrypted before storage and never leave your device unencrypted.
- The wallet auto-locks after 30 minutes of inactivity.
- Transaction signing requires explicit user approval via a confirmation popup.

## Your control

- You can export your private key at any time from Settings.
- You can reset (delete) your wallet data at any time from Settings.
- Uninstalling the extension removes all stored data.

## Contact

For questions about this policy, open an issue at: https://github.com/pinace-wallet

## Changes

We may update this policy. Changes will be reflected in the "Last updated" date above.
