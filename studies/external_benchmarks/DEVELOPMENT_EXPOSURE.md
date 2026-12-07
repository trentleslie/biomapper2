# Which benchmarks informed engine changes

A benchmark whose misses were inspected while the engine was being changed is not untouched test
data for the engine that resulted. This file records, per benchmark, whether that happened, so a
reader of any reported number can tell which kind it is. It is an internal record; the preprint does
not carry it (decision: Trent, 2026-12-06).

Compiled 2026-12-06 from the merged pull requests of `trentleslie/biomapper2` (through #107) and
`Phenome-Health/biomapper2`, against `dev` at `cac7be5`. Method: every merged `fix`/`feat` PR whose
title or body names a benchmark was listed, and the bodies of those that change `src/` were read.
A PR that changes the engine and cites rows, runs or misses of a benchmark as its evidence counts as
exposure. This finds exposure that was written down. It cannot show that a benchmark with no such PR
was never looked at.

## Exposed: engine changes cite this benchmark's rows

| Benchmark or panel | Engine PRs (fork numbers) | What the PR took from it |
|---|---|---|
| NECS names (also the NECS×Xu and NECS×Arivale cross-cohort panels) | #68, #70, #98, #99, #102, #103 | #68: the 400-name NECS batch reproduced the RefMet annotator going empty under load. #70: the RefMet freeze was built from the benchmark panel names (1,669 names) and is described in the PR as corpus-bound. #98: 24 NECS×Arivale and 27 NECS×Xu case-only pairs motivated the case-robust lookup. #99: per-row NECS/Xu/Arivale node changes (39 rows) are the evidence. #102: recomputed over the NECS, Arivale and Xu runs. #103: named NECS sphingomyelin and ceramide rows are the targets. |
| Monti (Xu) expert comparison | #92 | The slash-name fix is stated to touch one of the two Monti Xu misses. |
| RefMet arm of the suite | #92 | 448 slash-bearing names returning `no_match` in suite run `suite_20260927T180639Z_d027adf7` motivated the fix. |
| HGNC human-gene gold set | #5, #6, #7 | Gene re-ranking and the curated symbol fallback were built against named genes from this set (for example TNFRSF1A, TNFRSF1B, LDLR). |

## Scorer changed after inspecting misses (engine not tuned on it, as far as recorded)

| Benchmark | PRs | Note |
|---|---|---|
| Hajjar-100 | #36, #38; engine #47 | #36 and #38 fixed scoring artifacts (first-InChIKey-only comparison; gold namespacing). #47 fixed the same first-key comparison inside the engine's `connectivity_match`. #107 names Hajjar only as a rerun to do. |
| MetaBench, SRM 1950 | #25 | KEGG prefix normalization in the scorer. |
| MetaboliteAnnotator | #28, #38 | Unique-name scoring and gold namespacing. |

A scorer change made after reading misses can also raise a number, so these are not untouched
either; the difference is that the engine's behaviour was not adjusted to them.

## No engine PR found that cites it

NLM-Gene (added in #40 as an independent gene benchmark), metLinkR, Pham 2019, LMSD, SwissLipids.
SRM 1950 and LMSD are named in #99 and #103 only in passing; the PR bodies were not read far enough
to rule out that their rows were inspected.

## Keeping this current

When an engine PR cites a benchmark's rows, runs or misses as its evidence, add the PR to the first
table in the same PR. When a new benchmark is added, list it in the last section with the date, and
say in its adapter docstring that it is meant to stay unexposed if that is the intent.
