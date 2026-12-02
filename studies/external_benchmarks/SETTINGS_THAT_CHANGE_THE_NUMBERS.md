# Settings that change the numbers

Every setting below changes a benchmark result **without raising an error**. Record each one in the
run's provenance, and hold it fixed when two runs are compared. If a comparison crosses one of these
settings, it measures the setting, not the engine.

Checked against the code on `dev` at `cac7be5` (2026-12-02). Each magnitude names the run it was
recomputed from (paths under `~/external_benchmark_runs/`); magnitudes without a run artifact were
removed.

| Setting | Where | Hold it at | What goes wrong silently |
|---|---|---|---|
| `KESTREL_API_URL` (backend) | `src/biomapper2/config.py` (default `PUBLIC_KESTREL_API_URL`) | The same backend for every run in a comparison; record the `/metagraph` version and its source lists (`primary_knowledge_sources`, `aggregator_knowledge_sources`, `supporting_data_sources` as of KRAKEN 2.3.0) | Builds are all labelled `graph: kraken` but carry different sources: the former internal build included SPOKE, the public one does not, and the top-1 hit changes between them, including whole-namespace flips (observed 2026-08-04; not re-measurable, the internal host is gone). Read the source lists, never the `graph` label. `runner.py` still reads the pre-2.3.0 `knowledge_sources` key, so its manifest records `n_knowledge_sources: 0` without error. |
| HTTP cache (`BIOMAPPER2_CACHE_DIR`, default `PROJECT_ROOT/cache`) | `utils.py` (Kestrel, 1 h, caches POST), `annotators/metabolomics_workbench.py` (7 days), `core/structure_resolver.py` (`structure_http`, no expiry) | A fresh cache directory per repeat when measuring run-to-run variance or external-service behaviour; otherwise record whether the cache was cold or warm | Back-to-back repeats replay the cache, so "variance = 0" can be replay, not determinism. A cold run can also differ from a warm one: when RefMet or PubChem fail transiently, resolution falls back to hybrid search and can land on a different node (observed 2026-08-04). |
| `REFMET_FREEZE_MODE` (`off` / `frozen` / `live_backup`), `REFMET_SNAPSHOT_PATH`, `REFMET_LIVE_API_FALLBACK` | `src/biomapper2/config.py` | `frozen` for benchmark reproducibility; record the mode and the snapshot path | Unset mode becomes `frozen` if a snapshot path is set, else `off`. Live `/match` has drifted twice without notice (2026-11-10: `refmet_id` dropped; 2026-11-12: no-match on shorthand fatty-acid names), and the 7-day annotator cache makes rows flip one at a time as entries expire. Before blaming an engine change for a metabolite regression, compare `certificate_refmet_availability` between the runs. |
| `BIOMAPPER2_TIER_B_SNAPSHOT_PATH`, `BIOMAPPER2_TIER_B_ENABLED` | `src/biomapper2/config.py` (`resolve_tier_b_state`) | Same freeze file (and its derived version) across compared runs | Whether Tier B serves from a freeze, live, or not at all changes which rows resolve from the hot path. |
| `BIOMAPPER2_RERESOLUTION_ENABLED` | `src/biomapper2/config.py`, `mapper.py` | Record it; report abstention only from runs where it is on and Tier B is active | When unset, `refusal_reason` is never written, so a CONTRADICTED certificate still reports `resolved` and the refusal rate reads as 0. Even when on, refusal flags the answer and keeps `chosen_kg_id`. |
| `provided_id_columns` naming | `core/normalizer/normalizer.py` (`determine_vocab`, fuzzy by default) | One column per vocabulary, named for it (`PUBCHEM`, `HMDB`, `KEGG`, `CHEBI`, `RM`), holding bare local ids | A single column of pre-built CURIEs named `provided_ids` fuzzy-matched to `PR` (Protein Ontology): every id was rejected and the run still printed a plausible accuracy (observed 2026-08-04). Assert `chosen_kg_id_provided` is non-empty before reading a provided-ID arm. |
| `vocab` argument | `core/annotators/kestrel_hybrid.py` (`preferred_prefixes`) | Treat it as a preference | It re-ranks candidates; it does not filter them. A node outside the requested vocabulary can still be `chosen_kg_id`. |
| Structure-oracle scorer variant | `scorers/structure_oracle_scorer.py` | Report `comparable_core` (strict, first InChIKey only) and `comparable_core_kg_equivalence_set` side by side, and name which one a headline uses | The KG node's InChIKey list mixes the neutral parent with anions, salts and stereoisomers. Scoring only the first entry undercounts; scoring the whole set is more permissive. Hajjar-100 reads 81 strict and 94 equivalence-set on the same run (2026-07-23, commit `4db7909`, internal Kestrel; `cli_suite_20260723/hajjar_rerun/CHEBI_results.json`, `structure.comparable_core.correct` and `structure.comparable_core_kg_equivalence_set.correct`). |
| Single-run comparisons | any benchmark through the live engine | Repeat runs and compare distributions | Four NECS runs from one commit, backend and shared cache disagreed pairwise on `chosen_kg_id` for 56 to 104 of 1,495 rows, with strict correct from 611 to 615 of 796 (2026-08-04, commit `658be3c`, internal Kestrel; `necs_hybrid_{panel,chebi,refmet,both}_20260804/`, `comparable_core.correct`). The runs differed in a `provided_ids` column whose ids were all rejected, and disagreement is about twice as frequent on rows where that column differs, so 56 to 104 overstates pure noise. Rows with identical input still disagreed at 2.7 to 4.3 %. A clean fresh-cache repeat is pending. Until then, treat a single-run accuracy delta under about one point on NECS as noise. |

## Adding a row

Add a setting here when it changed a result without an error and someone had to find out by hand. Give
the place in the code, the value to hold, and the dated observation. Remove a row once the code makes
the failure loud (it raises, or the manifest records the setting and the comparison tooling refuses a
mismatch).

The format follows the "Settings that change the numbers" table in Ai2's Olmicro evaluation docs
(github.com/allenai/olmicro, Apache-2.0).
