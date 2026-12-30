# Virtual Chemistry Lab v2.0 (`virtual_chem_lab_snar_v2_0`)

## Included Artifacts
* `virtual_chem_lab_snar_v2_0.zip` — Complete 12-file Python/FastAPI, React JSX, and Unity C#/HLSL shader distribution (`SHA256SUMS.txt` verified).
* `snar_2sp_gsh_benchmark_v2_0.csv` & `.json` — Side-by-side GSH kinetic selectivity and hydrolysis benchmark across `2sp_01`–`2sp_12` (standardized warhead concentration, `pH 7.2`, `60 min`).
* `fig_snar_2sp_gsh_benchmark_v2_0.png` & `.pdf` — 3-panel publication summary figure highlighting the `PASS_SELECTIVE_LABELING` window (`2sp_05`–`2sp_08`).

## Key Verified Benchmarks
* **Hardened Composite Default:** `75/25 Cu/Graphene` (`k_eff = 643.35 W/m·K`, `σ_eff = 6.5525e7 S/m`, `percolation_margin = +0.03`, `percolation_safe = True`).
* **Shared EDTA Chelation Gate:** `pH 6.4` (residual free metal metrics) & `pH 7.2`, `gsh_snar_safe = True`.
* **Optimal p53-Y220C SNAr Selectivity Window:** `2sp_05` (100.00% labeled, 2.78% hyd), `2sp_06` (100.00% labeled, 2.39% hyd), `2sp_07` (91.98% labeled, 0.45% hyd), `2sp_08` (97.77% labeled, 0.77% hyd).
