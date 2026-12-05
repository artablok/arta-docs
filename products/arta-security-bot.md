# ARTA SECURITY Bot

**Product:** Arta Security Bot  
**Telegram:** [@ArtaSecurityScannerBot](https://t.me/ArtaSecurityScannerBot)  
**Public source repository:** <https://github.com/artablok/arta-security-bot>  
**Related threat-feed repository:** <https://github.com/artablok/crypto-security-research>  
**Documentation status:** 5 December 2026

ARTA SECURITY Bot is a hosted Telegram-facing blockchain token-risk service operated by Arta Blockchain. The public source repository contains selected analysis modules; it is not currently a complete self-hosting distribution.

## What the public source currently contains

The inspected `main` branch contains these analysis modules:

| Module | Observed responsibility | Scope visible in source |
|---|---|---|
| `src/goplus.js` | GoPlus token-security cross-check, including honeypot, blacklist, hidden owner, mint, proxy, pause, source verification and tax flags | GoPlus chain ID is configured as BNB Smart Chain (56) |
| `src/holders.js` | Etherscan V2 holder sampling, supply query and top-holder calculation | Chain IDs are configured for BSC (56), Ethereum (1) and Arbitrum (42161) |
| `src/liquidity.js` | Pair reserves and LP balances against dead addresses and a fixed list of locker addresses | PancakeSwap WBNB pair on BSC |
| `src/riskEngine.js` | Aggregates holder, liquidity, ownership, honeypot and GoPlus module results | Depends on additional runtime modules |

The current risk-engine source caps the aggregate score at 100 and maps scores below 35 to LOW, 35–69 to MEDIUM and 70 or higher to HIGH. It also applies an established-asset adjustment when its configured holder and WBNB-liquidity thresholds are exceeded. These are implementation details of the published module, not a claim that every hosted-bot path uses the same configuration.

## Important implementation and release limitations

The inspected public repository does **not** currently contain a complete self-hosting package:

- No published package manifest or Telegram bot entry point was present at the inspected repository root.
- The visible `riskEngine.js` imports additional modules (`web3`, `tokenInfo`, `ownership` and `honeypot`) that were not present in the inspected `src/` directory.
- The GoPlus adapter is configured for BSC; the holder adapter's multi-chain configuration does not make the liquidity or GoPlus modules multi-chain.
- The liquidity module currently targets a PancakeSwap WBNB pair and a fixed locker-address list. It is not a general LP-lock verification service across all DEXs.
- The repository does not currently provide a complete public API contract or reproducible deployment instructions.
- The repository has no license file; publication of source does not grant an implied right to redistribute or operate a commercial derivative.

For these reasons, the public repository should be described as **selected source modules for a hosted service**, not as a ready-to-run, fully open-source Telegram bot. Hosted-service behavior may differ from what can be established from this partial source tree.

## Data providers and secrets

The visible holder module reads an Etherscan V2 API key from environment variables (`ETHERSCAN_API_KEY` or `BSCSCAN_API_KEY`). Provider credentials and Telegram bot tokens must remain in server-side secret storage and must never be committed to Git, pasted into issues or included in public logs.

## Risk communication

Risk outputs are automated screening signals. They are not proof of fraud, a guarantee of safety, financial advice or a substitute for an independent contract audit. Missing provider data must be reported as unavailable rather than treated as a zero-risk result.

## Related services

- [ARTA SECURITY web platform](./arta-security-platform.md)
- [Public threat feeds and research log](https://github.com/artablok/crypto-security-research)
- [ARTA SECURITY website](https://security.artablockchain.in/)

## Contact

Product and integration enquiries: <support@artablockchain.in>.
