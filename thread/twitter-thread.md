# Twitter Thread: Kimia Protocol

**Author note:** Post tweets in order as replies to the hook tweet. Tag `@KimiaProtocol` in the hook and CTA. Optional media: architecture diagram from [docs.kimia.live/architecture](https://docs.kimia.live/architecture), or Kimia terminal screenshots from [kimia.live](https://kimia.live).

---

## Tweet 1 — Hook

```
Solana has $10B+ in idle stables and $150–300M/yr in funding paid by perp longs.

But there's no real fixed-income layer for it.

@KimiaProtocol is building one — and it's not another yield wrapper.

Here's how they turn perp funding into tradable, guaranteed fixed rates 🧵
```

**Characters:** 273

---

## Tweet 2 — What is Kimia?

```
What is Kimia?

A Solana-native fixed-income stack:

→ On-chain perps (CLOB)
→ Delta-neutral yield vault
→ PT/YT tokenization
→ Yield-space AMM
→ Intent router (guaranteed APY)

6 Anchor programs. Zero custodians. Fully composable.

docs.kimia.live
```

**Characters:** 248

---

## Tweet 3 — The problem

```
The problem:

Perp funding has historically paid double-digit APY to shorts.

But the winners are CEX desks, market makers, and degens running custom infra.

Everyone else sits in 4% stable yields wondering why DeFi feels broken.

Kimia exists to fix that.
```

**Characters:** 256

---

## Tweet 4 — Real funding, not rebundled borrow

```
Most "funding vaults" repackage borrow rates and call it yield.

Kimia built the CLOB itself.

Longs pay shorts directly on-chain. Every rate you earn comes from real leverage demand — not an opaque backend rebundling someone else's APY.

That's the difference.
```

**Characters:** 261

---

## Tweet 5 — Delta-neutral vault

```
The yield engine: delta-neutral vault

Deposit USDC → the vault:
• Buys wSOL (spot leg)
• Opens a matching SOL-PERP short

Net SOL exposure = 0
You earn funding without betting on price

 +1 SOL spot
 -1 SOL perp
 ─────────────
  0 → pure funding yield
```

**Characters:** 252

---

## Tweet 6 — PT / YT tokenization

```
Raw vault yield isn't enough for treasuries.

They need fixed rates. Tradable instruments.

Kimia splits vault shares into:

• PT → redeems 1:1 at maturity
• YT → captures all funding until maturity

Two tokens. One position. Your choice.
```

**Characters:** 238

---

## Tweet 7 — Use cases for PT and YT

```
What you can do with PT + YT:

Buy PT → lock a fixed rate (zero-coupon bond style)
Buy YT → leveraged bet on funding staying high
Sell YT upfront → get prepaid yield today, hold PT to maturity

Hold vault shares → earn funding directly

Same vault. Multiple strategies.
```

**Characters:** 269

---

## Tweet 8 — Yield-AMM

```
Classic AMMs don't work for yield tokens.

PT is worth 1 underlying at maturity — price must converge to par.

Kimia's yield-AMM uses a yield-space invariant so PT pools decay into a 1:1 peg as maturity approaches.

Fixed rates = market-discovered.
```

**Characters:** 248

---

## Tweet 9 — Lock a fixed rate (flagship flow)

```
The flagship flow: Lock a Fixed Rate

1️⃣ Deposit USDC → vault shares + auto hedge
2️⃣ Split → PT + YT
3️⃣ Sell YT on the AMM → prepaid yield
4️⃣ Intent router verifies: achieved APY ≥ your target

If the rate doesn't clear? The tx reverts. Your tokens stay in your wallet.
```

**Characters:** 273

---

## Tweet 10 — Worked example

```
Example (30-day tenor):

Deposit 1,000 USDC
Target: 25% APY

→ Vault gives you 1,000 shares
→ Split into 1,000 PT + 1,000 YT
→ Sell YT for ~20.5 shares of upfront yield
→ Keep PT to redeem full principal at maturity

Intent router enforces your minimum — or nothing executes.
```

**Characters:** 275

---

## Tweet 11 — Intent router

```
Why 3 transactions?

Solana tx limits make one atomic bundle impossible.

The intent-router attests the full flow succeeded across steps.

Rate below target? Step 3 reverts.

IntentFulfilled = publicly verifiable proof on-chain.
```

**Characters:** 228

---

## Tweet 12 — Perps as infrastructure

```
Perps aren't a side product — they're the yield source.

V1:
• SOL-PERP, USDC collateral
• Up to 10× leverage
• Pyth Hermes pull oracles
• Permissionless liquidations
• Market, limit, post-only orders

V2 adds BTC, ETH, and multi-collateral margining.
```

**Characters:** 251

---

## Tweet 13 — Market sizing

```
The market Kimia is sizing:

📊 $1.5–2B/day Solana perp volume
💵 $10–13B idle stables on Solana
💰 $150–300M/yr funding paid by longs
🎯 $50–200M vault TVL target

Crypto's largest funding-rate yield source — finally tokenized and tradeable.
```

**Characters:** 238

---

## Tweet 14 — Differentiators

```
What sets Kimia apart:

❌ Repackaged borrow rates
✅ Real CLOB funding from longs

❌ Monolithic, custodial backend
✅ 6 separate Anchor programs, your keys

❌ "Hope the AMM holds your rate"
✅ Intent router: fulfill at target or revert

Composability over custody.
```

**Characters:** 261

---

## Tweet 15 — Risks (honest)

```
Kimia is upfront about risks:

• Sustained negative funding can hit NAV
• Vault auto-pauses after 24h if insurance fund is depleted
• Smart contract risk (audited, not zero)

Fixed income on-chain isn't risk-free.

docs.kimia.live/resources/risks
```

**Characters:** 248

---

## Tweet 16 — Composability

```
Every layer is independently callable:

• delta-vault
• split-engine
• yield-amm
• kimia-perp
• intent-router
• kusd-mint (programmable stablecoin w/ T+1 settlement)

Integrate via CPI. Build your own UI. Fork the repo.

No SDK gatekeeping.
```

**Characters:** 240

---

## Tweet 17 — CTA

```
Where to start:

🌐 kimia.live
📚 docs.kimia.live
🐦 @KimiaProtocol

Devnet is live. Mainnet is next.

"Own the rate. Trade the yield."

If you're serious about fixed income on Solana, this is the stack to watch.
```

**Characters:** 209

---

## Thread metadata

| Field | Value |
| --- | --- |
| Topic | Kimia Protocol — Solana fixed income |
| Tweet count | 17 |
| Suggested hashtags | `#Solana` `#DeFi` `#FixedIncome` `#Perps` |
| Primary links | [kimia.live](https://kimia.live), [docs.kimia.live](https://docs.kimia.live) |
| Sponsor contact | [@KimiaProtocol](https://x.com/KimiaProtocol) |
| Sources | [Kimia docs](https://docs.kimia.live), [FAQs](https://docs.kimia.live/resources/faqs), [Architecture](https://docs.kimia.live/architecture), [Our Mission](https://docs.kimia.live/our-mission) |
