# Awesome-Payment-Processing

# Top Payment Processing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Payment Orchestration, Gateway Infrastructure & Self-Hosted Payment Stacks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Payment Processing**. These tools accept, route, and settle payments across cards, bank transfers, and alternative methods—spanning established PSPs (Stripe, Adyen, PayPal), orchestration layers (Hyperswitch, Spreedly), and open-source stacks that let operators run payment infrastructure on their own terms.

**Examples** include Stripe, Adyen, PayPal, Square, Braintree, Checkout.com, Mollie, GoCardless, Razorpay, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine and growing open-source presence**, though the tools solve different layers. **Hyperswitch** is the most complete open-source payments platform—a Rust-based orchestrator from Juspay that unifies providers, networks, and channels, with a modular vault, routing, and reconciliation . **BTCPay Server** is the standout for self-hosted crypto payments—zero fees, no middlemen, direct wallet settlement . **Zoneless** offers a Stripe-compatible API for stablecoin payments with marketplace payouts . The gap versus SaaS is **card network connectivity and acquiring**—no open-source project is a registered acquirer or holds card network credentials. Open-source gives you orchestration, vaulting, and crypto rails; card acquiring still requires a licensed PSP.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe](https://stripe.com/)**  
  The developer-first payments platform with a Connect marketplace model at its core . Handles cards, wallets, bank transfers, and subscriptions. Payment Processing market share ~2.12% (14,528 customers) . **Best for**: developers wanting the broadest API surface and ecosystem.

- **[Adyen](https://www.adyen.com/)**  
  Enterprise unified commerce platform handling online, in-person, and marketplace payments on one system. **Best for**: large enterprises wanting a single provider across channels.

- **[PayPal](https://www.paypal.com/)**  
  Wallet and payment processing with a marketplace/PSP model and partner program . **Best for**: businesses wanting wallet acceptance alongside card processing.

- **[Square](https://squareup.com/)**  
  Payments and POS with an explicit platform/ISV partner program . **Best for**: SMBs wanting integrated in-person and online payments.

- **[Braintree (PayPal)](https://www.braintree.com/)**  
  PayPal-owned PSP with marketplace model support . Market share ~5.02% (34,433 customers) . **Best for**: developers wanting PayPal ownership with card processing flexibility.

- **[Checkout.com](https://www.checkout.com/)**  
  Enterprise payment platform with tokenization and network token support. Market share ~0.53% (3,653 customers) . **Best for**: enterprise merchants wanting unified token management.

- **[Mollie](https://www.mollie.com/)**  
  EU PSP with a Connect-style sub-merchant model native to its platform . Market share ~1.11% (7,603 customers) . **Best for**: European businesses wanting a developer-friendly PSP.

- **[GoCardless](https://gocardless.com/)**  
  Bank-to-bank payments specializing in Direct Debit and open banking, with a formal partner program . **Best for**: recurring collections without card fees.

- **[Razorpay](https://razorpay.com/)**  
  Asia-Pacific PSP with route/platform sub-account model . Market share ~2.83% (19,409 customers) . **Best for**: businesses operating in India and Southeast Asia.

## Open-Source GitHub Projects

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)**  
  Open-source payments platform (Rust-based) from Juspay, the team processing **300M+ daily transactions** and **$1T annualized TPV** . **Two offerings**: **Payments Suite** (end-to-end orchestration with checkout, dynamic routing, retries, and redundancy) and **Payment Modules** (intelligent routing, vault, reconciliation, cost observability, smart retries, APM widgets—integrate only what you need) . **Architecture**: strongly typed Rust, horizontally scalable to **~10K TPS**, works with external or in-house vault/tokenization, integrates with connectors beyond PSPs, and provides business/tech metrics, point debugging, and remote monitoring . **Deployment options**: self-host with enterprise edition support, self-host with outsourced PCI, or Juspay-hosted SaaS . **Best for**: teams wanting enterprise-grade payment orchestration without vendor lock-in.

- **[BTCPay Server](https://github.com/btcpayserver/btcpayserver)**  
  Self-hosted, open-source payment gateway for **Bitcoin and Lightning Network** with **zero fees**, no middlemen, and no KYC . **Key properties**: direct P2P payments to your wallet, self-custodial (be your own bank), Lightning integrated out of the box for instant low-cost payments, CSV exports for reporting, advanced invoice management and refunds, and a versatile plugin system for altcoins . **WooCommerce plugin** bridges BTCPay Server to e-commerce stores . **Best for**: merchants wanting self-sovereign crypto payments without processor fees or custodial risk.

- **[Zoneless](https://github.com/zonelessdev/zoneless)**  
  Open-source **Stripe-compatible API for stablecoin payments** (Apache 2.0, SDKs MIT) . **Features**: checkout, subscriptions, marketplace accounts, and payouts in **USDC** from infrastructure you control—no middlemen, no fees . **Familiar API**: follows Stripe's object shapes (Checkout Sessions, Payment Links, Customers, Products, Subscriptions, Accounts, Transfers, Payouts), webhook patterns, and idempotency model; SDKs for Node, Python, and PHP with Stripe-like shapes . **Production-proven**: built for PromptBase (500,000+ users) and runs its seller payout infrastructure . **Quick start**: `docker compose up -d`, open `localhost/setup` to create platform account and API key . **Best for**: marketplaces and platforms wanting stablecoin payments with a familiar Stripe-style API.

- **[dv-merchant (DV.net)](https://github.com/dv-net/dv-merchant)**  
  High-load, self-hosted **cryptocurrency payments platform** (Go 1.24, Fiber v3, PostgreSQL, Redis) . **Non-custodial**: private keys always stay on your side . **Business capabilities**: accept and send crypto without mandatory KYC/KYB, notifications/webhooks/flexible event routing, fee management with TRON/EVM resource optimization, and integrations with major CEXs (Binance, OKX, HTX, KuCoin, Bybit) . **Technical**: Casbin-based RBAC, async workers and schedulers, service layer with DI, automated SQL generation (sqlc, pgxgen), and rich helper packages (clients, retry, OTP, AML) . **Best for**: operators wanting a high-performance self-hosted crypto payment backend with modular architecture.

- **[TPT Pay](https://github.com/tpt-platform/tpt-platform)**  
  Open-source **Stripe alternative** (MIT) with a **double-entry ledger** and **sovereign credit blockchain** (TPT Credit) . **Architecture**: Go backend (Chi router, pgx/v5, NATS JetStream), PostgreSQL append-only ledger, HashiCorp Vault for card tokenization and API key encryption . **CardNetworkAdapter interface**: ships with `SandboxAdapter` for testing; plug in `BankSponsorAdapter` or `DirectAcquiringAdapter` for production . **API**: REST, Stripe API v2024-06-20 compatible . **Critical caveat**: **pre-release**—payment intents are "in progress," API compatibility is "planned," and the credit chain is a simulator with no consensus or networking . **Best for**: teams wanting a reference architecture for ledger design and adapter abstraction; **not production-ready**.

### Additional Strong Open-Source Options

- **Mobazha** — Open-source commerce engine (MPL 2.0) separating storefront from payment verification; supports UTXO chains (BTC, BCH, LTC, Zcash) and EVM networks including BNB Smart Chain with BEP-20 stablecoins . **Escrow** uses canonical Safe v1.4.1 multisig contracts (2-of-3: buyer, seller, moderator) . **Status**: v0.3.0-rc.1 public release target; use testnet while evaluating . **Best for**: sellers wanting independent store backends with multi-chain payment verification.
- **upi-pay-kit** — Open-source React SDK (MIT) for **P2P UPI payments** in India with **0% fees**—direct bank-to-bank transfers bypassing intermediaries . Guides customers, generates secure QR codes/links locally, collects UTR reference, and hands control back for backend verification . **Best for**: Indian merchants wanting UPI checkout without gateway fees; you verify UTR yourself.

**Frameworks for building custom systems**: For **enterprise-grade payment orchestration** across multiple PSPs, **Hyperswitch** is the most complete open-source option—Rust-based, ~10K TPS, modular vault/routing/reconciliation . For **self-sovereign Bitcoin/Lightning payments**, **BTCPay Server** provides zero-fee, non-custodial processing with WooCommerce integration . For **stablecoin payments with a Stripe-compatible API**, **Zoneless** offers checkout, subscriptions, and marketplace payouts . For **high-load crypto payment backends**, **dv-merchant** provides a modular Go stack with CEX integrations . **No open-source project is a registered card acquirer**—card payments require a licensed PSP (Stripe, Adyen, etc.) for network connectivity and acquiring.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Orchestration vs. acquiring are distinct layers**: **Hyperswitch** orchestrates across PSPs but does not acquire card payments itself . **BTCPay Server**, **Zoneless**, and **dv-merchant** handle crypto/stablecoin rails—not card acquiring . **No open-source project is a registered card acquirer**—card payments require a licensed PSP for network connectivity, BIN sponsorship, and settlement.
- **TPT Pay is pre-release**: Payment intents are "in progress," production card network adapters are "planned," and the API compatibility is not yet green . Do not deploy it as a production payment processing solution.
- **Crypto payments carry regulatory and custody risk**: BTCPay Server is self-custodial (you hold keys) . dv-merchant is non-custodial (private keys stay on your side) . Zoneless settles in USDC . Verify your jurisdiction's rules on crypto payment acceptance, KYC/AML obligations, and tax reporting before committing.
- **Hyperswitch is maintained by Juspay engineers**: Only Juspay engineers push to the repo; merchants contribute feature ideas and enhancements . This is a vendor-led open-source model—evaluate governance and roadmap control against your needs.

---

**Made for payment engineers, platform architects, and developers evaluating payment processing and orchestration infrastructure.**  
Let's be honest about the gap between open-source orchestration/crypto rails and licensed card acquiring.
