# Coattails

**A community treasury on Base that buys what members of the U.S. House disclose buying.**

House members publish every stock trade in a Periodic Transaction Report. Coattails reads those reports from the Clerk of the House, finds purchases that match a Coinbase tokenized stock with live onchain liquidity, and buys them with the community's USDC. Each purchase sits next to the filing that triggered it, and a report reconciles fees in against purchases out to the cent.

### How it works

- **Ingest:** parses ticker, side, dates and amount range from each filing and records the PDF's SHA-256.
- **Map:** a purchase is mirrorable when its tokenized stock has an Aerodrome USDC pool and a Chainlink NAV feed, both read onchain.
- **Buy:** `Coattails.sol` accepts each signed filing line once, inside a per-purchase cap and a daily cap, and only near Chainlink NAV.
- **Reconcile:** USDC received equals spent plus withdrawn plus held, and every purchase matches its filing, or the report fails.
- **Rank:** a leaderboard scores each lawmaker's mirrored picks from the first close after disclosure.

### Evidence

- Window from 2026-10-11: 91 filings, 219 disclosed purchases, 95 in tokenized names, 26 mirrorable today.
- On a Base mainnet fork the keeper bought all 26 and the report closed: `funded 100 = spent 78 + held 22, RECONCILED`. A tampered filing makes it fail.

### Repositories

- [coattails](https://github.com/coattails-fund/coattails): ingest, keeper, treasury contract and web app.

Built by [@kaverimeshram](https://github.com/kaverimeshram) for Base Stocks Maxxing, Meme and Community Economies track. Available to eligible users outside the United States.
