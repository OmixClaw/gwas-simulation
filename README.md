# GWAS Simulation

**Build a GWAS where the answer is known, then measure how close the analysis gets.**

GWAS Simulation turns real PLINK genotypes into synthetic phenotypes with known causal variants. It splits participants into two non-overlapping cohorts, runs a GWAS on each without access to the truth, and then audits the results against the variants that were planted. The output shows whether p-values are calibrated, how much signal was recovered, and whether common data errors are caught.

It runs locally, needs only standard scientific Python, and works from the command line or as an agent skill.

---

## Why simulate?

On a real trait nobody knows which variants are causal, so a GWAS cannot be graded. A simulation keeps the real genotype data (allele frequencies, linkage disequilibrium, ancestry structure, relatedness, missing calls) and replaces only the phenotype with one whose genetic architecture is fixed in advance. That makes it possible to ask:

- Are p-values calibrated under the null, or inflated by structure?
- How much power does this sample size give for a trait of a given heritability?
- Are effect alleles and effect directions handled correctly from input to output?
- Do quality-control checks catch duplicates, allele swaps, cohort overlap and batch effects?

## What it does

| Stage | What happens |
|---|---|
| **Genotype QC** | Keeps biallelic autosomal SNPs; filters on sample and variant missingness and minor allele frequency; removes relatives (KING-robust kinship and pedigree links); prunes LD and computes principal components |
| **Cohorts** | Splits unrelated participants into cohorts A and B, balanced across ancestry clusters derived from the principal components |
| **Covariates** | Simulates age, BMI, centre and batch; keeps recorded sex where valid |
| **Phenotypes** | Null, oligogenic (8 causal SNPs) and polygenic (200 causal SNPs) quantitative traits at a target heritability; a binary trait on a liability scale with population, balanced and case-poor sampling |
| **Planted errors** | Twelve controlled faults, including missing data, duplicate samples and variants, an allele swap, outliers, case–control imbalance, cohort overlap, population stratification, confounding and batch effects |
| **Cohort GWAS** | Covariate-adjusted linear regression and a ridge-stabilised logistic score test on every QC-passing variant, with QQ and Manhattan plots per trait and cohort |
| **Truth audit** | Checks allele keys, file hashes and test statistics, then scores causal recovery (direct and via LD proxies), effect direction and confidence-interval coverage |

The GWAS stage never reads the answer key. Scoring happens in a separate step.

## Requirements

- Python 3.11 or newer
- `numpy`, `scipy`, `pandas`, `PyYAML`, `matplotlib`
- Input: a variant-major PLINK 1 binary fileset (`.bed`, `.bim`, `.fam`)

No PLINK binary, R or network access is needed.

## Installation

```bash
git clone https://github.com/OmixClaw/gwas-simulation.git
cd gwas-simulation
python3 -m venv .venv
source .venv/bin/activate
pip install -r skills/gwas-simulation/requirements.txt
```

## Quick start

Run the built-in demo, which generates 144 synthetic participants and 3,200 SNPs and finishes in about 15 seconds:

```bash
python skills/gwas-simulation/gwas_simulation.py --demo --output results/demo
```

Then open `results/demo/report.md`. QQ and Manhattan plots are in `results/demo/figures/`.

## Running on your own genotypes

Pass the PLINK prefix, or any one of its three files:

```bash
python skills/gwas-simulation/gwas_simulation.py \
  --input /path/to/genotypes.bed \
  --output results/my_study
```

| Option | Purpose |
|---|---|
| `--input` | PLINK prefix or `.bed`/`.bim`/`.fam` file |
| `--output` | Results folder. It must be new, empty, or a previous run of this tool, which is replaced |
| `--config` | A copy of [`simulation_config.yaml`](skills/gwas-simulation/simulation_config.yaml) with your own QC thresholds, heritability, causal counts, prevalence or number of benchmark replicates |
| `--seed` | Overrides the configured random seed |
| `--demo` | Uses synthetic genotypes instead of `--input` |

The source files are read in place and are never modified; their SHA-256 hashes are checked before and after the run.

## Outputs

```
results/my_study/
├── report.md              Summary of QC, models, calibration, recovery and error detection
├── result.json            The same summary in machine-readable form
├── figures/               QQ and Manhattan plot for every cohort and trait
├── tables/                Truth audit and repeated-benchmark tables
├── simulation/            Cohort genotypes, phenotypes, covariates, planted-error fixtures
│   └── truth/             Answer key: for scoring only
├── full_gwas/             Per-variant association results for each cohort
└── reproducibility/       Replay script, environment file and output checksums
```

To test another GWAS tool, give it only the files in `simulation/cohort_A/` and `simulation/cohort_B/`, then compare its results with `simulation/truth/causal_variants.tsv`.

## Reading the results

- **Calibration.** For the null trait, about 5% of tests should have p ≤ 0.05 and the genomic inflation factor (λGC) should be close to 1.
- **Recovery and sample size.** Genome-wide significance (p ≤ 5×10⁻⁸) needs large samples. With fewer than about 1,000 people per cohort, expect few or no hits even for strong effects; the run then mainly tests calibration and data handling. The report says so when it applies.
- **Two cohorts, one source.** Cohorts A and B come from the same genotype data and share the same simulated effects. Agreement between them is not independent replication.
- **Binary traits.** The binary scan reports Z scores and p-values, not odds ratios. Simulated binary effects are on the liability scale.
- **Reading tables with pandas.** One trait is named `null`. Use `pd.read_csv(path, sep="\t", keep_default_na=False, na_values=["NA"])` so it is not read as a missing value.

## Validation

The tool has been run end to end on the HapMap 3 release 3 genotypes (165 samples, 1.46 million SNPs, build hg18):

| Check | Result |
|---|---|
| Relatives removed | 53 trio offspring, leaving 112 unrelated participants (56 per cohort, no overlap) |
| Variants analysed | 1,071,700 per cohort after QC |
| Null calibration, share of p ≤ 0.05 | 0.0497 (cohort A), 0.0495 (cohort B) |
| Planted errors detected | 12 of 12 |
| Truth audit | Passed: allele keys, hashes and statistics consistent |
| Run time | About 90 seconds on a laptop |
| Reproducibility | Identical outputs across repeated runs with the same seed and environment |

## Reproducibility

Every run writes `reproducibility/commands.sh`, `environment.yml` and `checksums.sha256`. To replay a run and check it:

```bash
bash results/my_study/reproducibility/commands.sh
cd results/my_study && shasum -a 256 -c reproducibility/checksums.sha256
```

The manifest in `simulation/simulation_manifest.json` records the input hashes, seed, settings and package versions. An exact repeat needs the same input, seed, settings and package versions.

## Use with an AI agent

The `skills/gwas-simulation/` folder is a self-contained agent skill. [`SKILL.md`](skills/gwas-simulation/SKILL.md) tells an agent when to use it, how to run it and how to interpret the results. Open this repository in Claude Code and ask, for example:

> Simulate phenotypes on my genotypes in data/, run the benchmark, and tell me whether the GWAS is calibrated and how much power it has.

To use it in another project, copy `skills/gwas-simulation/` into that project's `.claude/skills/` folder.

## Limitations

- Relatedness and PCA hold participant-by-participant matrices in memory. Up to about 10,000 samples fit on a 16 GB machine; subsample larger biobank data first.
- Only autosomal biallelic SNPs are used. Sex chromosomes, indels and multi-allelic sites are excluded.
- Coordinates stay in the build of the input files. There is no liftover.
- Phenotypes follow an additive model without gene–environment or gene–gene interaction.

## Data governance

Use only genotype data you are authorised to analyse. Outputs contain participant-level genotypes and identifiers, so keep results folders private. The included `.gitignore` excludes `data/`, `results/` and PLINK genotype files from version control.

## Development

```bash
pip install pytest hypothesis
python -m pytest
```

The suite covers genotype encoding, kinship, effect scaling, case–control sampling, association statistics, Hardy–Weinberg tests, the command-line interface, the output contract and run-to-run reproducibility. Methods and file formats are documented in [`references/methods.md`](skills/gwas-simulation/references/methods.md).

## References

- PLINK 1 binary file format specification. [cog-genomics.org/plink2/formats](https://www.cog-genomics.org/plink2/formats)
- Manichaikul A, et al. Robust relationship inference in genome-wide association studies. *Bioinformatics* 26, 2867–2873 (2010). [doi:10.1093/bioinformatics/btq559](https://doi.org/10.1093/bioinformatics/btq559)
- Wigginton JE, Cutler DJ, Abecasis GR. A note on exact tests of Hardy–Weinberg equilibrium. *Am J Hum Genet* 76, 887–893 (2005). [PMC1199378](https://pmc.ncbi.nlm.nih.gov/articles/PMC1199378/)
- Šinkovec H, Geroldinger A, Heinze G, Blagus R. Tuning in ridge logistic regression to solve separation. [arXiv:2011.14865](https://arxiv.org/abs/2011.14865)
- The International HapMap 3 Consortium. Integrating common and rare genetic variation in diverse human populations. *Nature* 467, 52–58 (2010). [doi:10.1038/nature09298](https://doi.org/10.1038/nature09298)

## License

MIT. See [LICENSE](LICENSE).
