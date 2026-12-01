# Experiment code

The scripts in this directory are intentionally small and auditable. Stored results are treated as immutable evidence; reruns should be performed in a separate working copy when the original artifacts must be preserved.

| Script | Purpose | Writes |
|---|---|---|
| `rq1.py` | Digits imbalance study: free assignment, exact uniform quota, and fixed-score Sinkhorn controls. | `results/rq1_*` |
| `prepare_clip.py` | Pin OpenCLIP weights, build text state, and optionally extract the fixed CIFAR-10 feature cache. | `cache/`, `results/rq2_*protocol*` |
| `rq2.py` | Three-arm CIFAR-10 study: visual-only, random-text, pretrained-text. | `results/rq2_runs.csv`, predictions |
| `phan_tich_bo_sung.py` | Estimated-prior diagnostic and cluster-structure analysis. | additional CSV/table artifacts |
| `stabilite_visuelle.py` | Exploratory visual-only seeds 3–14. | stability CSV/NPZ |
| `summarize.py` | Tables, paired intervals and report figures. | `results/*.tex`, `figures/*.pdf` |
| `check_results.py` | Internal invariants: matching, marginals, split disjointness, quota, predictions and parameter parity. | no result mutation |
| `kiem_tra_doi_chieu.py` | Independent cross-check of stored splits, original/replay predictions and extra-seed artifacts. | no result mutation |
| `tao_trang.py` | Derive the interactive-site data from stored result files. | `docs/assets/so-lieu.js`, `chu-so.png` |

## Interpretation guardrails

- `soft_oracle` uses the true class frequencies only as a diagnostic upper-reference; it is not a deployable method.
- RQ2 uses one fixed CIFAR-10 split and transductive evaluation.
- The random-text arm shares pretrained old-class anchors with the pretrained-text arm; the primary contrast isolates text-transformer initialization under this shared semantic supervision.
- The 12 visual-only seeds are post-hoc stability analysis and are not folded into the three-seed paired text comparison.
