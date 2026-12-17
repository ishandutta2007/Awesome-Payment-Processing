# Awesome-Payment-Processing

![Awesome Payment Processing Banner](assets/banner.svg)

## 🏷️ Badges
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Payment-Processing/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Payment-Processing?style=flat-square&logo=github" alt="Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Payment-Processing/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Payment-Processing?style=flat-square&logo=github" alt="Forks" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Payment-Processing/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Payment-Processing?style=flat-square&logo=github" alt="Issues" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Payment-Processing/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Payment-Processing?style=flat-square" alt="License" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

---

## 📊 Sector Overview & Market Dynamics
The global **payment processing market** is estimated at **$1.5T+ TPV (2024)** and projected to reach **$2.5T+ by 2030** (CAGR ~12%). The sector is **moderately concentrated** at the acquiring layer (top 5 processors handle ~60% of volume) but **highly fragmented** at the orchestration/gateway layer where 50+ SaaS and open-source solutions compete—no single winner-take-all dynamic exists due to regional regulation, method diversity (cards, bank transfers, wallets, crypto), and enterprise multi-PSP strategies.

---

## 🏢 SaaS/Hosted Platforms
*Sorted by company valuation/revenue (descending)*

| Company | Starting Price (per transaction) | Free Tier / Trial Limits | Valuation / Revenue (2024 est.) | Best For |
|---------|----------------------------------|---------------------------|----------------------------------|----------|
| [Adyen](https://www.adyen.com/) | €0.11 + 2.9% (EU cards); $0.10 + 2.9% (US cards) | No free tier; **30-day sandbox** with unlimited test transactions | **$55B valuation** / €1.3B revenue (2023) | Large enterprises wanting unified commerce across online, in-person, marketplace |
| [Stripe](https://stripe.com/) | $0.30 + 2.9% (US cards); 1.5% + $0.25 (ACH) | **No free tier**; **Unlimited test mode**; **Stripe Atlas** $500 one-time for incorporation | **$65B valuation** / $14B+ revenue (2024) | Developers wanting broadest API surface, Connect marketplace, subscriptions |
| [PayPal](https://www.paypal.com/) | $0.30 + 2.99% (US); 1.99% + $0.49 (QR) | **No free tier**; **Sandbox** with $99K test credit/month | **$75B valuation** / $29.8B revenue (2023) | Businesses wanting wallet acceptance alongside card processing |
| [Square](https://squareup.com/) | $0.10 + 2.6% (swiped); $0.15 + 3.5% (keyed) | **Free POS hardware** (reader); **No monthly fee**; $0 processing on first $1K/mo via Square Online | **$45B valuation** / $19.5B revenue (2023) | SMBs wanting integrated in-person + online payments |
| [Braintree (PayPal)](https://www.braintree.com/) | $0.30 + 2.59% (US cards); 0.75% (ACH) | **No free tier**; **Sandbox** unlimited test transactions | Part of PayPal ($75B) / ~$3B+ revenue | Developers wanting PayPal ownership with card flexibility |
| [Checkout.com](https://www.checkout.com/) | Custom/negotiated (typically ~$0.20 + 2.5%) | **No free tier**; **30-day trial** with test environment | **$40B valuation** (2021) / $1.2B+ revenue | Enterprise merchants wanting unified token management |
| [Razorpay](https://razorpay.com/) | ₹0 + 2% (domestic); 3% + ₹3 (intl) | **Free tier**: 50 txns/mo free; then standard rates | **$7.5B valuation** / $500M+ revenue | Businesses operating in India & Southeast Asia |
| [Mollie](https://www.mollie.com/) | €0.25 + 2.8% (EU cards); €0.25 (iDEAL) | **No monthly fee**; **Free test mode**; **First €100 free** on live | **$6.5B valuation** / €200M+ revenue | European businesses wanting developer-friendly PSP |
| [GoCardless](https://gocardless.com/) | 1% + £0.20 (UK Direct Debit); 2% + $0.25 (US ACH) | **Free tier**: 300 payments/mo free; then 1% + £0.20 | **$2.1B valuation** / $150M+ revenue | Recurring collections without card fees |

---

## 🔓 Open-Source GitHub Projects
*Sorted by GitHub_Stars (descending)*

| Project | GitHub_Stars | Language | Description |
|---------|-------|----------|-------------|
| [Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch) | <a href="https://github.com/juspay/hyperswitch/stargazers"><img src="https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white" alt="Stars" /></a> | Rust | Open-source payments platform from Juspay (300M+ daily txns, $1T TPV). Payments Suite (orchestration, checkout, routing, retries) + Payment Modules (vault, reconciliation, cost observability). ~10K TPS, self-host or SaaS. |
| [Medusa](https://github.com/medusajs/medusa) | <a href="https://github.com/medusajs/medusa/stargazers"><img src="https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white" alt="Stars" /></a> | TypeScript | Headless commerce engine with modular payment provider architecture. Supports Stripe, PayPal, Adyen, Klarna + custom providers. Extensible workflow engine for payment capture, refund, cancellation. |
| [Saleor](https://github.com/saleor/saleor) | <a href="https://github.com/saleor/saleor/stargazers"><img src="https://img.shields.io/github/stars/saleor/saleor?style=social&color=white" alt="Stars" /></a> | Python/GraphQL | Headless commerce platform with payment gateway abstraction. Built-in support for Stripe, Braintree, Adyen, Authorize.net. Discord-based plugin system for custom payment apps. |
| [BTCPay Server](https://github.com/btcpayserver/btcpayserver) | <a href="https://github.com/btcpayserver/btcpayserver/stargazers"><img src="https://img.shields.io/github/stars/btcpayserver/btcpayserver?style=social&color=white" alt="Stars" /></a> | C# | Self-hosted Bitcoin/Lightning payment gateway. Zero fees, no KYC, self-custodial. WooCommerce, Shopify, Magento plugins. Invoice management, refunds, CSV exports, altcoin plugin system. |
| [Zoneless](https://github.com/zonelessdev/zoneless) | <a href="https://github.com/zonelessdev/zoneless/stargazers"><img src="https://img.shields.io/github/stars/zonelessdev/zoneless?style=social&color=white" alt="Stars" /></a> | TypeScript | Stripe-compatible API for stablecoin payments (USDC). Checkout, subscriptions, marketplace accounts, payouts. SDKs for Node/Python/PHP. Runs PromptBase (500K+ users). `docker compose up -d`. |
| [dv-merchant (DV.net)](https://github.com/dv-net/dv-merchant) | <a href="https://github.com/dv-net/dv-merchant/stargazers"><img src="https://img.shields.io/github/stars/dv-net/dv-merchant?style=social&color=white" alt="Stars" /></a> | Go | High-load self-hosted crypto payments. Non-custodial (keys stay on your side). CEX integrations (Binance, OKX, HTX, KuCoin, Bybit). Casbin RBAC, async workers, sqlc/pgxgen, AML helpers. |
| [Mobazha](https://github.com/mobazha/mobazha) | <a href="https://github.com/mobazha/mobazha/stargazers"><img src="https://img.shields.io/github/stars/mobazha/mobazha?style=social&color=white" alt="Stars" /></a> | Go | Open-source commerce engine (MPL 2.0). Separates storefront from payment verification. UTXO (BTC, BCH, LTC, Zcash) + EVM/BSC. Safe v1.4.1 multisig escrow (2-of-3). v0.3.0-rc.1 target. |
| [upi-pay-kit](https://github.com/upi-pay-kit/upi-pay-kit) | <a href="https://github.com/upi-pay-kit/upi-pay-kit/stargazers"><img src="https://img.shields.io/github/stars/upi-pay-kit/upi-pay-kit?style=social&color=white" alt="Stars" /></a> | TypeScript/React | React SDK for P2P UPI payments in India (0% fees). Generates QR/links locally, collects UTR, hands back for backend verification. MIT licensed. |

### 🛠️ Additional Strong Open-Source Options

| Project | GitHub_Stars | Language | Description |
|---------|-------|----------|-------------|
| [Hyperswitch Prism](https://github.com/juspay/hyperswitch-prism) | <a href="https://github.com/juspay/hyperswitch-prism/stargazers"><img src="https://img.shields.io/github/stars/juspay/hyperswitch-prism?style=social&color=white" alt="Stars" /></a> | Rust | Real-time payments analytics & observability for Hyperswitch. Metrics, tracing, alerting. |
| [Spreedly](https://github.com/spreedly) | <a href="https://github.com/spreedly/stargazers"><img src="https://img.shields.io/github/stars/spreedly?style=social&color=white" alt="Stars" /></a> | Ruby | Payment orchestration platform (open-core). 100+ gateways, vault, 3DS, network tokens. |
| [Moov PayGate](https://github.com/moov-io/paygate) | <a href="https://github.com/moov-io/paygate/stargazers"><img src="https://img.shields.io/github/stars/moov-io/paygate?style=social&color=white" alt="Stars" /></a> | Go | Payment initiation & reconciliation. ACH, wire, RTP, FedNow. Bank partnership model. |
| [Moov ACH](https://github.com/moov-io/ach) | <a href="https://github.com/moov-io/ach/stargazers"><img src="https://img.shields.io/github/stars/moov-io/ach?style=social&color=white" alt="Stars" /></a> | Go | ACH file parser/validator (NACHA). Used by banks/fintechs for batch processing. |
| [Django Payments](https://github.com/jazzband/django-payments) | <a href="https://github.com/jazzband/django-payments/stargazers"><img src="https://img.shields.io/github/stars/jazzband/django-payments?style=social&color=white" alt="Stars" /></a> | Python | Pluggable payment abstraction for Django. Stripe, PayPal, Braintree, Authorize.net backends. |
| [Open Payment Host](https://github.com/abishekmuthian/open-payment-host) | <a href="https://github.com/abishekmuthian/open-payment-host/stargazers"><img src="https://img.shields.io/github/stars/abishekmuthian/open-payment-host?style=social&color=white" alt="Stars" /></a> | TypeScript | Self-hosted Stripe-compatible checkout. Supports multiple providers via adapter pattern. |

---

## 🏗️ Frameworks for Building Custom Systems
- **Enterprise-grade orchestration**: [Hyperswitch](https://github.com/juspay/hyperswitch) — Rust, ~10K TPS, modular vault/routing/reconciliation
- **Self-sovereign Bitcoin/Lightning**: [BTCPay Server](https://github.com/btcpayserver/btcpayserver) — Zero-fee, non-custodial, WooCommerce
- **Stablecoin w/ Stripe-compatible API**: [Zoneless](https://github.com/zonelessdev/zoneless) — Checkout, subscriptions, marketplace payouts
- **High-load crypto backend**: [dv-merchant](https://github.com/dv-net/dv-merchant) — Go, CEX integrations, modular architecture
- **Headless commerce + payments**: [Medusa](https://github.com/medusajs/medusa), [Saleor](https://github.com/saleor/saleor)

> ⚠️ **Orchestration ≠ Acquiring**: No open-source project is a registered card acquirer. Card payments require a licensed PSP (Stripe, Adyen, etc.) for network connectivity, BIN sponsorship, and settlement.

---

## 🤝 How to Contribute
1. **Fork** the repo
2. **Add/edit** entries in `README.md` (follow existing format)
3. **Include**: name, link, 1–2 sentence description, SaaS or open-source, pricing/free tier (SaaS), GitHub_Stars (OSS)
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚖️ Disclaimer
- **Community-curated** — not exhaustive, not an endorsement
- **Orchestration vs. acquiring are distinct**: Hyperswitch orchestrates but doesn't acquire. BTCPay, Zoneless, dv-merchant handle crypto/stablecoin—not card acquiring
- **TPT Pay is pre-release**: Payment intents "in progress," production adapters "planned," credit chain is a simulator
- **Crypto regulatory risk**: BTCPay = self-custodial (you hold keys). dv-merchant = non-custodial (keys stay on your side). Zoneless = USDC settlement. Verify jurisdiction rules on KYC/AML/tax
- **Hyperswitch governance**: Vendor-led (Juspay engineers only push). Evaluate roadmap control vs. your needs

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 🔗 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this resource updated and maintained. Thank you! 🙏

---

## 📈 Star History
[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Payment-Processing&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Payment-Processing&type=date&legend=top-left)

---

**Made for payment engineers, platform architects, and developers evaluating payment processing and orchestration infrastructure.**  

Let's be honest about the gap between open-source orchestration/crypto rails and licensed card acquiring. 💳🚀
