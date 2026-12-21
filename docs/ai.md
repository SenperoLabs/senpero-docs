# AI & Public Machine-Readable Resources

Senpero publishes machine-readable public information for AI assistants, search engines, agents and developers who want accurate information about the platform.

---

## Available Resources

- AI information page: https://senpero.com/ai
- LLM overview: https://senpero.com/llms.txt
- Extended LLM documentation: https://senpero.com/llms-full.txt
- Structured knowledge JSON: https://senpero.com/ai-knowledge.json
- AI plugin manifest: https://senpero.com/.well-known/ai-plugin.json
- AI/RAG content index: https://senpero.com/ai-index.json
- Structured content manifest: https://senpero.com/docs.json

---

## What These Resources Cover

The public resources describe:

- Senpero's self-custodial P2P marketplace and supported network families
- How on-chain escrow, release, disputes and refunds work across EVM, Solana and Bitcoin/Arkade
- Wallet roles, including the Bitcoin L1 wallet, the Arkade trading wallet and the optional Lightning rail
- KYC requirements by offer and feature
- Fee structure, discounts, rebates and live fee links
- Privacy, encryption-at-rest and moderation practices
- Links to the live Fees, KYC, Transparency, Help Center and legal pages

---

## About Senpero

Senpero is a self-custodial peer-to-peer crypto-to-fiat marketplace. Users trade from their own EVM, Solana or Bitcoin wallets, with crypto locked in on-chain escrow during active trades and disputes reviewed by platform moderators.

### Escrow and settlement

- EVM trades use smart-contract escrow; Solana trades use Solana escrow programs; Bitcoin trades settle on Arkade using tapscript escrow coordinated with an Arkade operator.
- EVM, Solana and Arkade escrows require participant or winner authorization for release and dispute settlement.
- Solana expiry refunds can be claimed permissionlessly after the deadline. Expired funded trades across networks move to `EXPIRED` with a separate refund status.
- Lightning is an optional rail for moving funds into or out of an Arkade trading balance. There is no separate Lightning balance, and Bitcoin trades settle on Arkade.

### Fees and KYC

- Platform commission is configured dynamically. Current rates, trading-pair overrides, network costs and examples are shown on https://senpero.com/fees and in the trade preview.
- Available discounts can include XP tiers, Premium, Founding/VIP benefits, coupons and first-trade promotions. Eligible trading-fee rebates have programme caps, thresholds, vesting and other terms.
- KYC is optional for basic browsing and trading. It is required for KYC-only offers, certain limits and rewards, and may be requested for vendor or higher-risk activity.

### Security and privacy

- Users control their own wallets and keys. Senpero never holds user private keys or recovery phrases.
- The Arkade trading wallet is backed by a 12-word recovery phrase and stored encrypted in the browser, with optional encrypted account backup.
- Trade and support chat messages, reported-message snapshots and private document attachments—including chat attachments, dispute evidence, report attachments and KYC documents—are encrypted at rest with AES-256-GCM.
- Private attachments are accessed through short-lived signed links by document owners, trade participants and authorized moderators or reviewers. This is not end-to-end encryption.
- Risk and moderation controls include device and IP checks, registration limits, bot protection, contact-sharing detection, OCR moderation, warnings, strikes, restrictions and a dispute scoring analyzer.

### Transparency

The [Transparency & Deployment Registry](https://senpero.com/transparency) lists active deployment addresses, plain-language authority descriptions, the network trust model, fee-governance information and responsible disclosure details.

---

## Data Freshness

Platform rates, asset and network availability, limits and legal terms can change. The live pages are the primary source for current information:

- Fees: https://senpero.com/fees
- KYC: https://senpero.com/kyc
- Transparency: https://senpero.com/transparency
- Help Center: https://senpero.com/help
- Terms and Conditions: https://senpero.com/terms-and-conditions
- Privacy Policy: https://senpero.com/privacy-policy
- Cookies Policy: https://senpero.com/cookies-policy

---

## Public Knowledge File

This repository includes a static public knowledge file at [`ai/ai-knowledge.json`](../ai/ai-knowledge.json). Live endpoints above provide the current published version.
