# Empirical & Game-Theoretic Analysis: Restoring Satoshi's 2,016-Block DAA

**Date:** December 10, 2026  
**Companion Letter:** [`README.md`](./README.md) · **Specification:** [`SPECIFICATION.md`](./SPECIFICATION.md)

---

## 1. Verified Live Chain Snapshot (December 10, 2026)

All chain and ecosystem metrics below were sampled directly from public mainnet endpoints (WhatsOnChain, mempool.space, and GitHub) on December 10, 2026.

| Metric | Value | Source / Basis |
|---|---|---|
| **BSV Tip Height** | `979,253` | WhatsOnChain `/chain/info` |
| **BSV Difficulty** | `45.93 G` (`45,932,456,069.33`) | WhatsOnChain `/chain/info` |
| **BSV Implied Hashrate** | `~0.33 EH/s` (`328.8 PH/s`) | `diff × 2^32 / 600` |
| **BTC Tip Height** | `979,575` | mempool.space |
| **BTC Difficulty / 7d Hashrate** | `145.09 T` / `969.12 EH/s` | mempool.space |
| **BSV / BTC Difficulty Ratio** | **`0.032%`** (~`1 / 3,159`) | `45.93 G / 145.09 T` |
| **BSV Spot Price** | `$14.65 USD` | WhatsOnChain `/exchangerate` |
| **Current Block Subsidy** | `3.125 BSV` (`~$45.77/block`, `~$6,591/day`) | Post-840,000 halving |
| **Sampled Block Fees (50 blocks)** | Avg `0.003019 BSV` (`$0.044`), Median `0.00087 BSV` (`$0.013`), Max `0.034349 BSV` | Blocks `978,703`–`979,253` |
| **Fee Share of Miner Reward** | **`~0.10%` average** (`~0.03%` median) | **~99.9% subsidy-dependent today** |
| **Sampled Block Activity** | Avg `1,439` txs/block (max `11,871`), Avg `2.84 MB` | Blocks `978,703`–`979,253` |
| **Blocks Until `1,050,336`** | `71,083` blocks (~494 days ≈ **~16.2 months**) | Target ~April 2028 |

---

## 2. Historical Context: DAA & Protocol-Restoration Arc

| Date | Block Height | Milestone |
|---|---|---|
| **Jan 2009** | `0` | Satoshi's original 2,016-block DAA (`0.25x`–`4x` clamp per 14-day epoch). |
| **Aug 2017** | `478,559` | Bitcoin Cash fork adds Emergency Difficulty Adjustment (**EDA**: -20% if 6 blocks take >12h), triggering severe hashrate oscillation and rapid coin issuance bursts. |
| **Nov 13, 2017** | `504,031` | BCH replaces EDA with **`CW-144` / EDAA** (144-block rolling chainwork-weighted retarget using median-of-3 timestamps). BSV inherits `CW-144` in the Nov 2018 split. |
| **Feb 2020** | `620,538` | **Genesis** removes default block-size cap and restores original Bitcoin script capabilities. |
| **Apr 7, 2026** | `943,816` | **Chronicle** (`bitcoin-sv v1.2.0`) restores remaining disabled opcodes, reinstates the Original Transaction Digest Algorithm (`CHRONICLE` `0x20` sighash), relaxes malleability restrictions for `tx version > 1`, and expands script number limits. |
| **~Apr 2028 (Proposed)** | `1,050,336` | **Final Protocol Lock:** Restores Satoshi's 2,016-block DAA at the first retarget boundary after the 5th halving (`1,050,000`). |

---

## 3. Game-Theoretic Analysis: Subsidy View vs. Fee View

### 3.1 Minority-Chain Stall Risk While Subsidy Dominates
At `0.032%` of BTC hashrate (`~0.33 EH/s`) and `99.9%` subsidy dependence:

- **Single-epoch `4x` jump:** Pointing `~1.3 EH/s` (`~0.13%` of BTC hashrate) at BSV completes a 2,016-block epoch in ~3.5 days, hitting the `4x` upward clamp. Once external hash leaves, regular BSV miners face **40-minute average blocks for 56 days** and a **75% drop in daily subsidy income** (`1/4` as many blocks per day). If half of honest hash powers down, recovery stretches to **112 days**.
- **Multi-epoch `16x` trap:** Pushing through two consecutive `4x` epochs spikes difficulty `16x`, cutting honest daily subsidy pay by **93.75%** and stalling confirmation times for months or years unless miners mine at a heavy loss or fees bridge the gap. At `$14.65/BSV` (and half the subsidy after block `1,050,000`), the gross cost of executing a deliberate griefing attack is well within reach of a single medium-sized BTC pool.

### 3.2 Why Unbounded-Block Transaction Fees Break the Stall Math
As analyzed in [`case-against-switching-daa`](https://github.com/GenericCPU/case-against-switching-daa):

- **Subsidies pay per block:** `daily_subsidy = blocks_per_day × subsidy`. Slower blocks directly collapse daily miner income.
- **Unbounded fees pay per unit time:** If businesses submit a steady flow of fee-paying transactions `F` per day and blocks have no artificial size cap, each block sweeps the mempool. When difficulty jumps `4x` and blocks arrive `4x` slower, each block accumulates `4x` more transactions and pays `4x` more in fees: `(1/4 blocks/day) × (4× fees/block) = 1× daily fee revenue`.
- **Profit-switching windfall vanishes:** Swarming in with `4x` hash under a fee-funded chain does not create `4x` more business transactions—it splits the same day's fees across `4x` as many blocks, eliminating the subsidy-farming incentive that drove 2017 oscillation.

**Candid gap today:** At `0.0030 BSV`/block average fees today, fee volume must grow roughly **500x** to equal the `1.5625 BSV` post-2028 subsidy (or ~`1,000x` to equal today's `3.125 BSV` subsidy). This proposal does not assume that gap closes effortlessly; rather, it locks the final header rule while header changes are still feasible and uses the 16-month runway as an explicit deadline for fee-generating adoption.

### 3.3 Closing the Timewarp Vector on a Minority Chain
Because `CW-144` used continuous overlapping 144-block windows with median-of-3 timestamp selection, BSV has been immune to Satoshi's classic 2,016-block **timewarp bug** since November 2017. Restoring the raw 2,016-block rule without a boundary guard would re-open it: because epoch `k` spans `[2016k, 2016k + 2015]`, the transition `2016k - 1 → 2016k` goes unmeasured, letting a 51% miner push each epoch's final block forward and reset the next epoch's first block back to `MTP + 1` until difficulty collapses to `1` (`POW_LIMIT`).

Enforcing `header[h].nTime >= header[h - 1].nTime - 7200` on retarget boundaries (`h >= 1,050,336`, `h % 2016 == 0`) caps timestamp rollback to 2 hours per 14-day epoch (`<0.6%` of `POW_TARGET_TIMESPAN`), making difficulty-collapse timewarp impossible while matching Bitcoin's existing `MAX_FUTURE_BLOCK_TIME` tolerance so honest miners never trigger false rejections.

---

## 4. Why Dynamic On-Chain Triggers Fail

| Trigger Design | SPV-Safe (80-byte headers)? | Spoof-Proof? | Failure Mode |
|---|---|---|---|
| **`fees > subsidy` (average/sum window)** | **No** (headers lack fees/coinbase) | **No** (`net cost = 0 BSV`) | Miner pays 10,000 BSV fee to their own coinbase in 1 private tx, tripping activation immediately. |
| **`fees > subsidy` (median / majority window)** | **No** | **No** (`net cost = 0 BSV`) | Any >50% pool or rented external hash trips activation for zero fee cost right before launching a `4x`/`16x` stall attack. |
| **`fees > subsidy` (100% of blocks)** | **No** | **Vetoable** | Any 1% miner vetoes activation forever by mining empty/low-fee blocks. |
| **Static difficulty / chainwork threshold** | **Yes** (`nBits` is in header) | **No / Brittle** | Near-term target can be burst-triggered under `CW-144` by BTC hash; high target gets tripped by routine ASIC efficiency gains without changing BSV's `<1%` hash share. BSV headers cannot read BTC chainwork. |
| **Fixed Height: Now (~6–12 mo rollout)** | **Yes** | **Yes** | Ideologically cleanest, but absorbs stall risk immediately while subsidy is still `3.125 BSV`. |
| **Fixed Height: Block `1,050,336` (~Apr 2028)** | **Yes** | **Yes** | **Recommended balance:** 16-month runway, halves subsidy (`1.5625 BSV`) 336 blocks prior, single fork shipped now; requires public commitment against delaying if fees lag. |
| **Fixed Height: Block `1,260,000` (~Apr 2032)** | **Yes** | **Yes** | Exact LCM of halving (`6 × 210,000`) and epoch (`625 × 2,016`), but 5.3-year countdown invites Ethereum-style delay forks. |

---

## 5. Active BSV Miners & Ecosystem Stakeholders (Dec 2026)

### 5.1 On-Chain Miner Distribution (50-Block Sample, Heights `978,703`–`979,253`)

| Pool / Coinbase Tag | Sample Share | Category | Likely Post-Activation Role |
|---|---|---|---|
| **SA100** (`SA100`) | 24% (12/50) | BSV-active / private | Key stakeholder for upgrade coordination & adverse-epoch hash |
| **CUVVE** (`CUVVE`) | 14% (7/50) | BSV-active / private | Key stakeholder for upgrade coordination |
| **TAAL** (`taal.com`) | 14% (7/50) | Dedicated BSV enterprise miner | Anchor miner for Teranode rollout & enterprise fee SLAs |
| **QDLink** (`qdlnk`) | 10% (5/50) | BSV-active pool | Core pool coordination |
| **GorillaPool** (`GorillaPool.com`) | 10% (5/50) | Dedicated BSV pool + infra (`b-open-io`) | Anchor pool & `1sat-stack` / ARC infrastructure maintainer |
| **Mining-Dutch** (`Mining-Dutch`) | 10% (5/50) | Multi-coin SHA-256 pool | Must upgrade node software; likely switches away under stalls |
| **Kryptex** (`Kryptex`) | 8% (4/50) | Multi-coin pool | Must upgrade node software; likely switches away under stalls |
| **Molepool** (`molepool.com`) | 6% (3/50) | Multi-coin pool | Must upgrade node software; likely switches away under stalls |
| **Hash-Hut** (`hash-hut.net`) | 4% (2/50) | Multi-coin pool | Must upgrade node software; likely switches away under stalls |

### 5.2 Protocol, Software & Infrastructure Stakeholders

- **BSV Association (`bsv-blockchain`):** Maintainers of **Teranode** (`v0.16.1`, actively developed Dec 2026), BRC standards (BRC-62 BEEF, BRC-100), `go-sdk`, `ts-stack`, `go-wallet-toolbox`, `bsv-desktop`, `bsv-browser`, `mandala`, `broadcaster`.
- **Bitcoin SV Node Team (`bitcoin-sv/bitcoin-sv`):** Currently at `v1.2.3` (Oct 2026); delivered Genesis (2020) and Chronicle (Apr 2026).
- **GorillaPool / `b-open-io`:** `1sat-stack`, `1sat-sdk`, `1sat.app`, ARC/indexer stack.
- **TAAL Distributed Information Technologies:** Enterprise mining and transaction processing.
- **Application, Wallet & Tooling Ecosystem:** WhatsOnChain, HandCash, Yours Wallet, sCrypt (`sCrypt-Inc`), exchanges, and custodians.

---

## 6. Teranode & Software Maintenance Implications

- **Teranode (`bsv-blockchain/teranode`, `services/blockchain/Difficulty.go`):** Currently computes `CW-144` (`DifficultyAdjustmentWindow = 144`) via `GetSuitableBlock` and 144-block ancestry walks on every block. Historical edge cases in `CW-144` header caching and integer arithmetic have already required dedicated regression tests (`Difficulty_squaring_bug_test.go`, `Difficulty_block910479_test.go`, `Difficulty_verify_650284_650285_650286_standalone_test.go`).
- **Honest scope note:** Because full historical header sync from genesis must validate blocks `504,031`–`1,050,335`, legacy `CW-144` code cannot be deleted from full archival verifiers. However, locking forward consensus to Satoshi's 2,016-block rule eliminates per-block `CW-144` recalculation on the live chain tip, simplifies block assembly and SPV header verification (`2,015/2,016` blocks require only an equality check on `nBits`), and ensures Teranode reaches production with permanently fixed header rules.
