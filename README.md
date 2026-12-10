# Apokatastasis: Restoring the Original 2,016-Block DAA Spec at Block 1,050,336

*An Open Letter to BSV Miners, Node Developers, and Businesses*

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Upgrade Name:** **Apokatastasis**  
**Proposed Activation Height:** Block `1,050,336` (`521 × 2,016`, ~April 2028 — first retarget boundary after the 5th halving)  
**Supporting Docs:** [Technical Specification (`SPECIFICATION.md`)](./SPECIFICATION.md) · [Empirical & Game-Theoretic Analysis (`ANALYSIS.md`)](./ANALYSIS.md)  
**Companion Paper:** [Keeping EDAA vs. Restoring the Original 2,016-Block DAA Now](https://github.com/GenericCPU/case-against-switching-daa)

---

**To:** TAAL, GorillaPool, SA100, CUVVE, QDLink, Mining-Dutch, Kryptex, Molepool, Hash-Hut, the BSV Association, the Bitcoin SV Node & Teranode engineering teams, wallet and SPV library maintainers, exchanges, and businesses building on BSV

---

## Summary

With **Genesis (2020)** and **Chronicle (April 2026)** now active on mainnet, Bitcoin SV has restored the original Bitcoin script and transaction protocol. One major proof-of-work and block-header divergence remains: the **144-block rolling Difficulty Adjustment Algorithm (`CW-144` / EDAA)** inherited from Bitcoin Cash in November 2017.

This letter proposes **Apokatastasis**—one final, scheduled consensus upgrade targeting MainNet activation at **block `1,050,336` (~April 2028)**—to permanently restore **the original 2,016-block DAA specification** while the network is still small enough to update block-header validation cleanly.

---

## 1. Why We Cannot Wait Until Global Adoption

The Difficulty Adjustment Algorithm lives directly inside **80-byte block-header validation (`nBits`)**. Every full node, mining pool, exchange, hardware device, SPV wallet, and BRC-62/BRC-100 verifier enforces it.

- **Today**, shipping a clean header-validation upgrade across `bitcoin-sv` (`v1.2.3`), Teranode (`v0.16.1`), active mining pools, and SDKs is completely doable—Chronicle's smooth April 2026 activation just proved that.
- **After global adoption**, changing block-header rules across millions of wallets, embedded devices, and enterprise SPV verifiers breaks too much of the world to pull off.

Waiting until BSV holds majority SHA-256d hashrate effectively **locks `CW-144` in forever**. If the original 2,016-block DAA spec is the permanent rule Bitcoin is supposed to run on, we have to ship that final consensus change now so block-header rules are set in stone and never touched again.

---

## 2. Why Fees—Not Subsidies—Make the Original DAA Spec Work

The standard objection to removing `CW-144` is simple, and **under a subsidy-only model it is completely right**:

- As of December 10, 2026, BSV sits at **`0.032%`** of BTC's difficulty (`~0.33 EH/s` vs. `~969 EH/s`), and average block fees (`~0.0030 BSV`) make up **`~0.10%`** of miner pay against the `3.125 BSV` block subsidy.
- Under fixed per-block subsidies, external miners can swarm BSV, force a `4x` (or multi-epoch `16x`) difficulty jump, cut daily honest-miner pay by 75%–94%, and stall blocks for weeks or months.

That stall math depends on one hidden assumption: **miners are paid per block instead of over time**.

- **Subsidies pay per block.** Slower blocks directly cut daily pay.
- **Unbounded transaction fees pay over time.** When difficulty jumps `4x` and blocks take 40 minutes instead of 10, four times as many business transactions accumulate in the mempool, paying **4x the fees per block** and holding daily fee revenue steady. Just as importantly, external profit-switchers cannot earn extra fees by spinning blocks faster—they only split the same day's business activity across more blocks.

BSV's entire thesis is that real businesses operating on unbounded blocks pay the transaction fees that sustain Bitcoin as the subsidy halves toward zero. **If businesses are running on BSV and paying fees, blocks will get mined.** Keeping `CW-144` indefinitely treats BSV as permanently subsidy-dependent.

---

## 3. Why Block `1,050,336` (~April 2028)

A **fixed block height** hard-coded once preserves pure 80-byte SPV, is deterministic across every node and wallet, and requires zero future forks. **Block `1,050,336` (`521 × 2,016`)** is the cleanest anchor:

- **~16 months of runway** (`71,083` blocks from height `979,253`)—enough time for engineering, TestNet dry runs, and rollout across `bitcoin-sv`, Teranode, pools, exchanges, and SPV SDKs, without punting five years out.
- **Aligned with the 5th halving:** activates 336 blocks (~2.3 days) after block `1,050,000` cuts the block subsidy in half (`3.125 → 1.5625 BSV`).
- **A firm deadline:** gives Teranode deployments and fee-generating businesses a fixed, unmovable target.

---

## 4. Technical Overview

Full consensus rules and pseudocode are in [`SPECIFICATION.md`](./SPECIFICATION.md). In short:

1. **Historical validation (`504,031 <= h <= 1,050,335`):** Unchanged (`CW-144`). Full nodes and SPV verifiers keep validating historical headers identically.
2. **Anti-ambush transition boundary (`h == 1,050,336`):** Because blocks `1,048,320`–`1,050,335` are still mined under `CW-144`, naively carrying over `header[1,050,335].nBits` would let an attacker burst `10x` hash for 24 hours right before activation and freeze that spiked target for 2,016 blocks. At `h == 1,050,336` only, the starting target is computed from the **total chainwork and clamped timespan across the full preceding 2,016-block window (`1,048,320`–`1,050,335`)**, using only 80-byte headers.
3. **Original 2,016-block DAA spec (`h > 1,050,336`):** Target stays constant across every 2,016-block epoch and retargets at every `h % 2016 == 0` (`1,052,352`, `1,054,368`, …) using the original Bitcoin `CalculateNextWorkRequired` logic (`[0.25x, 4x]` clamp, `1,209,600`-second target timespan).
4. **Epoch-boundary timewarp guard (`h >= 1,050,336`, `h % 2016 == 0`):** Restoring the raw 2,016-block DAA would re-open the classic 2009 timewarp bug (which `CW-144` blocked through overlapping windows). Requiring `header[h].nTime >= header[h - 1].nTime - 7200` on the first block of every retarget epoch closes timewarp completely. Because 7,200 seconds matches Bitcoin's existing 2-hour future-time tolerance, honest miners never hit false rejections and the original retarget math stays untouched.
5. **No fallbacks and no scope creep:** No secondary DAA, no emergency retarget, and no unrelated script or transaction changes.

---

## 5. Transition Risks and Safeguards

Setting a fixed activation height does not remove transition risk:

- **The fee-volume gap:** Average block fees (`~0.0030 BSV`) need to grow roughly **500x** to match the post-halving `1.5625 BSV` subsidy. If fee volume still lags in April 2028, BSV remains mostly subsidy-funded at activation and exposed to slow-block stretches after external hash bursts.
- **Profit-switching pools will leave during spikes:** Multi-coin pools (Mining-Dutch, Kryptex, Molepool, Hash-Hut) will point elsewhere during high-difficulty epochs, leaving BSV-aligned miners (TAAL, GorillaPool, SA100, CUVVE, QDLink) and fee-paying demand to carry rough epochs.

**Safeguards:**

- **Consensus guards:** The Day-0 anti-ambush rule eliminates the 24-hour activation trap, and the 2-hour boundary floor closes timewarp without altering the original retarget formula.
- **No postponement forks:** Node teams and miners commit upfront not to fork to push `1,050,336` back.
- **Fee-backed SLAs:** Enterprise users and aligned pools can contractually backstop fee volume or standby hash during temporary spikes—off-chain, never in consensus.

---

## 6. What Happens Next

**Ship the hard fork now; activate it later.** Apokatastasis puts the final consensus rule into node, pool, and SPV software now—while header updates are still practical—so activation triggers automatically at **block `1,050,336` (~April 2028)** with no further consensus changes ever needed.

If you mine, maintain node software or SPV libraries, run an exchange, or build a business on BSV, here is the ask:

1. **Review and challenge** [`SPECIFICATION.md`](./SPECIFICATION.md) and [`ANALYSIS.md`](./ANALYSIS.md)—especially the `1,050,336` activation height, the anti-ambush transition formula, and the epoch-boundary timewarp guard.
2. **Ship the final hard fork now:** finalize the spec, validate on TestNet, and release MainNet support with the `1,050,336` activation height baked into `bitcoin-sv` (`src/pow.cpp`), `bsv-blockchain/teranode` (`services/blockchain/Difficulty.go`), BRC-62/BRC-100 SDKs, and mining pool stratum stacks.
3. **Let activation happen later on its own:** once the hard fork is shipped, consensus is frozen (**Genesis (2020) → Chronicle (2026) → Apokatastasis hard fork now, activating at `1,050,336` / ~April 2028**). Miners, exchanges, and businesses then have the full runway up to block `1,050,336` to upgrade to that release before the rule activates automatically—and consensus is never changed again.

---

## License

Licensed under [CC BY 4.0 International](./LICENSE).
