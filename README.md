# Superpermutations ($n = 7$ Lower-Bound Research & Attempts Log)

Public research log and exhaustive attempts catalog for the shortest superpermutation problem on $n = 7$ symbols ($S(7) \ge 5{,}900$ in Lean 4, engine & mathematical optimizations, negative / impossibility results, and open directions toward $5{,}901\text{–}5{,}906$).

## Contents

- **[`attempts/README.md`](attempts/README.md)** — Conventions, outcome taxonomy (`proved`, `computed`, `negative`, `inconclusive`, `false`, `idea`), and schema for `attempts.tsv` (including the **`double_checked`** verification column, currently initialized to `no` pending independent re-verification).
- **[`attempts/n7.md`](attempts/n7.md)** — Full human-readable log of all **60 attempts** across our $n = 7$ campaign (`PR #1` → `ULTRA v2` → `v3.0` / `V3K_Apex`), grouped into:
  1. Lower-bound & structural breakthroughs (`21` rows)
  2. Lean 4 engine & systems optimizations (`8` rows)
  3. Soundness bugs caught & refuted (`3` rows)
  4. Negative results & impossibility verdicts (`21` rows)
  5. Open ideas & future directions (`7` rows)
- **[`attempts/attempts.tsv`](attempts/attempts.tsv)** — Machine-readable master table (one row per attempt, rendered natively by GitHub).

## Summary of $n = 7$ Lower-Bound Results

| Milestone | Key Result |
|---|---|
| **$S(7) \ge 5{,}898$** | Standalone pure-kernel $\Lambda^2 \mathbb{Z}^7$ (`(5,1,1)`) Schrijver $\vartheta'$ SDP certificate (`59` small integers, zero `native_decide`, zero multi-piece tree search: `49.12 < 50`). |
| **$S(7) \ge 5{,}900$ (PR #1)** | Complete Lean 4.35.0 build (`AlmanacSolution.olean`, `14` pure-kernel soundness bridges, `60` `native_decide` axioms): **15 h 08 m** on 14 cores (`~210 CPU-h`). |
| **$S(7) \ge 5{,}900$ (`v3.0` / `V3K_Apex`)** | All Layer 1 & Layer 2 proofs built green (`48/48` files audited, `0` `sorry`, pure `[propext, Classical.choice, Quot.sound]`) + `12/14` native shards measured live (`19.82 CPU-h`; full build **`~25.0 CPU-h`** ≈ **`~3h 08m` on 8 cores / `~1h 47m` on 14 cores**, **`~8.5×` faster than PR #1**). |
| **$S(7) \ge 5{,}901\text{–}5{,}906$** | Scaling analysis (`~110×–500×` DFS blowup per `+1` via $6r - x = 720$; single-chain bounds flip to SAT by `5,902`) and concrete global directions (Spectral-Embedding `(5,1,1)` Flow SDP, Moment-Penalized Chain Accounting, `210`-node `3`-cycle Macro-Graph Branch-and-Cut — with $S(6) = 872$ as litmus test). |

Related Lean 4 formalization PR: [StefanDjokovic/superpermutation-almanac-lean#1](https://github.com/StefanDjokovic/superpermutation-almanac-lean/pull/1).  
Format inspired by [jhalfar/superpermutations/attempts](https://github.com/jhalfar/superpermutations/tree/main/attempts).

---

*Archived 2017 C experiments (`ChaffinMethod` & checker) have been moved to [`legacy-2017/`](legacy-2017/README.md).*
