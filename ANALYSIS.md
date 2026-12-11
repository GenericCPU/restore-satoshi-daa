# Apokatastasis: Empirical & Game-Theoretic Analysis

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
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
| **BSV / BTC Difficulty Ratio** | **`0.032%`** (~`1 / 3,159`; `~0.034%` by 7d hashrate) | `45.93 G / 145.09 T` |
| **BSV Spot Price** | `$14.65 USD` | WhatsOnChain `/exchangerate` |
| **Current Block Subsidy** | `3.125 BSV` (`~$45.78/block`, `~$6,592/day`) | Post-840,000 halving |
| **Sampled Block Fees (50-block sample)** | Avg `0.003019 BSV` (`$0.044`), Median `0.00087 BSV` (`$0.013`), Max `0.034349 BSV` | Sampled across heights `978,703`–`979,253` |
| **Fee Share of Miner Reward** | **`~0.10%` average** (`~0.03%` median) | **~99.9% subsidy-dependent today** |
| **Sampled Block Activity** | Avg `1,439` txs/block (max `11,871`), Avg `2.84 MB` | Sampled across heights `978,703`–`979,253` |
| **Blocks Until `1,050,336`** | `71,083` blocks (~494 days ≈ **~16.2 months**) | Target ~April 2028 |

---

## 2. Historical Context: DAA & Protocol-Restoration Timeline

| Date | Block Height | Milestone |
|---|---|---|
| **Jan 2009** | `0` | Original Bitcoin 2,016-block DAA spec (`0.25x`–`4x` clamp per 14-day epoch). |
| **Aug 2017** | `478,559` | Bitcoin Cash fork adds Emergency Difficulty Adjustment (**EDA**: -20% if 6 blocks take >12h), causing severe hashrate oscillation and rapid coin issuance bursts. |
| **Nov 13, 2017** | `504,031` | BCH replaces EDA with **`CW-144` / EDAA** (144-block rolling chainwork-weighted retarget with median-of-3 timestamps). BSV inherits `CW-144` in the Nov 2018 split. |
| **Feb 2020** | `620,538` | **Genesis** removes default block-size caps and restores original Bitcoin script capabilities. |
| **Apr 7, 2026** | `943,816` | **Chronicle** (`bitcoin-sv v1.2.0`) restores remaining disabled opcodes and original transaction digest rules. |
| **~Apr 2028 (Proposed)** | `1,050,336` | **Apokatastasis:** Permanently restores the original 2,016-block DAA spec (with a one-block Day-0 `CW-144` unwind at `1,050,336` and zero new permanent consensus rules) at the first retarget boundary after the 5th halving (`1,050,000`). |

---

## 3. Game-Theoretic Analysis: Subsidy View vs. Fee View

### 3.1 Minority-Chain Stall Risk While Subsidy Dominates
At `0.032%` of BTC difficulty (`~0.33 EH/s`) and `99.9%` subsidy dependence:

- **Single-epoch `4x` jump:** Pointing `~1.3 EH/s` (`~0.13%` of BTC hashrate) at BSV finishes a 2,016-block epoch in ~3.5 days, hitting the `4x` upward clamp. Once external hash leaves, regular BSV miners face **40-minute average blocks for 56 days** and a **75% drop in daily subsidy pay** (`1/4` as many blocks per day). If half of honest hash shuts off, recovery stretches to **112 days**.
- **Multi-epoch `16x` trap:** Pushing through two straight `4x` epochs spikes difficulty `16x`, cutting honest daily subsidy pay by **93.75%** and stalling confirmation times for months or years unless miners mine at a heavy loss or fees fill the gap. At `$14.65/BSV` (and half the subsidy after block `1,050,000`), a deliberate griefing attack is well within reach of a single medium-sized BTC pool.

### 3.2 Why Unbounded-Block Transaction Fees Break the Stall Math
As laid out in [`case-against-switching-daa`](https://github.com/GenericCPU/case-against-switching-daa):

- **Subsidies pay per block:** `daily_subsidy = blocks_per_day × subsidy`. Slower blocks directly wipe out daily miner income.
- **Unbounded fees pay over time:** If businesses send a steady flow of fee-paying transactions `F` per day and blocks have no artificial size cap, each block sweeps the mempool. When difficulty jumps `4x` and blocks arrive `4x` slower, each block collects `4x` more transactions and pays `4x` more in fees: `(1/4 blocks/day) × (4× fees/block) = 1× daily fee revenue`.
- **The profit-switching windfall disappears:** Swarming in with `4x` hash on a fee-funded chain does not create `4x` more business activity—it just splits the same day's fees across `4x` as many blocks, killing the subsidy-farming loop that drove 2017 oscillation.

**The real gap today:** At `0.0030 BSV`/block average fees today, fee volume has to grow roughly **500x** to match the `1.5625 BSV` post-2028 subsidy (or ~`1,000x` to match today's `3.125 BSV` subsidy). Apokatastasis does not pretend that gap closes automatically—it locks the final header rule while header updates are still practical and sets a hard 16-month deadline for fee-generating adoption.

### 3.3 Why No New Permanent Timestamp Rule Is Added (Timewarp)
Restoring Bitcoin 0.1's raw 2,016-block retarget (`[2016k, 2016k + 2015]`) intentionally leaves the classic 2009 `2016k - 1 → 2016k` off-by-one untouched instead of adding a new boundary timestamp rule:

- **Timewarp is a >50% dishonest-majority attack:** A minority miner cannot pull it off—honest blocks continually advance median-time-past (`MTP`) and break the rollback. Any attacker holding >50% hashrate across multiple epochs can already double-spend, censor transactions, mine empty blocks, or reorg honest miners regardless of a timestamp floor.
- **Loud and self-defeating:** Artificially jumping timestamps forward on block `2016k - 1` and snapping them back on `2016k` to crash difficulty to `1` is trivially visible on-chain, allowing exchanges and honest miners to halt deposits and reject the malformed chain by policy.
- **Pure Bitcoin 0.1 forever:** Bitcoin 0.1 has run without a boundary timestamp patch since 2009. Leaving timestamp validation untouched keeps every block `h > 1,050,336` 100% pure Bitcoin 0.1 with zero new SPV header rules.

---

## 4. Activation Height Trade-Offs

A fixed block height keeps validation 80-byte header-only and deterministic with zero future forks:

| Activation Height | Trade-Off |
|---|---|
| **Immediate (~6–12 mo rollout)** | Cleanest on paper, but takes full stall risk immediately while the subsidy is still `3.125 BSV`. |
| **Block `1,050,336` (~Apr 2028)** | **Recommended (Apokatastasis):** ~16-month runway, halves subsidy (`1.5625 BSV`) 336 blocks prior, single restoration release shipped now; requires public commitment not to postpone if fees lag. |
| **Block `1,260,000` (~Apr 2032)** | Exact LCM of halving (`6 × 210,000`) and epoch (`625 × 2,016`), but a 5.3-year countdown invites postponement forks. |

---

## 5. Active BSV Miners & Ecosystem Stakeholders (Dec 2026)

### 5.1 On-Chain Miner Distribution (50-Block Sample Across Heights `978,703`–`979,253`)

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

- **BSV Association (`bsv-blockchain`):** Maintainers of **Teranode** (`v0.16.1`, Dec 2026), BRC-62/BRC-100 standards, `go-sdk`, `ts-stack`, and `go-wallet-toolbox`.
- **Bitcoin SV Node Team (`bitcoin-sv/bitcoin-sv`):** Currently at `v1.2.3` (Oct 2026); delivered Genesis (2020) and Chronicle (Apr 2026).
- **GorillaPool / `b-open-io`:** `1sat-stack` and ARC infrastructure.
- **TAAL:** Enterprise mining and transaction processing.
- **Explorers, Wallets & Exchanges:** WhatsOnChain, SPV wallet maintainers, exchanges, and custodians.

---

## 6. Teranode & Software Maintenance Implications

- **Teranode (`bsv-blockchain/teranode`, `services/blockchain/Difficulty.go`):** Currently computes `CW-144` (`DifficultyAdjustmentWindow = 144`) via `GetSuitableBlock` and 144-block ancestry walks on every block. Historical edge cases in `CW-144` header caching and integer arithmetic have already required dedicated regression tests (`Difficulty_squaring_bug_test.go`, `Difficulty_block910479_test.go`, `Difficulty_verify_650284_650285_650286_standalone_test.go`).
- **Archival compatibility:** Because full historical header sync from genesis still has to validate blocks `504,031`–`1,050,335`, legacy `CW-144` code cannot be deleted from full archival verifiers. Shipping the protocol restoration now—with activation locked at block `1,050,336` (~April 2028)—puts Teranode into production on permanently fixed header rules today; once the rule activates later at `1,050,336`, it eliminates per-block `CW-144` recalculation on the live chain tip and simplifies block assembly and SPV header verification (`2,015/2,016` blocks become a single equality check on `nBits`).
