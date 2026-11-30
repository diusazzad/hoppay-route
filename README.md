<div align="center">

# HopPay Route

### Discreet Stablecoin Payroll, Supplier & Invoice Router on Solana

**Superteam Earn — MultiHopper Build & Route Challenge**  
_Track: Stablecoin Payments (Payroll, Invoices & Multi-Destination Routed Settlement)_

</div>

---

## Overview

**HopPay Route** is a Solana stablecoin & SOL payroll, contractor payout, and invoice settlement platform powered by the **MultiHopper** programmable multi-hop routing protocol.

Employers, DAOs, and startups use HopPay Route to pay global contributors and settle supplier invoices without exposing full treasury balances or linking payroll disbursements directly on public block explorers—while maintaining built-in **TRM Labs** compliance screening at the smart-contract layer.

---

## Core Architecture & Stack

- **Frontend:** React 18 + Vite + Tailwind CSS + Solana Wallet integration (`@solana/web3.js`)
- **Backend:** Node.js + Express (`POST /api/...` MultiHopper API proxy, CSV/Invoice batch builder, Webhook status tracker)
- **Routing Protocol:** MultiHopper API (`POST /api/v1/transfers/estimate`, `POST /api/v1/transfers`, `POST /api/v1/transfers/:id/prepare`, `POST /api/v1/transfers/:id/confirm-broadcast`)
- **Multi-Destination Support:** Up to 20 distinct payroll/invoice recipients per routed batch (`destinations` + `dispersionInitTxs`)

## Challenge Eligibility & Business Model Alignment

- **Listing:** [MultiHopper Build & Route Challenge | Up to $50,000 + Revenue Share](https://superteam.fun/earn/listing/multihopper-build-and-route-challenge-up-to-dollar50000-revenue-share-1)
- **Partner Revenue Share:** `0.25%` of full-fee production volume (`$2,500` per `$1M` routed) independent of prize placement
- **Production Qualification Target:** `>= $100,000` verified production volume on Solana Mainnet (Devnet excluded)
- **Required Deliverables Checklist:**
  - [ ] MultiHopper API key onboarding (`mh_test_...` Devnet + `mh_live_...` Production)
  - [ ] Express backend + MultiHopper client (`estimate`, `create`, `prepare`, `confirm-broadcast`, `status`/webhooks)
  - [ ] Multi-destination Payroll & Invoice Builder UI + Wallet signing flow (`keeperFundingTx` -> `routeInitTxs` -> `orchestratorInitTx` -> `sessionInitTxs` -> `dispersionInitTxs`)
  - [ ] Shareable invoice/receipt links + CSV batch import + automated tests
  - [ ] Production Mainnet deploy (Render) + demo video + Superteam Earn submission

## Local Setup (Coming Next)

```bash
cp .env.example .env
# Add MULTIHOPPER_API_KEY and SOLANA_RPC_URL
```

## References

- [MultiHopper Quickstart](https://dev-docs.multihopper.com/quickstart)
- [MultiHopper Multi-Destination Transfers](https://dev-docs.multihopper.com/guides/multi-destination)
- [MultiHopper API Reference](https://dev-docs.multihopper.com/)
- [API Access & Onboarding](https://business.multihopper.com/developers/#access)
