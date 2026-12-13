# Formula-Level Redundancy and Evaluation Reliability in Composition-Based Materials Prediction

Reproducibility package for the manuscript by **Srabani Mitra, Priyom Parial, and AB Siddique Alam** (Department of Computer Science and Engineering, Ahsanullah University of Science and Technology). This is a research-code package accompanying a manuscript draft; it does **not** imply acceptance or publication by a conference or journal.

## Study overview

The study evaluates how repeated chemical formulas affect composition-only materials-property prediction. Records sharing a formula produce identical Magpie composition descriptors, even when they correspond to different structures or target values. The analysis compares ordinary shuffled cross-validation, formula deduplication, formula-grouped folds, and same-size random controls. It uses Materials Project data, 132 Magpie descriptors, Random Forest, XGBoost, and SHAP.

The paper does not propose a new redundancy-removal algorithm and does not claim that repeated formulas represent identical crystal structures.

## Main reported results

### 3,000-record API-ordered stress-test

The first 3,000 API-returned records contain 1,953 unique formulas (34.9% excess records). This is a **non-representative, compositionally biased stress-test**, not a population estimate. Values below are mean cross-validation $R^2$ ± standard deviation across the repetitions described in the paper.

| Property | Model | Standard | Deduplicated | Same-size control | Formula-grouped | Control − deduplicated |
|---|---|---:|---:|---:|---:|---:|
| Band gap | Random Forest | 0.6894 ± 0.0065 | 0.5279 ± 0.0073 | 0.6686 ± 0.0168 | 0.5303 ± 0.0131 | 0.1406 |
| Band gap | XGBoost | 0.6859 ± 0.0075 | 0.5287 ± 0.0191 | 0.6568 ± 0.0139 | 0.5433 ± 0.0236 | 0.1281 |
| Formation energy | Random Forest | 0.8085 ± 0.0007 | 0.7910 ± 0.0024 | 0.7896 ± 0.0182 | 0.7918 ± 0.0047 | −0.0014 |
| Formation energy | XGBoost | 0.7952 ± 0.0081 | 0.7994 ± 0.0059 | 0.7710 ± 0.0186 | 0.7980 ± 0.0085 | −0.0283 |

The primary standard, deduplicated, and grouped conditions use three seeds; the same-size control uses six independent draws. These are not seed-paired repetitions.

### Separate 20,000-record random performance sample

This independent sample contains 17,181 unique formulas (14.1% excess records). It uses smaller models, one cross-validation seed, and two same-size control draws.

| Property | Model | Standard | Deduplicated | Same-size control | Formula-grouped | Control − deduplicated |
|---|---|---:|---:|---:|---:|---:|
| Band gap | Random Forest | 0.647 | 0.613 | 0.639 | 0.608 | 0.026 |
| Band gap | XGBoost | 0.659 | 0.639 | 0.653 | 0.624 | 0.013 |
| Formation energy | Random Forest | 0.879 | 0.879 | 0.879 | 0.878 | 0.000 |
| Formation energy | XGBoost | 0.881 | 0.883 | 0.884 | 0.883 | 0.001 |

### Separate structural and explanation audits

- The structural audit uses a different frozen 20,000-record sample, with 17,225 canonical formulas and 1,454 repeated-formula groups.
- 1,204/1,454 groups (82.8%) span more than one space-group assignment; 66.0% span multiple crystal systems and 76.2% multiple point groups. Different symmetry labels do not, by themselves, prove full structure inequivalence.
- Median within-group target ranges are 0.184 eV for band gap and 0.043 eV/atom for formation energy.
- SHAP all-row versus deduplicated rankings have mean Spearman correlation 0.919 and mean top-10 overlap 6/10; same-condition seed comparisons have 0.959 and 9/10, respectively. SHAP values are descriptive, not causal.
- Frequency weighting produced small, inconsistent changes; see the paper and `results/frequency_weighting_summary.csv`.

## Repository layout

```text
notebooks/
  01_pilot_multi_property.ipynb
  02_grouped_split_and_shap_check.ipynb
  03_final_checks.ipynb
  04_representative_sample_and_structural_audit.ipynb
data/       frozen input datasets and data inventory
results/    result tables, audit summaries, and run metadata
paper/      current LaTeX source and figures
requirements.txt
CITATION.cff
API_KEY_SETUP.md
REPRODUCIBILITY_NOTES.md
```

## Reproducing the analyses

1. Create a Materials Project API key from the official Materials Project website.
2. Store it as a Colab Secret named `MP_API_KEY` or as a local environment variable. **Do not paste a live key into a notebook or commit it.** See `API_KEY_SETUP.md`.
3. Install dependencies using `requirements.txt`.
4. Run notebooks in numerical order. Notebook 01 and 02 are exploratory; notebook 03 contains the primary repeated-CV experiment; notebook 04 contains the representative-sample, structural, and frequency-weighting analyses.
5. Compare generated outputs with the frozen files in `results/`.

The Materials Project database changes over time. A fresh API query may not return the same records or order. The frozen datasets in `data/` are therefore provided to document the data used in the reported analyses.

## Citation

The `CITATION.cff` file contains machine-readable citation metadata. Once this repository has been published to GitHub, cite the public repository URL in the paper's Code Availability statement and, if desired, as an IEEE bibliography item. **Do not submit a paper containing a placeholder repository URL.**

Suggested manuscript wording (replace the placeholder with the real public repository URL):

```latex
\section*{Code Availability}
The source code, analysis notebooks, and supporting datasets are available at\\
\url{https://github.com/OWNER/REPOSITORY}.
```

For double-blind review, follow the conference's anonymization policy; a personal GitHub account can reveal author identity.

## Data provenance and licence

The code is licensed under MIT (see `LICENSE`). Data derived from the Materials Project remain subject to the Materials Project's current terms and attribution requirements; the code licence does not relicense third-party data. Cite A. Jain et al., *APL Materials*, 1, 011002 (2013), DOI: 10.1063/1.4812323. Check the current Materials Project terms before redistributing data.

## Transparency

The analyses are exploratory and were not pre-registered. The manuscript's Acknowledgment discloses the authors' use of Claude and ChatGPT assistance; the authors are responsible for reviewing the analyses and reported claims.
