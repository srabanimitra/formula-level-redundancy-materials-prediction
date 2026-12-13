# Reproducibility notes

## Manuscript scope
The repository accompanies **Formula-Level Redundancy and Evaluation Reliability in Composition-Based Materials Prediction**. It contains the analysis notebooks, frozen datasets, result tables, and figures used in the current manuscript draft.

## Which notebook supports which analysis?
1. `01_pilot_multi_property.ipynb` — initial multi-property pilot and early controls; exploratory.
2. `02_grouped_split_and_shap_check.ipynb` — grouped-fold and SHAP checks; exploratory.
3. `03_final_checks.ipynb` — primary 3,000-record repeated-CV experiment, same-size controls, and final robustness checks.
4. `04_representative_sample_and_structural_audit.ipynb` — separate 20,000-record performance check, structural/symmetry audit, and frequency-weighting analysis.

Use `results/repeated_cv.csv` and `results/repeated_cv_summary.csv` for the primary table; use `results/representative_results.csv` for the 20,000-record performance check; use the corrected symmetry and frequency-weighting outputs for the corresponding sections.

## Sampling distinctions
- The 3,000-record stress-test is the first API-ordered block and is compositionally biased. It is not a representative sample.
- The separate 20,000-record random performance sample contains 17,181 unique formulas (14.1% excess records) and uses one CV seed and two same-size control draws.
- The structural/frequency audit uses a different 20,000-record sample, sorted by material ID, with 17,225 canonical formulas and 1,454 repeated-formula groups.

## Environment
The final repeated-CV run metadata records Python 3.13.18 and the package versions in `requirements.txt`. Database contents and API ordering may change over time. The frozen CSVs included here are the reference inputs/outputs for the reported analysis; a fresh API query is not guaranteed to reproduce the exact same rows.

## Scope limitations
The main predictive models use composition-only Magpie features and two tree-based learners. Formula-level deduplication is not a crystal-structure deduplication algorithm. The ordered 3,000-record experiment is a stress-test, the 20,000-record performance check is a lower-cost robustness check, and no external prospective test set was used. See the manuscript for the complete limitations.

## Secret hygiene
All notebooks use `MP_API_KEY` from Colab Secrets or an environment variable. No live API key should appear in this repository.
