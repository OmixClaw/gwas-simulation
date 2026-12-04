# GWAS Simulation

A local-first Agent Skill for simulating phenotypes from PLINK genotypes and benchmarking a GWAS workflow against known causal effects. Run it from the terminal or ask Claude Code to use `gwas-simulation`. The repository includes the agent instructions, Python scripts, automated tests, and a script that generates a synthetic demo. It follows the documentation structure described in [ClawBio’s skill-building tutorial](https://docs.clawbio.ai/tutorials/build-a-skill/).

## Quickstart with synthetic data

From the repository root, use Python 3.11 or newer and a POSIX shell:

```bash
skill=skills/gwas-simulation
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r "$skill/requirements.txt"
python -m unittest discover -s "$skill/tests"

export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
python "$skill/scripts/demo_input.py" --out results/demo_input
python "$skill/scripts/simulate.py" \
  --bfile results/demo_input/demo --config results/demo_input/config.yaml \
  --out results/demo_simulation
python "$skill/scripts/refine.py" \
  --simulation results/demo_simulation --out results/demo_gwas
python "$skill/scripts/validate_full.py" \
  --simulation results/demo_simulation --full-gwas results/demo_gwas
```

The demo generates artificial participants and genotypes locally. Use a fresh output directory each time. Open `results/demo_simulation/simulation_report.html` for the simulation benchmark and `results/demo_gwas/report.html` for the cohort GWAS plots.

## Run on your own data

Supply a variant-major PLINK `.bed/.bim/.fam` triplet that you are authorized to use. Pass the shared prefix without an extension. Save a private copy of the default YAML and pass `--config` if you need to change model settings.

```bash
mkdir -p results
python "$skill/scripts/simulate.py" \
  --bfile /path/to/genotypes --seed 41723 --out results/simulation
python "$skill/scripts/refine.py" \
  --simulation results/simulation --out results/full_gwas
python "$skill/scripts/validate_full.py" \
  --simulation results/simulation --full-gwas results/full_gwas
```

| Stage | Main artifacts |
|---|---|
| Simulation | Phenotypes and covariates, QC-passing cohort genotype triplets, input hashes, frozen settings, controlled-error fixtures, and the simulation report |
| Cohort GWAS | Full-variant summaries, PC-cluster HWE diagnostics, post-GWAS QC, and QQ and Manhattan plots for each trait and cohort |
| Independent audit | `truth_audit.tsv` with allele and statistic checks plus causal recovery metrics |

For an exact repeat, match the input SHA-256 digests, configuration, seed, and software environment. The simulated cohorts share a genotype source. Binary genome-wide p-value tails remain exploratory with small cohorts. Keep genotype files and participant-level outputs local. The default ignore rules cover `data/`, `results/`, and common PLINK genotype formats.

## Use with an agent

Open this repository as a Claude Code project and ask:

> Use the gwas-simulation skill to run the synthetic demo, validate the two cohort GWAS runs, and summarize what the benchmark shows about power and calibration.

The source files live in the visible `skills/gwas-simulation/` folder. The project’s Claude Code path links to that folder. To install into another project, copy `skills/gwas-simulation/` into its `.claude/skills/` directory. See the [skill instructions](skills/gwas-simulation/SKILL.md) and [methods and file contracts](skills/gwas-simulation/references/methods.md).
