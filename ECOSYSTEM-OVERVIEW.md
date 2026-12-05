# Arta Blockchain — Ecosystem Overview

**Maintained by:** Arta Blockchain  
**Review date:** 5 December 2026

Arta Blockchain is developing a connected blockchain-security and wallet ecosystem. The current public product focus is ARTA SECURITY: a redesigned web platform for token-risk screening, saved security reports and evidence review. Work is also underway on collaboration and integration with the PTS ecosystem and PTS Wallet.

This overview describes the current direction and separates available product capabilities from work still in progress.

## Current direction

The product focus has expanded from a basic threat-feed dashboard toward a broader blockchain-security platform:

- Public-facing token checks and security screening.
- A client workspace for saved reports and evidence.
- Supplemental on-chain observations attached separately to original assessments.
- Threat and market intelligence views based on available report data.
- A Telegram-facing security bot and public threat-intelligence feeds.
- Work on interoperability and integration with the PTS ecosystem.

The previous static dashboard is a legacy prototype and is not the redesigned ARTA SECURITY web application.

## ARTA SECURITY web platform

**Live service:** <https://security.artablockchain.in/>  
**Product release:** V6.1 Evidence Suite · public beta  
**Product details:** [ARTA SECURITY Platform](./products/arta-security-platform.md)

The redesigned web platform allows users to submit supported token/contract addresses for screening and review saved security reports in a client workspace.

The V6.1 beta surface includes:

- Overview and account allowance information.
- Security Scanner for supported EVM networks.
- Reports archive with report details and PDF/JSON exports.
- Threat Intelligence views scoped to findings in saved reports.
- Market Intelligence views based on saved observations.
- Watchlist for manually tracked assets.
- Access & Integrations status.

The product documentation currently lists Ethereum, BNB Smart Chain, Arbitrum One, Base and Polygon as networks exposed in the interface. Actual evidence availability depends on the selected network and configured providers.

### Evidence and risk communication

The platform preserves the original assessment separately from supplemental on-chain evidence. A supplemental snapshot is a separately dated observation; it does not rewrite the original risk rating or represent a new full scan.

Risk scores and labels are screening signals, not guarantees of safety, proof of fraud, an independent audit or financial advice. Missing data must not be interpreted as zero risk.

### Current beta boundaries

The following capabilities are not enabled in the observed V6.1 beta and must not be advertised as generally available until verified:

- Public Developer API keys and paid API subscriptions.
- Automated billing and payment collection.
- Client-side ARTA AI generation.
- Scheduled/automatic token monitoring.

## ARTA SECURITY Bot and threat intelligence

The Telegram bot is part of the Arta Blockchain security offering. Its public GitHub repository currently contains selected analysis modules for a hosted service, not a complete self-hosting package.

The public research repository provides JSON threat feeds and alert records. Feed schemas and known data-quality limitations are documented separately:

- [Bot implementation scope](./products/arta-security-bot.md)
- [Public threat feed contract](https://github.com/artablok/crypto-security-research/blob/main/FEED-CONTRACT.md)

## PTS ecosystem collaboration

Arta Blockchain is working on collaboration and product integration with the PTS ecosystem, including work related to PTS Wallet and ARTA SECURITY interoperability.

The PTS Wallet implementation, release readiness, cryptographic architecture and wallet-specific capabilities are maintained in the wallet project's own source and release documentation. This repository does not claim that wallet development is complete or that mainnet asset transfers are enabled.

A dedicated wallet integration description will be added after the PTS Wallet team supplies the reviewed technical scope, supported flows, security boundaries and release status. Until then, this page intentionally avoids making claims about wallet functionality, custody, transaction signing, post-quantum verification or production readiness.

## Product roadmap

The longer-term direction is to develop the platform toward:

1. Deeper holder, contract and liquidity intelligence.
2. A client-facing AI analysis layer, subject to verified data and clear provenance.
3. Developer API access with authentication, quotas and usage visibility.
4. Automated monitoring and notifications.
5. Subscription plans and billing.
6. PTS ecosystem interoperability.
7. Expanded operator and owner controls.

These are roadmap objectives, not a statement that the capabilities are currently live.

## Public source and release transparency

The production ARTA SECURITY V6.1 application/backend is not published in the legacy dashboard repository or this documentation repository. Public repositories contain selected feed tooling, selected bot analysis modules and product documentation.

We aim to describe each repository according to what it actually contains, keep credentials and customer information private, and tie release claims to reviewed code and verifiable tests.

## Links

- Website: <https://artablockchain.in/>
- ARTA SECURITY: <https://security.artablockchain.in/>
- Product documentation: <https://github.com/artablok/arta-docs>
- Threat intelligence: <https://github.com/artablok/crypto-security-research>
- Telegram bot: <https://t.me/ArtaSecurityScannerBot>
- PTS Wallet integration details: to be added from the PTS Wallet team's reviewed release documentation.
