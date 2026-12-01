# GCD · UNO · GET — Category Discovery under Prior and Text-Pathway Controls

[![CI](https://github.com/MatteoPhan926/-ATH_GCD/actions/workflows/ci.yml/badge.svg)](https://github.com/MatteoPhan926/-ATH_GCD/actions/workflows/ci.yml)
[![Pages](https://github.com/MatteoPhan926/-ATH_GCD/actions/workflows/pages.yml/badge.svg)](https://github.com/MatteoPhan926/-ATH_GCD/actions/workflows/pages.yml)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB.svg)](https://www.python.org/)

Vietnamese academic report and reproducible experiments on **Generalized Category Discovery (GCD)**, **UNO**, and **GET**. The empirical extension asks two narrow questions: how a balanced assignment prior behaves under class imbalance, and whether pretrained CLIP text-transformer weights add measurable value under a matched text-pathway comparison.

**Project page:** https://matteophan926.github.io/-ATH_GCD/  
**Report:** https://matteophan926.github.io/-ATH_GCD/bao-cao.pdf  
**Validation record:** https://github.com/MatteoPhan926/-ATH_GCD/blob/main/VALIDATION.md

## Research questions

| Question | Controlled comparison | Evidence in this release |
|---|---|---|
| When does a uniform cluster prior become harmful? | Digits, 10 data splits, four imbalance ratios; free assignment vs. exact uniform quota on the same representation and initialization. | Uniform quota changes from **+3.925 pp** at `rho=1` to **-14.925 pp** at `rho=20`. A fixed-score intervention separates prior mismatch from representation learning. |
| Do pretrained text-transformer weights improve discovery? | CIFAR-10, one fixed data split, three optimization seeds; random vs. pretrained frozen text transformer with the same architecture, trainable parameter counts, old-class anchors and optimization steps. | Pretrained minus random is **-9.0 pp All** in the original runs, with a wide paired 95% interval. The result is reported as inconclusive, not as evidence against GET. |

## What is published

- Full XeLaTeX report with paper-level analysis of GCD, UNO and GET.
- Raw predictions, split indices, per-run metrics, parameter counts and environment metadata.
- Independent replay results for RQ2, kept separate from the original runs.
- A static interactive site generated from stored artifacts rather than hand-entered numbers.
- SHA-256 manifest and automated consistency checks.

## Repository map

```text
.
├── main.tex, format.tex, references.tex   # report entry point and bibliography
├── section/                               # long-form academic report
├── experiments/                           # experiment, analysis and verification code
├── results/                               # raw metrics, predictions, splits and replay evidence
├── figures/                               # report figures generated from stored results
├── cache/                                 # compact CIFAR-10 feature cache used by RQ2
├── docs/                                  # GitHub Pages site + compiled report
├── VALIDATION.md                          # independent replay and scope notes
└── SHA256SUMS.txt                         # release-integrity manifest
```

See [`experiments/README.md`](experiments/README.md) for the exact role of each script.

## Reproduce the checks

The recorded environment uses Python 3.12 on CPU. From a fresh clone:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python experiments/check_results.py
python experiments/kiem_tra_doi_chieu.py
```

To rebuild the site data and verify that the committed JavaScript is derived from the stored results:

```bash
python experiments/tao_trang.py
git diff --exit-code -- docs/assets/so-lieu.js docs/assets/chu-so.png
```

To compile the report:

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

## Scope of the evidence

RQ1 is a controlled mechanism study on Digits plus a synthetic fixed-score intervention. RQ2 is a **small transductive CIFAR-10 study**, not a full reproduction of GET. The 200 unlabeled images participate in training and evaluation. The random-text arm still uses the same pretrained old-class CLIP anchors as the pretrained-text arm, so the comparison isolates the additional effect of text-transformer weights more narrowly than a language-vs-no-language comparison.

The 12 extra visual-only seeds are exploratory and were run after the original three-seed result. They are not added to the paired pretrained-vs-random estimate.

## Authors

- **Diệp Thời Hậu** — 2452324
- **Phan Kỳ Nhân** — 2412432
- **Lê Võ Tuấn Anh** — 2310090

**Supervisor:** Dương Đức Tín  
Ho Chi Minh City University of Technology, VNU-HCM · 2026

## Citation and third-party material

Project metadata is provided in [`CITATION.cff`](CITATION.cff). The repository includes third-party fonts, dataset-derived features and links to pretrained model weights; their original licenses and terms remain in force. See [`NOTICE.md`](NOTICE.md).
