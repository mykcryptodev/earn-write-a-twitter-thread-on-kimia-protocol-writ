# Write a Twitter Thread on Kimia Protocol

Submission-ready deliverables for the [Superteam Earn bounty](https://superteam.fun/earn/listing/write-a-twitter-thread-on-kimia-protocol/) by Kimia Protocol.

| Field | Detail |
| --- | --- |
| **Bounty** | Write a Twitter Thread on Kimia Protocol |
| **Reward** | 110 USDC (1st: 60 / 2nd: 30 / 3rd: 20) |
| **Deadline** | 2026-05-26T18:29:59.000Z |
| **Winner announcement** | June 02, 2026 |
| **Sponsor contact** | [@KimiaProtocol](https://x.com/KimiaProtocol) |

---

## Deliverables

| File | Description |
| --- | --- |
| [`thread/twitter-thread.md`](thread/twitter-thread.md) | Full 17-tweet thread with character counts, metadata, and posting notes |
| [`thread/thread-plaintext.txt`](thread/thread-plaintext.txt) | Copy-paste ready version (tweets separated by `---`) |

---

## Thread summary

The thread explains **Kimia Protocol** — a Solana-native fixed-income stack that turns perpetual funding rates into tradable, guaranteed fixed yields.

**Topics covered:**

1. **The opportunity** — $10B+ idle stables and $150–300M/yr in perp funding on Solana with no real fixed-income layer
2. **What Kimia is** — six composable Anchor programs (perps, delta-neutral vault, PT/YT split, yield-AMM, intent router, kUSD)
3. **Delta-neutral vault** — USDC in, auto-hedged SOL spot + perp short, zero net price exposure, pure funding yield
4. **PT/YT tokenization** — split vault shares into Principal and Yield tokens for fixed-rate locking or leveraged funding bets
5. **Yield-AMM** — yield-space invariant that converges PT to par at maturity
6. **Lock a Fixed Rate** — flagship 3-tx flow with intent router guaranteeing minimum APY or reverting
7. **Perps as infrastructure** — real CLOB funding (not repackaged borrow rates), permissionless liquidations, Pyth oracles
8. **Market sizing** — perp volume, stablecoin float, funding paid, TVL targets
9. **Differentiators & risks** — composability, honest risk disclosure, devnet status

---

## How to post the thread

1. Open [`thread/thread-plaintext.txt`](thread/thread-plaintext.txt) or [`thread/twitter-thread.md`](thread/twitter-thread.md).
2. Post **Tweet 1** (the hook) as a new post on X/Twitter.
3. Reply to Tweet 1 with Tweet 2, then reply to Tweet 2 with Tweet 3, and so on through Tweet 17.
4. Tag `@KimiaProtocol` in the hook and CTA tweets.
5. Optional: attach screenshots from [kimia.live](https://kimia.live) or the [architecture diagram](https://docs.kimia.live/architecture).

**Suggested hashtags:** `#Solana` `#DeFi` `#FixedIncome` `#Perps`

---

## How to submit on Superteam Earn

1. Post the thread live on X/Twitter (or use a thread unroller like [Thread Reader App](https://threadreaderapp.com/) for a single link).
2. Go to the [bounty listing](https://superteam.fun/earn/listing/write-a-twitter-thread-on-kimia-protocol/).
3. Click **Submit Now**.
4. Paste the link to your live thread.
5. Add any required eligibility answers if prompted.

---

## Research sources

All claims in the thread are sourced from official Kimia documentation:

- [Kimia Protocol docs](https://docs.kimia.live)
- [Introduction & mission](https://docs.kimia.live/our-mission)
- [Architecture](https://docs.kimia.live/architecture)
- [Delta-neutral vault](https://docs.kimia.live/concepts/delta-neutral-vault)
- [PT/YT tokenization](https://docs.kimia.live/concepts/pt-yt-tokenization)
- [Yield-AMM](https://docs.kimia.live/concepts/yield-amm)
- [Fixed-rate intents](https://docs.kimia.live/concepts/fixed-rate-intents)
- [Lock a fixed rate (guide)](https://docs.kimia.live/getting-started/lock-fixed-rate)
- [Perpetuals overview](https://docs.kimia.live/perpetuals/overview)
- [FAQs](https://docs.kimia.live/resources/faqs)
- [Risks](https://docs.kimia.live/resources/risks)
- [Kimia website](https://kimia.live)

---

## Repository structure

```
.
├── README.md                      # This file — overview and submission guide
└── thread/
    ├── twitter-thread.md          # Annotated thread (character counts, metadata)
    └── thread-plaintext.txt       # Plain copy-paste format for posting
```

---

## Quality checklist

- [x] Accurate to Kimia docs (no fabricated features or numbers)
- [x] Engaging hook and clear narrative arc
- [x] All tweets under 280 characters
- [x] Covers core protocol mechanics (vault, PT/YT, AMM, intent router, perps)
- [x] Includes honest risk disclosure
- [x] Links to kimia.live and docs.kimia.live
- [x] Tags @KimiaProtocol
- [x] Copy-paste ready plaintext version included
