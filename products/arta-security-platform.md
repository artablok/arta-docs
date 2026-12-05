# ARTA SECURITY Platform

**Product:** ARTA SECURITY by Arta Blockchain  
**Public service:** [security.artablockchain.in](https://security.artablockchain.in/)  
**Documentation status:** 5 December 2026  
**Service release observed:** V6.1 Evidence Suite · public beta

ARTA SECURITY is Arta Blockchain's blockchain-risk intelligence workspace for examining public EVM token contracts and preserving dated evidence from security and market checks.

## Public entry points

- **Public scanner:** <https://security.artablockchain.in/>
- **Client workspace:** <https://security.artablockchain.in/client/>
- **Support:** <mailto:support@artablockchain.in>

The operator area is restricted and is intentionally not documented as a public user entry point.

## Current product surface

The deployed V6.1 workspace exposes these areas:

| Area | Purpose | Current scope |
|---|---|---|
| Overview | Account allowance, saved evidence, network activity and recent reports | Available in beta |
| Security scanner | Submit a public contract address for a supported analysis | Available in beta |
| Reports | Private evidence archive, report detail, JSON and PDF exports | Available in beta |
| Threat intelligence | Triage findings present in the user's saved reports | Report-scoped; not a global incident feed |
| Market intelligence | Display saved liquidity and market observations | Saved snapshots, not live quotes |
| Watchlist | Manually tracked assets | Manual checks; scheduled monitoring is not enabled |
| Access & integrations | Show the account's current access and integration status | Developer API and client AI are not enabled |

The interface currently lists five EVM networks: Ethereum, BNB Smart Chain, Arbitrum One, Base and Polygon. Actual data availability depends on the selected network and configured providers.

## Beta allowance

The user interface currently exposes **3 checks per rolling 24-hour allowance**. Shared beta capacity applies. Guest and signed-in allowances are enforced by their respective server-side policies; do not treat the displayed allowance as an uptime or throughput guarantee.

## Evidence model

ARTA separates the original engine assessment from any later supplemental observations.

1. **Original assessment:** the engine result, methodology identifier, risk classification, score, coverage, signals and limitations are saved as a point-in-time record.
2. **Supplemental on-chain evidence:** where available, a separate read-only query can attach a separately dated contract and balance snapshot to an existing saved token report.
3. **Exports:** the report view provides evidence JSON and PDF exports.

A supplemental snapshot does not rerun the original assessment, consume a new scan allowance, generate an AI conclusion or rewrite the original rating. It may be unavailable because of provider limits, unsupported RPC methods, incomplete data or network conditions. A missing value is not zero and is not evidence of safety.

## Risk interpretation

- Risk levels and scores are screening outputs, not probabilities of loss.
- Coverage describes the scope of checks returned; it is not a safety percentage.
- A completed check means that a check was performed, not that the asset is safe.
- Token names and tickers can be spoofed. Identify a token by its chain and contract address.
- Findings must retain their source, observation time, confidence and status (for example, confirmed or inferred).
- ARTA SECURITY reports are not a guarantee of safety, a financial recommendation or a substitute for an independent security audit.

The report format observed in V6.1 identifies the engine methodology as **ARTA-RISK-2.2**. A methodology label is not, by itself, evidence of an independent audit.

## Explicitly not enabled in the observed beta

The V6.1 Access & Integrations page states that the following are not enabled:

- Public Developer API keys and paid API subscriptions.
- Automated billing or payment collection.
- Client-side ARTA AI generation.
- Scheduled monitoring alerts.

The watchlist is described as supporting manual checks only. Do not advertise these capabilities as available until the product UI, backend implementation, operational controls and tests confirm their release.

## Data handling and operational boundaries

- Users should submit public blockchain addresses and contract addresses only.
- Never submit private keys, seed phrases, wallet backups or authentication secrets to the scanner.
- Private reports belong to the authenticated account. Guest report import is a one-time claim flow; a report can be claimed by one account only.
- Supplemental provider capacity is shared and may be limited.
- Public documentation must not include production credentials, customer records, MFA material, private reports or server configuration.

## Source availability

This document describes the deployed product surface and observed beta behavior. The production V6.1 application/backend source is **not published in this documentation repository**. The separate [arta-security-dashboard](https://github.com/artablok/arta-security-dashboard) repository is a small static threat-feed dashboard and must not be presented as the source code for the production client workspace.

## Related projects

- [Arta Security Bot](./arta-security-bot.md)
- [Arta Security Bot source repository](https://github.com/artablok/arta-security-bot)
- [Crypto Security Research feeds](https://github.com/artablok/crypto-security-research)
- [Arta Blockchain Intelligence](https://github.com/artablok/arta-blockchain-intelligence)

## Contact

For product, integration and security enquiries: <support@artablockchain.in>.
