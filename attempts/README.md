# Attempts: what was tried, what worked, and what did not work

This is a public, exhaustive log of our attempts on superpermutations — including proved theorems, Lean 4 formalizations, engine optimizations, dead ends, impossibility results, soundness bugs caught during audits, and open directions. The format is modeled on [`jhalfar/superpermutations/attempts`](https://github.com/jhalfar/superpermutations/tree/main/attempts), with an added **`double_checked`** column tracking whether an independent agent or verifier has re-checked the row.

The first page is [`n7.md`](n7.md), covering our full $n = 7$ lower-bound campaign ($S(7) \ge 5{,}900$ in Lean 4, PR #1 → ULTRA v2 → `v3.0` / `V3K_Apex`, and exploration toward $5{,}901\text{–}5{,}906$). The machine-readable master table is [`attempts.tsv`](attempts.tsv) (one row per attempt).

## How to read an outcome

Every row ends in one of six outcome words:

- `proved`: a written mathematical proof or a Lean 4 kernel proof (`[propext, Classical.choice, Quot.sound]` and/or `native_decide` where noted). The `result` column specifies which.
- `computed`: a program produced the result or timing. The `result` column notes how it was verified.
- `negative`: a finished run, proof, or measurement that gave no gain (or a regression / infeasibility) inside the stated caps. It does not necessarily mean the idea is dead in every form, unless an exact impossibility theorem is noted in `result`.
- `inconclusive`: stopped, hit a resource limit, or undecided either way.
- `false`: a counterexample or soundness violation exists, and `result` gives the exact reason.
- `idea`: proposed direction, not yet run.

## The `double_checked` column

Every row carries a `double_checked` status (`no` or `yes`):

- `no`: not yet independently re-verified by a separate re-check pass (**all rows are currently initialized to `no`** pending a dedicated future re-verification pass).
- `yes`: independently re-checked and confirmed (code, numbers, and mathematical claims verified from scratch).

## The columns of `attempts.tsv`

Tab-separated, with the header on line 1. No straight double quotes inside any field (so GitHub renders the TSV natively as an interactive table); use curly quotes “ ” or single quotes `'`.

| column | meaning |
|---|---|
| `id` | short stable identifier, e.g. `n7-lb-01`, `n7-tool-01`, `n7-neg-01`, `n7-idea-01` |
| `n` | the `n` of the problem (`7`, or `5..7` when tested across smaller `n`) |
| `group` | `lower` (lower bound), `upper` (words), `structure` (theorems / anatomy), or `tool` (engine / Lean systems) |
| `target` | what it was aimed at: a bound, component (`K0..K3`, `S1..S5`), or claim |
| `method` | concise description of the approach |
| `scale` | what was actually run: nodes, CPU hours, buckets, files, or `not run` for an idea |
| `caps` | the family, assumptions, and limits the verdict holds under |
| `outcome` | one of `proved`, `computed`, `negative`, `inconclusive`, `false`, `idea` |
| `double_checked` | `no` (default until independently re-verified) or `yes` |
| `result` | the key measured number, speedup, theorem, or exact failure reason |
| `date` | date the row was logged (`YYYY-MM-DD`) |
| `who` | who ran or proved it |
| `link` | related PR, file, or report reference if available |
| `retest` | what would change the verdict (e.g. offline certificate mode, uncapped audit, new global theorem) |
