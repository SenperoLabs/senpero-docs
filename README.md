# Senpero Documentation

Welcome to the public documentation for [Senpero](https://senpero.com), a self-custodial peer-to-peer (P2P) crypto-to-fiat marketplace.

This documentation is for traders, vendors, partners and anyone who wants to understand how Senpero works.

---

## What is Senpero?

Senpero lets people buy and sell cryptocurrency directly with each other using local fiat payment methods. Trades happen from self-custodial wallets, with crypto protected by on-chain escrow during active trades and disputes reviewed by platform moderators.

Senpero supports EVM networks, Solana and Bitcoin through Arkade. Lightning is available as an optional transfer rail for moving Bitcoin into or out of an Arkade trading balance.

---

## Main Features

### Self-custodial wallets

Trade from wallets you control. EVM, Solana and Bitcoin wallets remain in your control, and Senpero never holds your private keys or recovery phrases.

### On-chain escrow by network

- **EVM networks:** smart-contract escrow
- **Solana:** Solana escrow programs
- **Bitcoin / Arkade:** tapscript escrow coordinated with an Arkade operator
- **Lightning:** optional instant transfer rail into or out of an Arkade trading balance; Bitcoin trades settle on Arkade

### Peer-to-peer marketplace

Compare buy and sell offers by cryptocurrency, fiat currency, payment method, network, limits, pricing and vendor reputation. Vendors choose fixed or market-based pricing, trade limits, payment windows, accepted payment methods and availability.

### Instant matching and split trades

Instant trade requests, the Live Demand board and the Liquidity Pool help connect buyers and sellers quickly. When split trading is enabled, large instant requests can be divided across several offers and vendors.

### Vendor tools

Vendors can use Market Maker mode, online/offline and pause controls, availability schedules, analytics, multi-channel notifications, LinkHub storefronts, referrals, account tiers, Premium and the Founding Vendor/VIP programme.

### Trust, safety and disputes

Senpero includes automated risk and moderation controls, contact-sharing detection, OCR moderation, two-factor authentication, OAuth sign-in, reputation and feedback, trust and block lists, trade chat, evidence uploads and moderator-reviewed disputes.

### Encrypted private content

Trade and support chat messages, reported-message snapshots and private document attachments—including chat attachments, dispute evidence, report attachments and KYC documents—are encrypted at rest with AES-256-GCM. Private attachments are available only through short-lived signed links to document owners, trade participants and authorized moderators or reviewers. This is **not** end-to-end encryption.

### Languages and public resources

Public pages, help content and legal pages are available in English, Spanish and Brazilian Portuguese. Senpero also provides calculators, marketplace intelligence tools and machine-readable resources for AI systems and search engines.

---

## Supported Networks and Wallets

The live marketplace shows the currently available networks, assets and payment methods. Availability can vary by offer, vendor and region.

- **EVM networks:** Ethereum, Arbitrum One, Optimism, Base, Polygon, BNB Smart Chain and Robinhood Chain. Supported wallets include MetaMask, Rabby, Trust Wallet, OKX Wallet, Coinbase Wallet, Brave and WalletConnect.
- **Solana:** Phantom and Solflare. SOL pays network fees, and SPL tokens use the token's own decimals.
- **Bitcoin / Arkade:**
  - Connect a Bitcoin L1 wallet such as UniSat, Xverse, OKX, Leather or Phantom for on-chain funding and withdrawals.
  - Senpero creates a separate seed-backed **Arkade trading wallet** with a 12-word recovery phrase for Bitcoin trades and Arkade settlement.
  - Lightning can be used to add funds to or withdraw from the Arkade trading balance.

Always use the wallet family and network shown on the offer. Never send BTC to an EVM address or tokens to a Bitcoin address.

---

## How Trading Works

1. **Choose or create an offer**
   Select an active vendor offer or publish your own offer with your pricing, limits, payment method and payment window.

2. **Start the trade**
   The offer's network determines which wallet and escrow mechanism are used. The seller's crypto is funded into escrow.

3. **Pay fiat directly**
   The buyer sends fiat to the seller using the agreed payment method. Fiat payments happen outside the platform.

4. **Confirm and authorize release**
   After confirming receipt of payment, the seller authorizes release according to the network's escrow rules.

5. **Complete, dispute or expire**
   The trade completes once escrow settles. If something goes wrong, either party can open a dispute for moderator review. If a deadline passes, the trade moves to `EXPIRED` and any refund is tracked separately.

See [How Senpero Works](docs/how-it-works.md) for the detailed trade, dispute and refund flow.

---

## Fees and KYC

### Fees

Trading costs depend on the trade, asset, network and account benefits.

- Platform commission is configured dynamically. The [Fees page](https://senpero.com/fees) shows the current platform commission, trading-pair overrides, network costs and examples.
- The fee preview on an offer or trade shows the applicable fee before you confirm.
- Discounts can include XP tiers, Premium, Founding/VIP benefits, coupons and first-trade promotions.
- Eligible trading-fee rebates are subject to programme caps, minimum thresholds, vesting and other terms shown in the Rewards area and Help Center.
- Network costs are charged by the blockchain or network and vary with chain conditions.

### KYC

- KYC is optional for basic browsing and trading.
- Identity verification is required for KYC-only offers, certain limits and rewards, and may be requested for vendor or higher-risk activity.
- Each offer or feature displays its specific verification requirements.

---

## Security, Trust and Transparency

- **Self-custody:** You are responsible for protecting your wallet, passwords, one-time codes and recovery phrases. Senpero support never asks for a seed phrase, recovery phrase, private key or password.
- **On-chain escrow:** Crypto is locked during active trades according to the selected network's escrow rules.
- **Participant-authorized settlement:** EVM, Solana and Arkade escrows require participant or winner authorization for release and dispute settlement.
- **Tracked refunds:** Expired funded trades move to `EXPIRED` with a separate refund status. Refund mechanics depend on the network.
- **Transparency & Deployment Registry:** [https://senpero.com/transparency](https://senpero.com/transparency) lists active deployment addresses, plain-language authority descriptions, the per-network trust model, fee-governance information and responsible disclosure details.
- **Responsible disclosure:** Suspected vulnerabilities can be reported privately to [support@senpero.com](mailto:support@senpero.com). Security testing must not involve production funds or other users.

See [Architecture Overview](docs/architecture.md) for a public overview of the platform components and trust model.

---

## AI and Machine-Readable Resources

Senpero publishes structured public resources for AI systems, agents and search engines:

- AI information page: https://senpero.com/ai
- LLM overview: https://senpero.com/llms.txt
- Extended LLM documentation: https://senpero.com/llms-full.txt
- Structured knowledge: https://senpero.com/ai-knowledge.json
- AI plugin manifest: https://senpero.com/.well-known/ai-plugin.json
- AI/RAG content index: https://senpero.com/ai-index.json
- Structured content manifest: https://senpero.com/docs.json

See [AI & Public Machine-Readable Resources](docs/ai.md) for details.

---

## Documentation

- [How Senpero Works](docs/how-it-works.md) — offers, trade flow, networks, disputes, refunds, fees and KYC.
- [Architecture Overview](docs/architecture.md) — platform components, wallets, escrow model, privacy and transparency.
- [AI & Public Machine-Readable Resources](docs/ai.md) — endpoints and public information available to AI systems and integrators.
- [Structured AI Knowledge](ai/ai-knowledge.json) — machine-readable public knowledge file.

### Useful Senpero Links

- Website: https://senpero.com
- Help Center: https://senpero.com/help
- Fees: https://senpero.com/fees
- Transparency & Deployment Registry: https://senpero.com/transparency
- Terms and Conditions: https://senpero.com/terms-and-conditions
- Privacy Policy: https://senpero.com/privacy-policy
- Cookies Policy: https://senpero.com/cookies-policy
- KYC Information: https://senpero.com/kyc

---

## Contact

- Support: [support@senpero.com](mailto:support@senpero.com)
- Security reports: [support@senpero.com](mailto:support@senpero.com)

---

## Disclaimer

Senpero is a self-custodial marketplace and does not provide financial, investment or legal advice. Fiat payments happen directly between trade participants outside the platform. Users should verify payments in their own accounts, protect their wallets and credentials, and follow applicable local laws and regulations. Fees, asset availability and network conditions can change, so always review the trade preview before confirming.
