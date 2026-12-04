---
name: gwas-simulation
description: Simulate synthetic quantitative and binary phenotypes and covariates from real human PLINK BED genotypes. Use to create non-overlapping cohorts, controlled QC fixtures, or truth-blind GWAS benchmarks when clinical phenotypes or covariates are unavailable.
---

# GWAS simulation

Use a variant-major PLINK BED/BIM/FAM prefix and a new output directory. The workflow reads source files without modifying them and validates the cohort exports before running its reference GWAS. It retains valid FAM sex codes, ignores FAM phenotypes, removes related samples, and calculates genotype PCs in the retained source sample.

From the repository root, create the output parent with `mkdir -p results` and run:

```sh
skill=skills/gwas-simulation
OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python3 "$skill/scripts/simulate.py" \
  --bfile /path/to/genotypes --out results/simulation
```

Pass `--config` with a copy of [simulation_config.yaml](simulation_config.yaml) to change model parameters, QC thresholds, or the number of replicates. Pass `--seed` to override the configured seed. Install the packages in [requirements.txt](requirements.txt) in a Python 3.11+ environment if needed.

- Check `simulation_manifest.json` and `simulation_report.html` before downstream analysis. Resolve any key mismatch, cohort overlap, or source hash change before using the data.
- Give GWAS modules cohort genotype files, phenotype files, and covariates only. Restrict `truth/` and the top-level causal table link to scoring.
- Select a phenotype column and numeric covariates explicitly for PLINK. Use dummy variables for centre and batch with one level omitted. See [methods and file contracts](references/methods.md) for missingness conventions, benchmarks, and error overlays.
- Describe both cohorts as simulations derived from one source dataset. Use power estimates and repeated null simulations when interpreting recovery and calibration. With fewer than about 1,000 participants per cohort, genome-wide recovery is near zero, so the run mainly checks calibration and data handling; report it that way. When available, run the workspace harmonizer check from the methods reference after validating the simulation.

Outputs use `null` as a trait and scenario name. Read result tables with `pd.read_csv(..., keep_default_na=False, na_values=["NA"])`, because pandas otherwise reads `null` as a missing value.

Relatedness and PCA hold full participant-by-participant matrices in memory, which suits up to roughly 10,000 source samples on a 16 GB machine. Thin or subsample larger biobank genotypes first.

Run the automated checks with `python3 -m unittest discover -s "$skill/tests"`.

Use the full per-cohort scan in [methods and file contracts](references/methods.md) when the task calls for all retained variants, per-cohort summaries, HWE diagnostics or QQ and Manhattan plots for each phenotype. Run the independent truth audit after the association stage.
