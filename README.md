# ftir-chemometrics

**Chemometrics toolkit for biomedical ATR-FTIR spectroscopy**: from raw spectra of plasma extracellular vesicles, synovial fluid, cells and microbes to validated diagnostic models and interpretable biomarkers.

![python](https://img.shields.io/badge/python-3.10%2B-blue) ![tests](https://img.shields.io/badge/tests-9%20passing-brightgreen) ![status](https://img.shields.io/badge/source-available%20on%20request-orange)

> 🔒 **Source code is available on request.** This repository describes the package. To use the code for research or collaboration, please email **mr.mishraabhay@gmail.com** with your name, affiliation and intended use, or open an *Issue* here titled "Access request".

It distils the analysis code behind my PhD work at AIIMS New Delhi on FTIR-based liquid biopsy (breast cancer, multiple sclerosis, knee infection and EV cell-of-origin) into a tested, reusable Python package.

## What the package does

| Module | Capabilities |
|---|---|
| `io` | Reads Agilent/Cary multi-spectrum CSV exports and folders of single spectra |
| `preprocessing` | Savitzky-Golay smoothing and derivatives, per-region rubber-band and anchor-point baselines, vector/SNV normalisation, and a **data-derived water-vapour corrector** that learns the vapour template from the dataset itself |
| `qc` | Amide II signal-to-noise, CO₂ run-order drift, **Hotelling T² / Q-residual outlier screening** (robust or parametric limits) |
| `features` | Nine interpretable band ratios: amide I/II, lipid/protein, CH₂/CH₃, ester/amide I, carbohydrate, phosphate, carboxylate, β-sheet/α-helix (2nd derivative), C–O/PO₂⁻ |
| `models` | PLS-DA as a scikit-learn classifier, PCA-LDA, linear SVM and random forest, with **repeated stratified CV**, **label-permutation tests**, and LOOCV with permutation p-values for very small multi-class sets |
| `stats` | One-way **PERMANOVA** (pseudo-F, permutation p, R²) |
| `synthetic` | Generator of realistic biofluid-like spectra (baselines, film thickness, noise, vapour lines) for demos and tests |

## Design principles

- **Small cohorts overfit easily.** With 40–90 patients, every model is judged by repeated cross-validation *and* against a permutation null, not a single train/test split.
- **Artefacts before biology.** Vapour, CO₂ drift and film thickness can separate groups by themselves when samples are run in batches, so QC comes before modelling.
- **Interpretability.** Band ratios map back to biochemistry (lipid content, protein secondary structure), so results can be explained to clinicians and reviewers.

## Demo results (synthetic data, 80 spectra)

| Model | AUC (repeated 5-fold CV) |
|---|---|
| PLS-DA | 0.96 ± 0.01 |
| Random forest | 0.95 ± 0.01 |
| PCA-LDA | 0.94 ± 0.01 |
| Linear SVM | 0.93 ± 0.02 |

The PLS-DA permutation test gives p = 0.01. The whole-spectrum PERMANOVA is not significant (p ≈ 0.09): the group difference is small relative to total variance, yet supervised models detect it. This pattern is typical of real liquid-biopsy data, which is why both views are reported.

## Engineering

- Installable Python package (`pyproject.toml`), Python ≥ 3.10
- 9 unit tests (pytest) and linting (ruff), run by GitHub Actions CI
- Depends only on NumPy, SciPy, pandas, scikit-learn and matplotlib
- No patient data: all examples use synthetic spectra

## Related work

- Plasma small-EV FTIR in breast cancer, *Scientific Reports* (2024)
- Full publication list: [Scopus](https://www.scopus.com/authid/detail.uri?authorId=58247059300)

## Author

**Abhay Mishra**, PhD (Biophysics, AIIMS New Delhi) · [LinkedIn](https://www.linkedin.com/in/abhay-mishra-thatcoolprofessor/) · mr.mishraabhay@gmail.com

© 2026 Abhay Mishra. All rights reserved. No licence is granted to use, copy or modify the source code without written permission.
