# How Senpero Works

Senpero is a self-custodial peer-to-peer (P2P) crypto-to-fiat marketplace. People trade directly from their own wallets, with crypto held in on-chain escrow during active trades and moderator-reviewed dispute resolution when needed.

---

## Offers and Pricing

Vendors publish buy or sell offers that describe:

- Cryptocurrency, network and fiat currency
- Fixed or market-based pricing
- Minimum and maximum trade limits
- Accepted payment methods
- Payment window, such as 15, 30 or 60 minutes
- Availability schedule and country or region availability
- Optional KYC-only requirement
- Offer terms and trade instructions

The live marketplace displays the currently available networks, assets, fiats and payment methods.

---

## Trade Flow

1. **Choose or create an offer**
   A buyer selects an active offer from a vendor, or a vendor publishes their own offer.

2. **Start the trade**
   The trade is created for the offer's network. On low-value trades, the buyer may first confirm participation before the funding step becomes available.

3. **Fund escrow**
   The seller funds their side of escrow from the correct wallet or Arkade trading balance. On high-value trades, buyer collateral may also be required and is returned according to the trade rules.

4. **Buyer pays fiat**
   The buyer sends fiat directly to the seller using the agreed payment method and marks the payment as sent. Fiat settlement happens outside Senpero.

5. **Seller confirms and authorizes release**
   After checking receipt in their own account, the seller confirms payment and authorizes release according to the network's escrow rules.

6. **Completion**
   Once the release settles, the trade completes and any applicable collateral is returned according to the trade rules.

---

## Networks and Wallets

### EVM networks

- **Escrow:** smart-contract escrow.
- **Wallets:** EVM wallets such as MetaMask, Rabby, Trust Wallet, OKX Wallet, Coinbase Wallet, Brave or WalletConnect.
- **Network fees:** gas is paid in the chain's native token.
- **Release and disputes:** the seller authorizes release with a wallet signature. Dispute settlement requires the winning party's signature together with platform arbiter authorization.
- **Refunds:** expired funded trades use a tracked refund flow that returns funds to the recorded funders.

### Solana

- **Escrow:** Solana escrow programs.
- **Wallets:** Phantom or Solflare on the cluster matching the offer.
- **Network fees:** SOL pays transaction fees; SPL tokens use the token's own decimals.
- **Release and disputes:** the seller signs release; dispute settlement requires platform and winning-party signatures.
- **Refunds:** expired funded trades support a permissionless refund to the recorded funders after the deadline.

### Bitcoin / Arkade

- **Escrow:** taproot tapscript escrow coordinated with an Arkade operator.
- **Wallets:** connect a Bitcoin L1 wallet such as UniSat, Xverse, OKX, Leather or Phantom for on-chain funding and withdrawals. Senpero creates a separate **Arkade trading wallet** backed by a 12-word recovery phrase for trading and settlement. Both parties to a Bitcoin trade need a registered Arkade wallet.
- **Funding:** Bitcoin trades are funded from the Arkade trading balance. If the balance is below the trade requirement, Senpero prompts you to add funds to the trading balance—with the shortfall prefilled—from Bitcoin L1 or Lightning when available.
- **Release and disputes:** participant and winner signatures authorize release and dispute settlement, with Arkade operator and arbiter co-signing paths.
- **Refunds:** expired funded Arkade trades use the seller's pre-signed refund when available, with a seller-signed refund fallback.
- **Backup:** back up the Arkade recovery phrase or save an encrypted account backup before moving funds, publishing Arkade offers or funding trades.

### Lightning

Lightning is an optional instant transfer rail for moving funds into or out of an Arkade trading balance.

- There is no separate Lightning balance.
- Lightning transfers use the supported providers and limits shown in the wallet flow.
- Bitcoin trades on Senpero settle on Arkade.

---

## Instant Mode, Live Demand and Split Trades

- **Live Demand / Liquidity Pool:** buyers and sellers can post instant trade requests that eligible vendors can accept.
- **Matching:** requests are matched using factors such as price, vendor status, reputation, response speed, fill rate, recency, active load and online presence.
- **Split trades:** large instant requests can be divided across multiple offers or vendors when split trading is enabled. Each split trade has its own fee and escrow lifecycle.

---

## Disputes

If a trade cannot be completed as agreed, either party can open a dispute.

1. The trade enters the disputed state while moderator review is in progress.
2. Both parties can submit evidence and respond to evidence requests.
3. Moderators review the trade log and submitted evidence, then propose a resolution.
4. On EVM, Solana and Arkade escrows, the winning party must sign or claim the on-chain settlement before funds move. Moderators cannot release escrowed funds without the required participant authorization.
5. Only share information needed to review the trade. Do not upload unrelated personal data, passwords or wallet recovery phrases.

Evidence and attachments are encrypted at rest and available to trade participants and authorized moderators or reviewers.

---

## Expiry and Refunds

- When the payment window or deadline passes, the trade moves to `EXPIRED`.
- If funds were locked, refund settlement is tracked separately with statuses such as pending, processing, completed or failed.
- Refund mechanics depend on the network family:
  - **EVM:** expired funded trades are returned to the recorded funders through the tracked refund flow.
  - **Solana:** expired trades support a permissionless timeout refund to the recorded funders.
  - **Arkade:** expiry uses the seller's pre-signed refund when available, with a seller-signed refund fallback.

---

## Fees and Discounts

Fees are configured dynamically and shown in the trade preview before you confirm.

- **Platform commission:** the base marketplace fee for completed trades.
- **Trading-pair override:** an optional fee for a specific market that can replace the base commission.
- **Network cost:** the blockchain or network cost for on-chain escrow actions, which varies by chain and network conditions.
- **Discounts:** XP tiers, Premium, Founding/VIP benefits, coupons and first-trade promotions can reduce eligible commissions.
- **Rebates:** eligible trading-fee rebates are subject to programme caps, thresholds, vesting and other terms shown in the Rewards area.

The live [Fees page](https://senpero.com/fees) shows current rates and examples. Rates can change, and the trade preview is authoritative for a specific trade.

---

## KYC and Compliance

- KYC is optional for basic browsing and trading.
- Identity verification is required for KYC-only offers, certain limits and rewards, and may be requested for vendor or higher-risk activity.
- Each offer or feature shows its verification requirements.
- Users must follow applicable laws and regulations in their jurisdiction.

---

## Security Tips

- Verify fiat payment in your own bank or payment account. Never release crypto based only on a screenshot.
- Keep communication and payment evidence inside the trade where possible.
- Never share your wallet seed phrase, recovery phrase, private key, password or one-time codes with anyone, including support.
- Check the network and wallet address before sending crypto; on-chain transfers are generally irreversible.
- Use two-factor authentication and review your device and session activity.
- If something looks wrong, stop and open a dispute or contact support.

---

## Related Public Resources

- [Senpero Website](https://senpero.com)
- [Help Center](https://senpero.com/help)
- [Fees](https://senpero.com/fees)
- [Transparency & Deployment Registry](https://senpero.com/transparency)
- [KYC Information](https://senpero.com/kyc)
- [Terms and Conditions](https://senpero.com/terms-and-conditions)
- [Privacy Policy](https://senpero.com/privacy-policy)
- [Cookies Policy](https://senpero.com/cookies-policy)
