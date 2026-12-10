# An Open Letter to BSV Miners, Node Developers, and Businesses:
# Restoring Satoshi's 2,016-Block Difficulty Adjustment Algorithm at Block 1,050,336

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Proposed Activation Height:** Block `1,050,336` (`521 × 2,016`, ~April 2028 — first retarget boundary after the 5th halving)  
**Supporting Docs:** [Technical Specification (`SPECIFICATION.md`)](./SPECIFICATION.md) · [Empirical & Game-Theoretic Analysis (`ANALYSIS.md`)](./ANALYSIS.md)  
**Companion Paper:** [Keeping EDAA vs. Restoring Satoshi's 2,016-Block DAA Now](https://github.com/GenericCPU/case-against-switching-daa)

---

**To:** TAAL, GorillaPool, SA100, CUVVE, QDLink, Mining-Dutch, Kryptex, Molepool, Hash-Hut, the BSV Association, the Bitcoin SV Node & Teranode engineering teams, wallet and SPV library maintainers, exchanges, and businesses building on BSV

---

## Summary

With **Genesis (February 2020, block `620,538`)** and **Chronicle (April 7, 2026, block `943,816`)** now active on mainnet, Bitcoin SV has restored the original Bitcoin script and transaction protocol (retaining only mandatory `SIGHASH_FORKID` replay protection and narrow safety/compatibility rules such as BIP 34/66 and `version == 1` malleability guards). One major proof-of-work and block-header divergence remains: the **144-block rolling Difficulty Adjustment Algorithm (`CW-144` / EDAA)** inherited from Bitcoin Cash in November 2017.

This letter proposes **one final, scheduled consensus upgrade—deployed in 2027, activating at block `1,050,336` (~April 2028)**—to permanently restore Satoshi Nakamoto's original **2,016-block difficulty adjustment rule**, completing protocol restoration while the network is still small enough to update block-header validation cleanly.

---

## 1. Why We Cannot Wait Until Global Adoption

The Difficulty Adjustment Algorithm is embedded directly into **80-byte block-header validation (`nBits`)**. Every full node, mining pool, exchange, hardware device, SPV wallet, and BRC-62/BRC-100 verifier enforces it.

- **Today**, coordinating a header-validation upgrade across `bitcoin-sv` (`v1.2.3`), Teranode (`v0.16.1`), active mining pools, and SDKs is achievable—as Chronicle's clean April 2026 activation just demonstrated.
- **After global adoption**, changing block-header rules across millions of embedded wallets, enterprise SPV verifiers, and global businesses becomes practically impossible.

Waiting until BSV holds majority SHA-256d hashrate effectively **locks `CW-144` in forever**. If Satoshi's original 2,016-block rule is the permanent rule Bitcoin is meant to run on, the final consensus change must be shipped now so block-header rules never have to be changed again.

---

## 2. Why Fees—Not Subsidies—Make the 2,016-Block Rule Work

The standard objection to removing `CW-144` is straightforward and mathematically valid **under a subsidy-only model**:

- As of December 10, 2026, BSV holds **`~0.032%`** of BTC's SHA-256d hashrate (`~0.33 EH/s` vs. `~969 EH/s`), and average block fees (`~0.0030 BSV`) represent **`~0.1%`** of miner pay against the `3.125 BSV` block subsidy.
- Under fixed per-block subsidies, external miners can swarm BSV, force a `4x` (or multi-epoch `16x`) difficulty jump, cut daily honest-miner revenue by 75%–94%, and stall blocks for weeks or months.

That stall math depends on one assumption: **miners are paid per block rather than over time**.

- **Subsidies pay per block:** slower blocks directly cut daily revenue.
- **Unbounded transaction fees pay over time:** when difficulty spikes `4x` and blocks take 40 minutes instead of 10, four times as many business transactions accumulate in the mempool, paying **4x the fees per block** and keeping daily fee revenue intact. Equally, external profit-switchers cannot earn extra fees by spinning blocks faster—they only split the same day's business activity across more blocks.

BSV's entire purpose is to move off the block subsidy and run on transaction fees from unbounded blocks. Keeping `CW-144` indefinitely treats BSV as permanently subsidy-dependent.

---

## 3. Why Block `1,050,336` (~April 2028) Instead of a Dynamic Trigger

A natural question is whether we could ship the hard fork now and activate it automatically once `fees > block subsidy` or once difficulty crosses a threshold. Both fail under technical and game-theoretic scrutiny (see [`ANALYSIS.md`](./ANALYSIS.md) for the full breakdown):

1. **`fees > subsidy` is spoofable at zero cost and breaks SPV:** Miners collect fees in their own coinbase (`net cost = 0 BSV`). One private self-spend paying 10,000 BSV trips any average window in a single block; any >50% pool or briefly rented external hash can trip a median window immediately before launching a stall attack; requiring 100% of blocks gives any 1% miner an eternal veto by mining empty blocks. Worse, 80-byte block headers contain no fee totals, breaking pure header-only SPV validation.
2. **Static difficulty thresholds are also brittle:** External BTC hash can burst-trigger a near-term threshold under `CW-144`, while a high static difficulty target gets tripped by routine ASIC efficiency gains even if BSV stays `<1%` of hash share (and BSV headers cannot read BTC's chainwork).

A **fixed block height** hard-coded once now preserves pure 80-byte SPV, cannot be spoofed or vetoed, and requires zero future forks.

**Block `1,050,336` (`521 × 2,016`)** is the cleanest activation anchor:

- **~16-month rollout runway** (~71,083 blocks from height `979,253`)—long enough for disciplined engineering, TestNet dry runs, and ecosystem rollout across `bitcoin-sv`, Teranode, pools, exchanges, and SPV SDKs, yet short enough to stay credible without turning into a multi-year punt.
- **Aligned with the 5th halving:** activates 336 blocks (~2.3 days) after block `1,050,000` cuts the block subsidy in half (`3.125 → 1.5625 BSV`).
- **Concrete forcing function:** gives Teranode production deployments and fee-generating businesses a firm, unmovable deadline.

---

## 4. Technical Specification Overview

Full consensus rules and pseudocode are documented in [`SPECIFICATION.md`](./SPECIFICATION.md). In brief:

1. **Historical validation (`504,031 <= h <= 1,050,335`):** Unchanged (`CW-144`). Nodes and SPV verifiers continue validating historical headers deterministically.
2. **Anti-ambush transition boundary (`h == 1,050,336`):** Because blocks `1,048,320`–`1,050,335` are still mined under `CW-144`, naively inheriting `header[1,050,335].nBits` would let an attacker spike difficulty `10x` with a 24-hour burst right before activation and freeze that target for 2,016 blocks. At `h == 1,050,336` only, the initial target is computed from the **aggregate chainwork and clamped timespan across the full preceding 2,016-block window (`1,048,320`–`1,050,335`)**, using only 80-byte headers.
3. **Permanent Satoshi rule (`h > 1,050,336`):** Target remains constant across every 2,016-block epoch and retargets at every `h % 2016 == 0` (`1,052,352`, `1,054,368`, …) using Satoshi's original Bitcoin `CalculateNextWorkRequired` rule (`[0.25x, 4x]` clamp, `1,209,600`-second target timespan).
4. **Epoch-boundary timewarp guard (`h >= 1,050,336`, `h % 2016 == 0`):** Because restoring the 2,016-block DAA would otherwise re-open Satoshi's classic timewarp bug (which `CW-144` prevented via overlapping windows), the first block of every retarget epoch must satisfy `header[h].nTime >= header[h - 1].nTime - 7200`. Matching Bitcoin's existing 2-hour future-time tolerance guarantees zero false positives for honest miners while keeping Satoshi's retarget math completely untouched.
5. **No fallback or override—and no unrelated scope:** No secondary DAA, no emergency retarget, no dynamic switches, and no unrelated script/transaction changes.

---

## 5. Candid Acknowledgment of Transition Risks & Mitigations

This proposal does not pretend transition risk disappears automatically by April 2028:

- **Fee-volume gap:** Today's average block fees (`~0.003 BSV`) must grow roughly **500x** to match the post-halving `1.5625 BSV` subsidy. If fee volume lags by April 2028, BSV will still be largely subsidy-funded at activation and exposed to temporary slow-block periods if external hash bursts onto the chain.
- **Profit-switching pools:** Multi-coin pools currently mining BSV (Mining-Dutch, Kryptex, Molepool, Hash-Hut) will naturally switch away during high-difficulty epochs. Core block production during adverse epochs will depend on BSV-aligned miners (TAAL, GorillaPool, SA100, CUVVE, QDLink) and real fee-paying demand.
- **51% attacks remain orthogonal:** Neither `CW-144` nor Satoshi's 2,016-block rule prevents majority-hashrate reorgs; only growing economic value and hashrate closes that risk.

**Practical mitigations during the 2027–2028 runway (all outside consensus):**

- **Anti-ambush initialization at `1,050,336`** closes the 24-hour Day-0 difficulty trap, and the **2-hour epoch-boundary timestamp floor** closes the classic timewarp exploit without altering Satoshi's retarget math.
- **Public No-Delay Pledge:** Node teams and miners commit upfront not to fork to postpone `1,050,336`, avoiding Ethereum-style *difficulty bomb* credibility erosion.
- **Fee-backed SLA agreements:** Enterprise users and aligned pools can contractually commit fee volume or standby hash to keep blocks clearing during temporary difficulty spikes—strictly at the market layer, never in consensus.

---

## 6. Call to Action

We invite BSV miners, the BSV Association, Teranode and Bitcoin SV Node engineers, wallet maintainers, exchanges, and businesses building on BSV to:

1. **Review and critique** [`SPECIFICATION.md`](./SPECIFICATION.md) and [`ANALYSIS.md`](./ANALYSIS.md)—specifically the `1,050,336` activation height and the anti-ambush boundary formula.
2. **Coordinate one final consensus release in 2027** across `bitcoin-sv` (`src/pow.cpp`), `bsv-blockchain/teranode` (`services/blockchain/Difficulty.go`), BRC-62/BRC-100 SDKs, and mining pool stratum stacks, preceded by a TestNet dry run.
3. **Complete the protocol-restoration arc once and for all:** Genesis (2020) → Chronicle (2026) → Satoshi's 2,016-Block DAA (`1,050,336`, ~April 2028)—and never change consensus again.

---

## License

Licensed under [CC BY 4.0 International](./LICENSE).
