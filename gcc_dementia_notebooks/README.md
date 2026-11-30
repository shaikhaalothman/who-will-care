# Who Will Care? Dementia Research in Kuwait and the GCC

Research notebooks behind *"Who Will Care? Citizenship, Aging and the Shrinking Family Care Base
for Dementia in Kuwait"*, a Harvard GSAS Population Health Sciences PhD writing sample.

Every notebook here runs standalone (all data is embedded directly in the notebook, no external
files needed) and was executed in full before publishing, so what you see is real output, not
pasted-in numbers. Several of these document real mistakes found during an audit of this
project's own earlier work, and a few document analyses that were tried and discarded. Both are
included deliberately: the goal of this repository is to show the actual research process, not
only the version that made it into the final paper.

## The core analyses (used in the paper)

| Notebook | What it covers |
|---|---|
| [`gcc_gbd_benchmarking.ipynb`](gcc_gbd_benchmarking.ipynb) | GBD age-standardized dementia prevalence, GCC vs. global and comparator countries, with an uncertainty-interval test (the paper's Figure 3 / Table 3) |
| [`kuwait_citizenship_dementia_analysis.ipynb`](kuwait_citizenship_dementia_analysis.ipynb) | Kuwait's citizen vs. non-citizen estimated dementia cases, built from CSB population pyramids and GBD rates (the paper's "citizens only" data point) |
| [`gcc_decomposition_bug_fix.ipynb`](gcc_decomposition_bug_fix.ipynb) | The 2019-2050 case-growth decomposition, corrected after an audit found the population term had been computed on male-only data |
| [`gcc_naive_regression_training_wheels.ipynb`](gcc_naive_regression_training_wheels.ipynb) | The simple, contemporaneous risk-factor regression as actually run in the paper (n=13, underpowered, nothing significant) |

## The rigorous extension

| Notebook | What it covers |
|---|---|
| [`dementia_metabolic_dag_analysis.ipynb`](dementia_metabolic_dag_analysis.ipynb) | A full causal DAG: specify the model, derive a confounder-adjustment set via the backdoor criterion, test the model's own implications against 204 countries' data, revise it twice, then estimate the DAG-adjusted association. Built specifically to go beyond the naive regression above. |

## Corrections and discarded checks

| Notebook | What it covers |
|---|---|
| `gcc_attributable_burden_uncertainty_fix.ipynb` | Tests the paper's GBD attributable-burden ranking against GBD's own uncertainty intervals; finds the BMI ranking isn't actually statistically supported |
| `gcc_refined_approach_resourced.ipynb` | An alternate decomposition method, not shown in the paper; restores a citation that had been incorrectly marked unsourced, and states the method's real limits |
| `gcc_stroke_burden_corroboration_check.ipynb` | A discarded check; corrects an overgeneralized claim about which GCC countries share a stroke-burden trend |
| `nichols_regional_decomposition_and_education_deadend.ipynb` | Documents a literature reading and a specific dead end: why education can't be added as a fourth decomposition term with public data |

## Data sources

IHME Global Burden of Disease 2023, UN World Population Prospects 2024, Nichols et al. 2022
(*Lancet Public Health*), and Kuwait's Central Statistical Bureau. Each notebook states exactly
which source and year it uses.
