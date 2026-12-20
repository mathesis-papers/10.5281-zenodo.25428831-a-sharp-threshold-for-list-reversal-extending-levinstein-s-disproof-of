# A sharp threshold for list reversal extending Levinstein’s disproof of Talmage’s monotonicity conjecture

**Authors:** Haobo Ma, Wenlin Zhang

We extend Levinstein’s disproof (26 November 2026, Theorem 1) of Talmage’s monotonicity conjecture (arXiv:2611.25115v1, §4, third bullet, p. 11) by constructing lists of every length at least two that become reversible when their maximum increases by one. If the second-largest entry is m ≥ 3, splitting the maximum into two parts greater than m allows every permutation as soon as the maximum reaches 2m+3. This bound is sharp. We also classify and count the shortest reversals of (1,2,n,3).

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25428832](https://doi.org/10.5281/zenodo.25428832)
- Concept DOI: [https://doi.org/10.5281/zenodo.25428831](https://doi.org/10.5281/zenodo.25428831)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [talmage-2026-list-reversal-maximum-monotonicity](https://mathesis-omega-research.apps.chrono-ai.fun/papers/talmage-2026-list-reversal-maximum-monotonicity?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A sharp threshold for list reversal extending Levinstein’s disproof of Talmage’s monotonicity conjecture. Mathesis, version 1. https://doi.org/10.5281/zenodo.25428832

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a235b494ae170445e210d4b9d1d8ed4b0f4b8309/D5/S0/Rewriting/TalmageListReversalRefutation.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a235b494ae170445e210d4b9d1d8ed4b0f4b8309/D5/S0/Rewriting/TalmageListReversalRefutation.lean) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a235b494ae170445e210d4b9d1d8ed4b0f4b8309/D5/S0/Rewriting/TalmageListReversalRefutation.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a235b494ae170445e210d4b9d1d8ed4b0f4b8309/D5/S0/Rewriting/TalmageListReversalRefutation.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
