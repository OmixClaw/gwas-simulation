# GWAS Simulation

A local-first Agent Skill for simulating phenotypes from PLINK genotypes and benchmarking a GWAS workflow against known causal effects. Run it from the terminal or ask Claude Code to use `gwas-simulation`. The repository includes the agent instructions, Python scripts, automated tests, and a script that generates a synthetic demo. The skill follows the [ClawBio](https://github.com/ClawBio/ClawBio) skill template: `SKILL.md` with OpenClaw metadata, one entry point with `--input`, `--output` and `--demo`, `report.md`, `result.json` and a reproducibility bundle.

## Quickstart with synthetic data

From the repository root, use Python 3.11 or newer and a POSIX shell:

```bash
skill=skills/gwas-simulation
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r "$skill/requirements.txt" pytest hypothesis
python -m pytest

python "$skill/gwas_simulation.py" --demo --output results/demo
```

The demo generates 144 artificial participants and 3,200 SNPs locally and takes about 15 seconds. Read `results/demo/report.md`; plots are in `results/demo/figures/`.

## Run on your own data

Supply a variant-major PLINK `.bed/.bim/.fam` triplet that you are authorized to use. Pass the shared prefix or any one of the three files. Save a private copy of the default YAML and pass `--config` if you need to change model settings.

```bash
python "$skill/gwas_simulation.py" --input /path/to/genotypes --output results/my_run
python "$skill/gwas_simulation.py" --input /path/to/genotypes.bed --config my_config.yaml --seed 7 \
  --output results/my_run_seed7
```

`--output` must be new, empty, or an earlier run of this skill, which is replaced. Each run writes `report.md`, `result.json`, `figures/`, `tables/`, the stage outputs in `simulation/` and `full_gwas/`, and a `reproducibility/` bundle. `bash results/my_run/reproducibility/commands.sh` replays the run, and `cd results/my_run && shasum -a 256 -c reproducibility/checksums.sha256` checks it.

The three stages can also be run one at a time with the scripts in `skills/gwas-simulation/scripts/`:

```bash
python "$skill/scripts/gwas_sim_simulate.py" --bfile /path/to/genotypes --out results/simulation
python "$skill/scripts/gwas_sim_refine.py" --simulation results/simulation --out results/full_gwas
python "$skill/scripts/gwas_sim_validate_full.py" --simulation results/simulation --full-gwas results/full_gwas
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

## License

MIT. See [LICENSE](LICENSE).
