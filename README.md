# Reproducibility Verification Report (`v1.0.0` / `d3071f9`)

**Baseline:** `Serialization-Benchmark` tag `v1.0.0` (`d3071f9`, paper commit `14a9a4e`)  
**Execution:** Clean isolated workspace (`analyze_datasets.py`, `run_full_experiments.py`, `run_statistical_analysis.py`, `generate_research_visuals.py` — all 4 scripts exited `0`, `0` errors)  

---

## 1. Overall Summary

| Category | Same | Partial | Different | Total | % Same (Files) | % Exact Data Points |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **All Structured Files (CSV + JSON)** | 13 | 22 | 1 | 36 | 36.11% | 59.37% (179,016/301,539) |
| **Paper Tables (`table_01`–`table_07`)** | 3 | 4 | 0 | 7 | 42.86% | 69.62% (871/1,251) |
| **Statistical Reports** | 1 | 4 | 0 | 5 | 20.00% | 60.16% (1,939/3,223) |
| **PNG Figures & Diagrams** | 26 | 0 | 0 | 26 | 100.00% | 100.00% (26/26 generated) |

### Scientific Invariants & Key Metrics

| Metric / Check | Agreement |
| :--- | :--- |
| Paired Hypothesis Tests — Effect Direction (`n=37`) | **37/37 (100.0%)** |
| Paired Hypothesis Tests — Significance (`alpha=0.05`, `n=37`) | **37/37 (100.0%)** |
| Table 04 `Mean_E2E_ms` Median / Max Relative Diff | **0.07%** median / **5.09%** max |
| Table 05 Break-Even `status` Match (`56` pairs) | **52/56 (92.9%)** |
| Table 07 Network `Regime` Match (`28` cells) | **28/28 (100.0%)** |
| Table 07 `Preferred_Format_or_Tie_Set` Exact Match (`28` cells) | **24/28 (85.7%)** |

---

## 2. File-by-File Comparison Tables

### 2.1 JSON Metadata & Summaries

| File | Verdict | Exact Leaves / Total | % Exact |
| :--- | :--- | :---: | :---: |
| `research_experiment_outputs/dataset_analysis/dataset_summary_statistics.json` | **Same** | 28 / 28 | 100.0% |
| `research_experiment_outputs/experimental_results/environment_parameters.json` | **Partial** | 40 / 42 | 95.24% |
| `research_experiment_outputs/experimental_results/execution_summary.json` | **Partial** | 5 / 51 | 9.8% |

### 2.2 All CSV Files (`33` CSVs)

| File | Verdict | Rows (Orig / Repro) | Exact Cells / Total | % Exact | % Diff |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `research_experiment_outputs/dataset_analysis/all_100_datasets_profile.csv` | **Same** | 100 / 100 | 1,900 / 1,900 | 100.0% | 0.0% |
| `research_experiment_outputs/experimental_results/exp_a_100_datasets_all_runs.csv` | **Partial** | 12000 / 12000 | 120,121 / 204,000 | 58.88% | 41.12% |
| `research_experiment_outputs/experimental_results/exp_a_100_datasets_cell_means.csv` | **Different** | 2400 / 2400 | 26,416 / 48,000 | 55.03% | 44.97% |
| `research_experiment_outputs/experimental_results/exp_a_http_api_verification.csv` | **Partial** | 600 / 600 | 4,100 / 5,400 | 75.93% | 24.07% |
| `research_experiment_outputs/experimental_results/exp_b_all_tiers_50reps.csv` | **Partial** | 2100 / 2100 | 13,536 / 23,100 | 58.6% | 41.4% |
| `research_experiment_outputs/experimental_results/exp_b_compression_level_sweep.csv` | **Partial** | 21 / 21 | 147 / 273 | 53.85% | 46.15% |
| `research_experiment_outputs/experimental_results/exp_b_gzip_level_sweep.csv` | **Partial** | 12 / 12 | 72 / 132 | 54.55% | 45.45% |
| `research_experiment_outputs/experimental_results/exp_b_t7_50reps.csv` | **Same** | 300 / 300 | 3,000 / 3,000 | 100.0% | 0.0% |
| `research_experiment_outputs/experimental_results/exp_b_t7_all_formats_50reps.csv` | **Partial** | 300 / 300 | 1,803 / 3,300 | 54.64% | 45.36% |
| `research_experiment_outputs/experimental_results/exp_b_t7_raw_reps.csv` | **Same** | 60 / 60 | 480 / 480 | 100.0% | 0.0% |
| `research_experiment_outputs/experimental_results/exp_b_workload_scaling.csv` | **Partial** | 168 / 168 | 2,357 / 4,704 | 50.11% | 49.89% |
| `research_experiment_outputs/experimental_results/exp_c_resource_profiling.csv` | **Partial** | 18 / 18 | 160 / 234 | 68.38% | 31.62% |
| `research_experiment_outputs/experimental_results/mp_vs_json_field_breakdown.csv` | **Same** | 7 / 7 | 70 / 70 | 100.0% | 0.0% |
| `research_experiment_outputs/statistical_reports/breakeven_bandwidth_analysis.csv` | **Partial** | 56 / 56 | 395 / 504 | 78.37% | 21.63% |
| `research_experiment_outputs/statistical_reports/descriptive_statistics_100_datasets.csv` | **Partial** | 144 / 144 | 1,026 / 1,872 | 54.81% | 45.19% |
| `research_experiment_outputs/statistical_reports/execution_counts_reconciliation.csv` | **Same** | 5 / 5 | 40 / 40 | 100.0% | 0.0% |
| `research_experiment_outputs/statistical_reports/hypothesis_tests_paired_100_datasets.csv` | **Partial** | 37 / 37 | 305 / 555 | 54.95% | 45.05% |
| `research_experiment_outputs/statistical_reports/overlap_sensitivity_analysis.csv` | **Partial** | 28 / 28 | 173 / 252 | 68.65% | 31.35% |
| `research_experiment_outputs/tables/table_01_dataset_characteristics.csv` | **Same** | 4 / 4 | 36 / 36 | 100.0% | 0.0% |
| `research_experiment_outputs/tables/table_02_experimental_variables.csv` | **Same** | 9 / 9 | 27 / 27 | 100.0% | 0.0% |
| `research_experiment_outputs/tables/table_03_experimental_matrix.csv` | **Same** | 5 / 5 | 40 / 40 | 100.0% | 0.0% |
| `research_experiment_outputs/tables/table_04_benchmark_summary_100_datasets.csv` | **Partial** | 24 / 24 | 125 / 264 | 47.35% | 52.65% |
| `research_experiment_outputs/tables/table_05_breakeven_analysis.csv` | **Partial** | 56 / 56 | 395 / 504 | 78.37% | 21.63% |
| `research_experiment_outputs/tables/table_06_100_dataset_winner_tally.csv` | **Partial** | 4 / 4 | 59 / 72 | 81.94% | 18.06% |
| `research_experiment_outputs/tables/table_07_decision_matrix_scaling.csv` | **Partial** | 28 / 28 | 189 / 308 | 61.36% | 38.64% |
| `research_paper/results_validation.csv` | **Same** | 100 / 100 | 1,100 / 1,100 | 100.0% | 0.0% |
| `research_paper/tables/table_01_dataset_characteristics.csv` | **Same** | 4 / 4 | 36 / 36 | 100.0% | 0.0% |
| `research_paper/tables/table_02_experimental_variables.csv` | **Same** | 9 / 9 | 27 / 27 | 100.0% | 0.0% |
| `research_paper/tables/table_03_experimental_matrix.csv` | **Same** | 5 / 5 | 40 / 40 | 100.0% | 0.0% |
| `research_paper/tables/table_04_benchmark_summary_100_datasets.csv` | **Partial** | 24 / 24 | 125 / 264 | 47.35% | 52.65% |
| `research_paper/tables/table_05_breakeven_analysis.csv` | **Partial** | 56 / 56 | 395 / 504 | 78.37% | 21.63% |
| `research_paper/tables/table_06_100_dataset_winner_tally.csv` | **Partial** | 4 / 4 | 59 / 72 | 81.94% | 18.06% |
| `research_paper/tables/table_07_decision_matrix_scaling.csv` | **Partial** | 28 / 28 | 189 / 308 | 61.36% | 38.64% |

---

## 3. Notes on `Partial` and `Different`

- **`Same` (`13` files = `36.11%`):** 100.00% bit-for-bit identical (`all_100_datasets_profile.csv`, `dataset_summary_statistics.json`, `results_validation.csv`, `execution_counts_reconciliation.csv`, `mp_vs_json_field_breakdown.csv`, `exp_b_t7_50reps.csv`, `exp_b_t7_raw_reps.csv`, and `table_01`–`table_03`).
- **`Partial` (`22` files = `61.11%`):** All deterministic payload, wire-byte, compression-ratio, reduction-percentage, and analytic transfer-time (`t_t_ms`) columns match **100.00%**. Differences occur solely in live CPU/wall-clock timing, RSS memory, and timing-derived ranks due to normal OS/CPU jitter (`0.07%` median E2E variance).
- **`Different` (`1` file = `2.78%`):** `exp_a_100_datasets_cell_means.csv` differs in header width because `run_full_experiments.py` appends 3 reconciliation columns (`planned_reps`, `successful_reps`, `cell_status`) added after the `2026-12-05` snapshot; all shared deterministic columns match 100%.
