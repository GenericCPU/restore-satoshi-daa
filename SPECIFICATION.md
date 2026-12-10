# Technical Specification: Restoring Satoshi's 2,016-Block DAA at Block 1,050,336

**Status:** Draft Proposal for Ecosystem Review  
**Date:** December 2026  
**Activation Height (MainNet):** `1,050,336` (`521 × 2,016`, ~April 2028)

---

## 1. Constants

| Constant | Value | Notes |
|---|---|---|
| `CW144_ACTIVATION_HEIGHT` | `504,031` | Existing BCH/BSV `CW-144` activation (Nov 13, 2017) |
| `RESTORE_DAA_HEIGHT` | `1,050,336` | `521 × 2,016`; 336 blocks (~2.3 days) after 5th halving (`1,050,000`) |
| `DIFFICULTY_ADJUSTMENT_INTERVAL` | `2,016` | Original Bitcoin retarget epoch length |
| `POW_TARGET_TIMESPAN` | `1,209,600` | 14 days in seconds (`2016 × 600`) |
| `POW_TARGET_SPACING` | `600` | 10 minutes in seconds |
| `POW_LIMIT` | `0x00000000ffffffffffffffffffffffffffffffffffffffffffffffffffffffff` | Compact `0x1d00ffff` |

TestNet activation height should be set to an exact `2,016`-block boundary at least 6 months prior to MainNet activation (target Q2–Q3 2027) so `bitcoin-sv`, Teranode, pools, and SPV libraries exercise both the transition block and multiple subsequent retarget boundaries end-to-end.

---

## 2. Consensus Rule (`GetNextWorkRequired`)

For a candidate block at height `h` whose parent is `pindexLast` (at height `h - 1`):

### Regime A — Historical Blocks (`h < 1,050,336`)
Unchanged. Existing consensus rules apply:
- `h < 504,031`: Original Bitcoin 2,016-block DAA (and Aug–Nov 2017 EDA historical blocks).
- `504,031 <= h <= 1,050,335`: Existing `CW-144` (`GetNextCashWorkRequired`).

### Regime B — Single Anti-Ambush Transition Block (`h == 1,050,336`)
Because blocks `1,048,320`–`1,050,335` are mined under `CW-144`, `header[1,050,335].nBits` reflects only the final 144 blocks (~24 hours). Naively inheriting `header[1,050,335].nBits` (or scaling it by the 2,016-block timespan) would allow an attacker to burst `10x` hashrate for 24 hours immediately prior to `1,050,336`, spike `CW-144` difficulty `10x`, and freeze that inflated target across the entire first 2,016-block epoch (`1,050,336`–`1,052,351`).

To close this Day-0 ambush vector while remaining 100% 80-byte header-only:

```text
function GetTransitionWorkRequired(pindexLast):
    // pindexLast is at height 1,050,335
    // pindexFirst is at height 1,048,320 (h - 2016)
    pindexFirst = GetAncestor(pindexLast, 2015)

    // Use existing CW-144 GetSuitableBlock (median timestamp of block and its 2 parents)
    // to prevent boundary timestamp manipulation
    last  = GetSuitableBlock(pindexLast)   // selected from {1,050,333, 1,050,334, 1,050,335}
    first = GetSuitableBlock(pindexFirst)  // selected from {1,048,318, 1,048,319, 1,048,320}

    actualTimespan = last.nTime - first.nTime
    actualTimespan = clamp(actualTimespan, POW_TARGET_TIMESPAN / 4, POW_TARGET_TIMESPAN * 4)
    // i.e., clamped to [302,400, 4,838,400] seconds

    // Total cumulative PoW added strictly between first and last
    work = last.nChainWork - first.nChainWork

    // Projected per-block work for 600-second target spacing
    // Note: invariant to exact block count N between first and last (2013..2017)
    projectedWork = (work * POW_TARGET_SPACING) / actualTimespan

    // Convert work back to 256-bit target: target = (2^256 / projectedWork) - 1
    // Identical integer arithmetic to CW-144 ComputeTarget
    target = (2^256 / projectedWork) - 1
    if target > POW_LIMIT:
        target = POW_LIMIT

    return CompactBits(target)
```

**Properties of Regime B:**
- **Header-only:** Depends strictly on 80-byte headers `1,048,318`–`1,050,335`.
- **Ambush-resistant:** A 24-hour burst before `1,050,336` is averaged across the full 14-day chainwork window, matching the security of an established 2,016-block epoch.
- **No off-by-one distortion:** Because `work` sums `N` blocks and `actualTimespan` spans those same `N` intervals, `N` cancels cleanly.
- **Reuses existing primitives:** Both `bitcoin-sv` (`pow.cpp`) and Teranode (`services/blockchain/Difficulty.go`) already implement `GetSuitableBlock`, `CalcBlockWork`, and `target = (2^256 / work) - 1`.

### Regime C — Permanent Satoshi 2,016-Block Rule (`h > 1,050,336`)
Exact original Bitcoin Core / Satoshi 0.1 retarget rule forever:

```text
function GetSatoshiWorkRequired(pindexLast):
    h = pindexLast.nHeight + 1

    // Within an epoch, target never changes
    if (h % DIFFICULTY_ADJUSTMENT_INTERVAL) != 0:
        return pindexLast.nBits

    // Retarget at 1,052,352, 1,054,368, 1,056,384, ...
    // Preserves Satoshi's original 2,015-interval span (h - 2016 to h - 1)
    pindexFirst = GetAncestor(pindexLast, DIFFICULTY_ADJUSTMENT_INTERVAL - 1)

    actualTimespan = pindexLast.nTime - pindexFirst.nTime
    actualTimespan = clamp(actualTimespan, POW_TARGET_TIMESPAN / 4, POW_TARGET_TIMESPAN * 4)

    target = ExpandBits(pindexLast.nBits)
    target = (target * actualTimespan) / POW_TARGET_TIMESPAN
    if target > POW_LIMIT:
        target = POW_LIMIT

    return CompactBits(target)
```

*(Note: Whether `CalculateNextWorkRequired` preserves the classic 2,015-interval span `pindexLast.nHeight - 2015` for strict Satoshi / Bitcoin 0.1 parity is intentional and matches pre-504,031 BSV and BTC validation code directly.)*

---

## 3. SPV & BRC-62 (BEEF) Validation Impact

- **Zero protocol bloat:** Block headers remain 80 bytes. No coinbase transactions, fee commitments, or Merkle proofs are needed to validate `nBits`.
- **Faster forward verification:** For `h > 1,050,336`, SPV clients check equality (`header[h].nBits == header[h-1].nBits`) on 2,015 out of every 2,016 blocks—eliminating per-block 144-header ancestry walks and median-of-3 sorts on the active chain tip.
- **Historical headers (`504,031`–`1,050,335`):** Full header-chain verifiers starting from genesis must retain `CW-144` logic for blocks `504,031`–`1,050,335` (or verify from a post-`1,050,336` checkpoint).

---

## 4. Implementation & Rollout Checklist

| Component | Relevant Code / Scope | Action Required |
|---|---|---|
| **Bitcoin SV Node** (`bitcoin-sv/bitcoin-sv`) | `src/pow.cpp` (`GetNextWorkRequired`), `src/chainparams.cpp` | Add `restoreDaaHeight = 1,050,336`, Regime B transition helper, and Regime C dispatch; unit + functional tests covering `1,050,335 → 1,050,336 → 1,052,352` |
| **Teranode** (`bsv-blockchain/teranode`) | `services/blockchain/Difficulty.go`, `services/blockassembly` | Gate `DifficultyAdjustmentWindow = 144` to `< 1,050,336`, add Regime B & C calculation and regression tests mirroring `Difficulty_mainnet_test.go` |
| **SPV / BRC-100 SDKs** | `bsv-blockchain/go-sdk`, `ts-stack`, `go-wallet-toolbox`, `bsv-desktop`, `1sat-stack` | Update header-chain `nBits` validators to switch at `1,050,336` |
| **Mining Pools & Stratum** | TAAL, GorillaPool, SA100, CUVVE, QDLink, Mining-Dutch, Kryptex, Molepool, Hash-Hut | Upgrade node backends and verify `getblocktemplate` / block assembly across TestNet activation |
| **Explorers & Exchanges** | WhatsOnChain, exchanges, custodians | Upgrade full nodes prior to Q1 2028; update difficulty-retarget displays |

---

## 5. Suggested 2027–2028 Schedule

- **Q1 2027:** Public review and finalization of `SPECIFICATION.md` across BSVA, Bitcoin SV Node, Teranode, and active miners.
- **Q2 2027:** Reference implementations merged in `bitcoin-sv` and `bsv-blockchain/teranode`; TestNet activation height scheduled.
- **Q3 2027:** TestNet activation and multi-epoch stress testing (including simulated pre-activation hashrate burst tests against Regime B).
- **Q4 2027 – Q1 2028:** Production releases shipped to all pools, exchanges, wallets, and SPV SDKs.
- **~April 2028 (Block `1,050,336`):** MainNet activation—last scheduled consensus change.
