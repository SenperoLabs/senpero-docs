# Architecture Overview

Senpero is a self-custodial peer-to-peer crypto-to-fiat marketplace with on-chain escrow during active trades and moderator-reviewed disputes.

This page explains the main parts of the platform, how wallets and escrow work across networks, and the privacy and transparency features that matter to traders and partners.

---

## Platform Components

### Web application

- Marketplace for browsing offers, creating trades and managing accounts
- Wallet connections for EVM, Solana and Bitcoin/Arkade
- Trade pages with escrow status, chat, confirmation progress, payment instructions and dispute controls
- Vendor tools, notifications, analytics, rewards, tiers and account settings
- Help Center, legal pages, Transparency page and public AI-readable resources

### Platform services

- Offer, matching and instant-trade coordination, including split trades when enabled
- Trade lifecycle coordination, notifications and refund-status tracking
- Trade and support chat with private attachment access controls
- Moderation, evidence review, dispute handling, reports and support tickets
- Reputation, feedback, trust and block lists, tiers, referrals and rewards
- Analytics and operational dashboards for authorized staff

### Wallet layer

- **EVM wallets:** user-controlled wallets such as MetaMask, Rabby, Trust Wallet, OKX Wallet, Coinbase Wallet, Brave or WalletConnect for funding, approval and release actions.
- **Solana wallets:** Phantom or Solflare for funding and signing Solana trade actions.
- **Bitcoin L1 wallets:** UniSat, Xverse, OKX, Leather or Phantom for Bitcoin on-chain funding and withdrawals.
- **Arkade trading wallet:** a separate seed-backed wallet for Bitcoin trading, backed by a 12-word recovery phrase. Its data is stored encrypted in the browser and can be backed up with an encrypted account backup. The Arkade wallet signs Arkade spends, while the connected Bitcoin L1 wallet handles on-chain funding and withdrawals.
- **Lightning:** optional instant transfer rail into or out of the Arkade trading balance.

### On-chain escrow layer

Escrow rules depend on the network family:

| Network family | Escrow mechanism | Release and dispute authorization | Expiry and refunds |
|---|---|---|---|
| EVM | Smart-contract escrow | Seller release signature; dispute settlement requires arbiter and winning-party signatures | Tracked refund flow to recorded funders |
| Solana | Solana escrow programs | Seller release; dispute settlement requires platform and winning-party signatures | Permissionless timeout refund to recorded funders |
| Arkade / Bitcoin | Taproot tapscript escrow coordinated with an Arkade operator | Participant/winner signatures with arbiter and operator co-signing paths | Seller pre-signed refund when available, with seller-signed fallback |

EVM, Solana and Arkade escrow releases and dispute settlements require participant or winner authorization. No platform-only path can move escrowed funds on those escrows.

---

## Supported Networks

Senpero supports multiple network families through one marketplace experience. The live marketplace and the [Transparency page](https://senpero.com/transparency) show current availability and active deployment details.

- **EVM:** Ethereum, Arbitrum One, Optimism, Base, Polygon, BNB Smart Chain and Robinhood Chain
- **Solana**
- **Bitcoin / Arkade** with an optional **Lightning** transfer rail

Network availability, supported assets and payment methods can vary by offer, vendor and region.

---

## Trust Model

Senpero uses **self-custodial wallets with on-chain escrow and moderator-reviewed disputes**:

- Users trade from their own wallets; Senpero never holds user private keys or recovery phrases.
- During an active trade, crypto is locked by the selected network's escrow contract, program or tapscript.
- EVM, Solana and Arkade escrow paths require participant signatures to release funds or settle a dispute.
- Moderators review evidence and propose a dispute resolution, and the winning party must sign or claim the on-chain settlement before funds move.
- Expired funded trades use tracked refund flows. Where supported, timeout refund paths allow users to recover funds without platform cooperation.
- The Arkade trading wallet is created in the browser and backed by a recovery phrase. Users should back up the recovery phrase or save an encrypted account backup.
- Arkade trades depend on the selected Arkade operator for settlement.

The [Transparency page](https://senpero.com/transparency) lists active deployment addresses, plain-language authority descriptions, the network trust model, fee-governance information and responsible disclosure details.

---

## Transparency and Responsible Disclosure

The public [Transparency & Deployment Registry](https://senpero.com/transparency) page provides:

- Active deployment addresses for supported networks, linked to the relevant blockchain explorer
- Plain-language authority descriptions for each deployment
- The escrow trust model for each network family
- Fee-governance information with a link to the live Fees page
- Responsible disclosure and security contact information
- A link to this public documentation repository

The registry publishes public deployment information only. Sensitive operational configuration is not published.

Suspected vulnerabilities can be reported privately to [support@senpero.com](mailto:support@senpero.com). Security testing against production funds or other users is not permitted.

---

## Privacy and Security

### Wallet and key security

- EVM and Solana private keys remain in the user's wallet.
- Bitcoin L1 wallets remain under the user's control.
- The Arkade trading wallet seed is encrypted locally in the browser. Optional account backup encrypts the recovery phrase with a user passphrase before storing ciphertext.
- Senpero support never asks for a seed phrase, recovery phrase, private key, password or one-time code.

### Encryption at rest

- Trade chat messages, support chat messages, reported-message snapshots tied to trades, and private document attachments—including chat attachments, dispute evidence, report attachments and KYC documents—are encrypted at rest with AES-256-GCM.
- Private attachments are decrypted only through the authorized attachment service using short-lived signed links for document owners, trade participants and authorized moderators or reviewers.
- This is **not** end-to-end encryption. Authorized moderators and reviewers can access relevant content for trade, dispute, safety and compliance review.

### Risk and moderation controls

Senpero uses automated risk and moderation controls, including device and IP checks, registration limits, bot protection, contact-sharing detection, OCR moderation, progressive warnings, strikes and restrictions, and a dispute scoring analyzer to help identify suspicious activity.

### Account security

- Two-factor authentication (TOTP), OAuth/email sign-in and email verification
- Session and device controls
- Role-based access controls for platform operations

---

## Data and Compliance

- KYC is optional for basic browsing and trading. It is required for KYC-only offers, certain limits and rewards, and may be requested for vendor or higher-risk activity.
- Users must follow applicable laws and regulations in their jurisdiction.
- Fees, rates, limits and asset availability can vary and may change. Check the live Fees page and trade preview before confirming a trade.
- Senpero does not provide financial, investment or legal advice.

---

## Related Public Documentation

- [README](../README.md)
- [How Senpero Works](how-it-works.md)
- [AI & Public Machine-Readable Resources](ai.md)
- [Structured AI Knowledge](../ai/ai-knowledge.json)
- [Transparency & Deployment Registry](https://senpero.com/transparency)
- [Help Center](https://senpero.com/help)
