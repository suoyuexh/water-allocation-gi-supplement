# Numerical results

These CSV files accompany *A Bi-Level Multiagent Model of Water Allocation Policies and Urban Green Infrastructure Investment*. Figure and table numbers follow the manuscript and [supplemental materials](../supplemental_material_asce.pdf).

| Manuscript item | CSV file | Contents |
| --- | --- | --- |
| Fig. 4 | [fig04_policy_cost_equity.csv](fig04_policy_cost_equity.csv) | Unit water costs and inter-urban Gini coefficients by management case and green infrastructure (GI) scenario |
| Fig. 5 | [fig05_policy_hydrology.csv](fig05_policy_hydrology.csv) | Available-surface-water and water-cycle/storage-change ratios by management case and GI scenario |
| Fig. 6 | [fig06_inflow_precipitation_cost.csv](fig06_inflow_precipitation_cost.csv) | The 25 inflow and precipitation combinations per panel, reported as unit water cost |
| Fig. 7 | [fig07_inflow_precipitation_equity.csv](fig07_inflow_precipitation_equity.csv) | The 25 inflow and precipitation combinations per panel, reported as the Gini coefficient |
| Table 2 | [table02_water_supply_portfolios.csv](table02_water_supply_portfolios.csv) | Supply fractions from surface water, groundwater, stormwater, and rainwater |
| Fig. S5 | [figS05_calibration_validation_metrics.csv](figS05_calibration_validation_metrics.csv) | Reported calibration and validation statistics for the seven urban areas |
| Fig. S6 | [figS06_optimizer_convergence.csv](figS06_optimizer_convergence.csv) | Mean fitness by iteration for the three allocation policies |
| Table S12 | [tableS12_joint_hydroclimate_summary.csv](tableS12_joint_hydroclimate_summary.csv) | Outcome ranges, dry–dry and wet–wet values, and maximum absolute interaction residuals across the 25 hydroclimatic scenarios |
| Table S13 | [tableS13_gi_area_sensitivity.csv](tableS13_gi_area_sensitivity.csv) | Cost and Gini coefficient at three limits on constructible GI area |
| Table S14 | [tableS14_gi_cost_decision_interval.csv](tableS14_gi_cost_decision_interval.csv) | Cost and Gini coefficient at three GI cost multipliers under monthly and three-month decisions |

The values in the files for Figs. 4–7 are given at the precision displayed in the figures. In Figs. 6–7, a scenario with 0% upstream inflow change and 0% local precipitation change is the baseline. The file for Fig. S5 contains the metrics printed on the figure. The monthly flow series are shown in the supplemental PDF.

`DNM` is decentralized management, `WTS` is water trading, `WQS` is a withdrawal quota, `WTaS` is a progressive water tariff, `CPOM-C` is centralized cost minimization, and `CPOM-E` is centralized equity optimization. `USD_per_m3` denotes US dollars per cubic metre. Supply fractions and the Gini coefficient are dimensionless.
