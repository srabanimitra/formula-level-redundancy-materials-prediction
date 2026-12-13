# Data files

This directory contains frozen inputs used by the manuscript analyses.

- `dataset_main.csv`: the 3,000-record API-ordered stress-test dataset.
- `dataset_elastic.csv`: the auxiliary 3,000-record bulk-modulus dataset.
- `sample_20k_raw.csv`: raw records for the separate structural/frequency audit sample.
- `sample_20k_magpie.csv`: Magpie-featured sample used in the structural/frequency analyses.
- `sample_formula_groups.csv`: formula-group-level summary for the audit.
- `formula_level_20k_dataset.csv`: frozen formula-level data used by the frequency-weighting experiment.
- `full_population_snapshot.csv` and `complete_case_population.csv`: frozen population snapshots supporting database-level counts.
- `repeated_formula_material_ids.csv`: material IDs for repeated-formula groups.

The 20,000-record performance sample and the separate structural/frequency audit sample must not be conflated. The former has 17,181 unique formulas; the latter has 17,225 canonical formulas and 1,454 repeated-formula groups.

Materials Project records are derived data. Consult the current Materials Project terms and provide the required attribution when redistributing or reusing the data. The code licence does not automatically relicense third-party data.
