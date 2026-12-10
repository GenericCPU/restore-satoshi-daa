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
| `TIMEWARP_GRACE_PERIOD` | `7,200` | 2 hours in seconds (matches `MAX_FUTURE_BLOCK_TIME`) |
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

*(Note: Preserving the classic 2,015-interval span `pindexLast.nHeight - 2015` keeps `CalculateNextWorkRequired` byte-for-byte identical to Bitcoin 0.1 and pre-504,031 BSV/BTC validation code. The classic timewarp bug caused by the unmeasured `2016k - 1 → 2016k` step is closed cleanly by Section 2.1 below without altering Satoshi's retarget math.)*

### 2.1 Epoch-Boundary Timewarp Guard (`h >= 1,050,336` and `h % 2016 == 0`)
Under `CW-144`, timewarp attacks were blocked by continuous overlapping windows and median-of-3 timestamp selection. Restoring Satoshi's 2,016-block rule without a boundary check would re-open the classic timewarp vulnerability: a 51% attacker could set normal block timestamps to `MTP + 1` while pushing every epoch's final block (`h % 2016 == 2015`) forward, then dropping block `h % 2016 == 0` back to `MTP + 1`, driving difficulty to `POW_LIMIT` (`1`) and draining remaining subsidies.

To close this vector with minimal surface area and zero impact on honest miners, enforce one header-only consensus check on the first block of every retarget epoch starting at activation:

```text
function CheckEpochBoundaryTimestamp(header, pindexLast):
    h = pindexLast.nHeight + 1
    if h >= RESTORE_DAA_HEIGHT and (h % DIFFICULTY_ADJUSTMENT_INTERVAL) == 0:
        if int64(header.nTime) < int64(pindexLast.nTime) - TIMEWARP_GRACE_PERIOD:
            return REJECT("time-too-old-boundary")
    return ACCEPT
```

**Properties of the Timewarp Guard:**
- **Zero false positives for honest miners:** `TIMEWARP_GRACE_PERIOD = 7,200` seconds (2 hours) matches Bitcoin's existing `MAX_FUTURE_BLOCK_TIME` rule. Even if `pindexLast` (`2016k - 1`) carried the maximum legal `+2h` future clock drift, an honest miner with accurate UTC time still satisfies `header.nTime >= pindexLast.nTime - 7200`.
- **Eliminates multi-epoch timewarp:** An attacker can no longer reset timestamps back to `MTP + 1` across retarget boundaries. Maximum timestamp slack per 14-day epoch is capped at 2 hours (`<0.6%` of `POW_TARGET_TIMESPAN`).
- **Header-only & purist-compatible:** Requires only `header.nTime` and `pindexLast.nTime` on 1 out of every 2,016 blocks and leaves `CalculateNextWorkRequired` completely unchanged.

---

## 3. SPV & BRC-62 (BEEF) Validation Impact

- **Zero protocol bloat:** Block headers remain 80 bytes. No coinbase transactions, fee commitments, or Merkle proofs are needed to validate `nBits` or the epoch-boundary timestamp floor.
- **Faster forward verification:** For `h > 1,050,336`, SPV clients check equality (`header[h].nBits == header[h-1].nBits`) on 2,015 out of every 2,016 blocks—eliminating per-block 144-header ancestry walks and median-of-3 sorts on the active chain tip. At each retarget boundary (`h % 2016 == 0`), clients add a single `header[h].nTime >= header[h-1].nTime - 7200` check.
- **Historical headers (`504,031`–`1,050,335`):** Full header-chain verifiers starting from genesis must retain `CW-144` logic for blocks `504,031`–`1,050,335` (or verify from a post-`1,050,336` checkpoint).

---

## 4. Explicitly Out of Scope

To keep this final consensus upgrade minimal, auditable, and free of bikeshedding, unrelated legacy items are deliberately left untouched:

- **`SIGHASH_FORKID` (`0x40`):** Retained as mandatory BTC/BCH/BSV replay protection (Chronicle already restored OTDA opt-in via `0x20`).
- **Chronicle `tx version == 1` script rules:** Retained for legacy wallet safety (`version > 1` already has the restored rules).
- **BIP 34 / 66 / 65 / 68 / 112 / 113 & pre-Genesis P2SH:** Retained for duplicate-txid prevention, strict DER safety, active locktime usage, and preserving spendability of pre-Genesis UTXOs.
- **64-byte transaction bans (Merkle leaf/node ambiguity):** Omitted; BRC-62 (BUMP) already resolves SPV tree-depth ambiguity at the proof layer without restricting valid transaction sizes.
- **Year-2106 `uint32` `nTime` rollover:** 80 years away and cannot widen the 80-byte block header.

---

## 5. Implementation & Rollout Checklist

| Component | Relevant Code / Scope | Action Required |
|---|---|---|
| **Bitcoin SV Node** (`bitcoin-sv/bitcoin-sv`) | `src/pow.cpp` (`GetNextWorkRequired`), `src/validation.cpp` (`ContextualCheckBlockHeader`), `src/chainparams.cpp` | Add `restoreDaaHeight = 1,050,336`, Regime B transition helper, Regime C dispatch, and `TIMEWARP_GRACE_PERIOD` boundary check; unit + functional tests covering `1,050,335 → 1,050,336 → 1,052,352` and timewarp rejection |
| **Teranode** (`bsv-blockchain/teranode`) | `services/blockchain/Difficulty.go`, header validation, `services/blockassembly` | Gate `DifficultyAdjustmentWindow = 144` to `< 1,050,336`, add Regime B & C calculation, boundary timestamp check, and regression tests mirroring `Difficulty_mainnet_test.go` |
| **SPV / BRC-100 SDKs** | `bsv-blockchain/go-sdk`, `ts-stack`, `go-wallet-toolbox`, `bsv-desktop`, `1sat-stack` | Update header-chain `nBits` and epoch-boundary timestamp validators to switch at `1,050,336` |
| **Mining Pools & Stratum** | TAAL, GorillaPool, SA100, CUVVE, QDLink, Mining-Dutch, Kryptex, Molepool, Hash-Hut | Upgrade node backends and verify `getblocktemplate` / block assembly across TestNet activation |
| **Explorers & Exchanges** | WhatsOnChain, exchanges, custodians | Upgrade full nodes prior to Q1 2028; update difficulty-retarget displays |

---

## 6. Suggested 2027–2028 Schedule

- **Q1 2027:** Public review and finalization of `SPECIFICATION.md` across BSVA, Bitcoin SV Node, Teranode, and active miners.
- **Q2 2027:** Reference implementations merged in `bitcoin-sv` and `bsv-blockchain/teranode`; TestNet activation height scheduled.
- **Q3 2027:** TestNet activation and multi-epoch stress testing (including simulated pre-activation hashrate burst tests against Regime B).
- **Q4 2027 – Q1 2028:** Production releases shipped to all pools, exchanges, wallets, and SPV SDKs.
- **~April 2028 (Block `1,050,336`):** MainNet activation—last scheduled consensus change.
