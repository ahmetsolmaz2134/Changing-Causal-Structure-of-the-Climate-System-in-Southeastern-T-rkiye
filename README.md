# Changing Causal Structure of the Climate System in Southeastern Türkiye

### Transfer Entropy, Granger Causality and Climate-Network Analysis (1990–2025)

[![Data](https://img.shields.io/badge/Data-NASA%20POWER-blue)](https://power.larc.nasa.gov/)
[![Period](https://img.shields.io/badge/Period-1990--2025-orange)](#data-and-study-area)
[![Region](https://img.shields.io/badge/Region-9%20Provinces-green)](#data-and-study-area)
[![Methods](https://img.shields.io/badge/Methods-Transfer%20Entropy%20%7C%20Granger-purple)](#methodological-framework)

---

## Research overview

Climate variability is commonly investigated through trends in individual variables. This project takes a complementary systems perspective: it examines whether the directional statistical dependencies and information-transfer relationships among climate variables differ across provinces and periods in Southeastern Türkiye.

The workflow uses monthly NASA POWER-derived climate series for nine provinces and six variables: mean air temperature, total precipitation, relative humidity, wind speed, solar radiation and reference evapotranspiration (ET0).

**Research question:** How do the estimated directional relationships among the principal climate variables vary across provinces and through time?

The analyses combine Granger-causality testing, a discrete Shannon Transfer Entropy (TE) estimator, surrogate-based significance testing, directed network construction and moving-window network metrics.

> **Interpretation note:** Granger causality and Transfer Entropy identify directional temporal dependence under their modelling assumptions. They do not, by themselves, establish physical or experimental causation.

## Study area and data

- **Region:** Southeastern Türkiye (GAP region)
- **Provinces:** Adıyaman, Batman, Diyarbakır, Gaziantep, Kilis, Mardin, Şanlıurfa, Siirt and Şırnak
- **Period in the available scripts and data files:** January 1990–December 2025
- **Temporal resolution:** Daily source data aggregated to monthly series
- **Source:** NASA POWER, Agroclimatology community
- **Variables:** T2M, PRECTOTCORR, RH2M, WS2M, ALLSKY_SFC_SW_DWN and EVPTRNS
- **Software:** R

The repository contains a standardized/stationary monthly dataset, rather than the original daily download and the complete raw monthly input file. The scripts describe the daily-to-monthly aggregation workflow.

## Main quantitative findings

### Overall directed network

The repository's global-metrics table reports the following network summary:

| Metric | Reported value |
|---|---:|
| Climate variables (nodes) | **6** |
| Directed connections (edges) | **15** |
| Directed network density | **0.50** |
| Global efficiency (as stored in the output table) | **9.8089** |

The density value corresponds to 15 observed directed links among 30 possible non-self directed links. The global-efficiency value is reproduced from the supplied CSV; its definition and normalization should be documented before comparison with other studies.

### Historical–recent structural differences

The structural-shift table compares the periods **1990–2000** and **2001–2025**. The largest reported changes are:

| Directional pathway | 1990–2000 TE | 2001–2025 TE | Difference |
|---|---:|---:|---:|
| Temperature → Wind | 0.0954 | 0.0000 | **−0.0954** |
| Temperature → Precipitation | 0.1876 | 0.1292 | **−0.0584** |
| Precipitation → ET0 | 0.1436 | 0.2000 | **+0.0564** |
| Humidity → Precipitation | 0.0666 | 0.0184 | **−0.0482** |
| Radiation → Temperature | 0.1214 | 0.1557 | **+0.0343** |
| ET0 → Temperature | 0.0415 | 0.0137 | **−0.0278** |

In this output, precipitation → ET0 shows the largest increase, while temperature → wind shows the largest decrease. A zero estimate means that the implemented estimator/network threshold did not retain a positive link; it should not be interpreted as proof that the physical interaction ceased to exist.

Other reported increases include humidity → ET0 (0.0975 to 0.1167), ET0 → radiation (0.0052 to 0.0198), wind → ET0 (0.0463 to 0.0607), radiation → precipitation (0.1315 to 0.1460), and radiation → humidity (0.0959 to 0.1054). Wind → temperature is listed as an emerging link (0.0000 to 0.0029).

### Province-level Transfer Entropy

The province-level TE output contains **54 directional-pair estimates** (six selected variable pairs for each of nine provinces). Some recurring patterns in the supplied table are:

- Radiation → temperature is the dominant direction in the radiation–temperature pair in **all nine provinces**; reported net information flow ranges from **0.1039 to 0.1660**.
- Precipitation → ET0 is the dominant direction in the precipitation–ET0 pair in **all nine provinces**; net flow ranges from **−0.1124 to −0.2121** when the pair is ordered as ET0 versus precipitation in the output table.
- Temperature → relative humidity is the dominant direction in the temperature–humidity pair in all nine provinces; reported net flow ranges from **0.1062 to 0.1971**.
- The wind–ET0 and humidity–precipitation relationships show more province-to-province variation.

These are descriptive estimates from the implemented discretized estimator. They should not be treated as statistically established links unless supported by an appropriate inferential procedure.

### Surrogate significance test

The surrogate output evaluates **temperature → ET0** separately for each province using 200 circular time-shift surrogates. **None of the nine province-level tests is significant at p < 0.05**; reported p-values range from **0.2090 to 0.4975**.

This is an important qualification: the province-level observed TE values for temperature → ET0 are positive, but the current surrogate test does not provide evidence that they exceed the selected time-shift null distribution. Therefore, observed TE magnitude alone must not be described as statistically significant.

### Granger-causality results

The supplied Granger table contains **45 tests** (five preselected directional pairs × nine provinces). At the reported 5% threshold, **44 of 45** entries are marked significant. The only non-significant result is wind → ET0 in Batman (**F = 1.742, p = 0.0562**).

The largest F-statistics in the table occur for Diyarbakır and Mardin, particularly for temperature → ET0 (Diyarbakır **F = 33.546**; Mardin **F = 31.668**). The table reports p-values rounded to zero in several rows; these should be written as **p < 0.001**, not p = 0.

The Granger tests are restricted to five preselected pairs and should not be interpreted as a complete six-variable causal system.

## Temporal network analysis

The temporal network metrics table reports five 15-year windows, advanced in five-year steps:

| Window | Network density | Notable reported structure |
|---|---:|---|
| 1990–2004 | 0.50 | Radiation out-degree = 4; ET0 betweenness = 0.50 |
| 1995–2009 | 0.50 | Radiation out-degree = 4; ET0 and wind betweenness = 0.50 |
| 2000–2014 | 0.50 | Radiation out-degree = 4; ET0 betweenness = 0.50 |
| 2005–2019 | 0.50 | Humidity betweenness = 0.55 |
| 2010–2024 | 0.50 | Radiation out-degree = 4; ET0 betweenness = 0.50 |

The reported density is constant across these windows, while node-level centrality values vary. This illustrates why density alone is insufficient to describe network reorganization. The moving-window output should nevertheless be treated as exploratory until the pooling and time-series continuity issues described below are resolved.

## Methodological framework

| Component | Implementation in the repository | Purpose |
|---|---|---|
| NASA POWER acquisition | Daily data for nine coordinate locations | Build the climate dataset |
| Temporal aggregation | Daily values converted to monthly means/totals | Establish a common monthly time step |
| Anomaly analysis | Monthly climatology, anomalies and standardized anomalies | Describe temporal variability |
| Preprocessing | Deseasonalization, linear detrending and z-score scaling | Prepare series for dependence analysis |
| Stationarity diagnostics | ADF and KPSS results are supplied in a CSV | Document post-processing diagnostics |
| Granger causality | VAR lag selection (AIC) and pairwise Granger tests | Test predictive temporal dependence |
| Shannon Transfer Entropy | Five-bin quantile discretization, one-step history | Estimate directional information transfer |
| Surrogate inference | 200 circular time shifts for temperature → ET0 | Compare observed TE with a surrogate null |
| Directed network analysis | Net TE flow and directed graph metrics | Summarize system structure |
| Temporal network analysis | 15-year windows with five-year steps | Explore changing network organization |
| Epoch comparison | 1990–2000 versus 2001–2025 | Compare historical and recent estimates |

## Figures

### Causal information transfer and network structure

![Causal structural shift](15b702e6-c318-4d1e-a8a1-c7a00e5ded39.png)

![Causal climate network](22a8ba57-bf30-4dc5-88ca-715f08a107ad.png)

![Network structural metrics](26b96403-990b-4498-aedc-0369cd2d9dd8.png)

![Temporal network evolution](4151f9ff-5b27-43d2-a254-50891e0baac7.png)

![Transfer Entropy results](50500b72-ccb2-4313-b56c-5369435a514b.png)

![Granger causality results](60a424da-7090-4a27-899e-6bf76c4ce0bb.png)

![Additional network analysis](b259d59f-ccef-431d-829b-06b331aed0e9.png)

![Additional structural analysis](bda1e21c-5cf1-4873-9ede-94a5429f4e57.png)

### Regional and province-level climate variability

![Regional temperature variability](Figure2_Regional_Temperature_Variability.png)

![Temperature evolution across nine provinces](Figure_Regional_9Provinces_Temperature.png)

![Adıyaman climate variability](Figure_Climate_Variability_Adiyaman.png)

![Batman climate variability](Figure_Climate_Variability_Batman.png)

![Diyarbakır climate variability](Figure_Climate_Variability_Diyarbakir.png)

![Gaziantep climate variability](Figure_Climate_Variability_Gaziantep.png)

![Kilis climate variability](Figure_Climate_Variability_Kilis.png)

![Mardin climate variability](Figure_Climate_Variability_Mardin.png)

![Şanlıurfa climate variability](Figure_Climate_Variability_Sanliurfa.png)

![Siirt climate variability](Figure_Climate_Variability_Siirt.png)

![Şırnak climate variability](Figure_Climate_Variability_Sirnak.png)

## Reproducibility and files

The repository includes numbered R scripts (**1.R–14.R**), the standardized monthly dataset and exported CSV result tables:

- `GAP_Stationary_Climate_Series_1990_2025.csv`
- `Table_Granger_Physical_9Provinces.csv`
- `Table_Transfer_Entropy_9Provinces_EN.csv`
- `Table_Transfer_Entropy_Surrogate_Significance_9Provinces.csv`
- `Table_Causal_Network_Global_Metrics_EN.csv`
- `Table_Causal_Network_Node_Metrics_EN.csv`
- `Table_Causal_Network_Structural_Shift.csv`
- `Table_Temporal_Network_Metrics_Evolution.csv`
- `Table_Post_Stationarity_Check.csv`

The first script downloads daily NASA POWER data and creates monthly data files. Those raw daily/monthly inputs are not currently committed, so the full workflow is not yet reproducible from the repository alone. The CSV tables allow readers to inspect the reported outputs.

## Important methodological limitations and next steps

The project is a promising exploratory framework, but several issues must be resolved before its results can support strong causal or publication-level conclusions:

1. **Period consistency:** The current scripts and committed dataset cover 1990–2025. The earlier 1981–2025 label has therefore been removed.
2. **Province pooling:** Several network scripts apply TE calculations to columns after combining rows from all provinces. This concatenates separate provincial time series and can create artificial transitions at province boundaries. A defensible regional network should first construct a synchronized regional series (with a documented aggregation rule), or estimate province-specific networks and then compare them.
3. **Surrogate inference scope:** The committed surrogate test covers only temperature → ET0, not every edge in the network. The nine tests are all non-significant at the 5% level. Surrogate testing should be extended to all candidate links with multiple-testing control.
4. **Transfer Entropy estimator:** Quantile binning, bin number, lag choice, sample-size bias and sensitivity to ties can materially affect discrete TE estimates. Robustness should be assessed across binning schemes, lags and surrogate designs.
5. **Stationarity evidence:** The supplied post-stationarity CSV repeats the same ADF/KPSS values for all province-variable combinations. The actual test outputs should be regenerated from each series and exported with test statistics and p-values.
6. **Granger specification:** The current workflow uses pairwise tests on a selected set of five pairs. A multivariate VAR/VECM strategy, residual diagnostics, lag sensitivity and multiple-testing adjustment would provide a stronger basis for inference.
7. **ET0 variable definition:** The acquisition script selects NASA POWER `EVPTRNS` and labels its monthly sum as ET0. Its product definition, units and suitability as FAO-56 reference evapotranspiration should be verified; the script's comment about calculating Penman–Monteith ET0 does not implement that calculation.
8. **Network metrics:** The global-efficiency value and graph-construction thresholds require explicit definitions. Network metrics should be recomputed from a single documented adjacency matrix and accompanied by sensitivity analysis.

Accordingly, the numerical results above are reported as **repository outputs**, not as independently validated causal effects. The strongest current contribution is the integration of information-theoretic measures and network concepts into a regional climatological research workflow.

## Conclusion

The supplied outputs suggest that the estimated directional information-transfer structure is not identical across all periods and variable pairs. The historical–recent comparison highlights a stronger estimated precipitation → ET0 pathway and a weaker temperature → wind pathway. Province-level TE estimates also show recurring directional patterns, while the available surrogate analysis cautions against treating every observed TE value as statistically significant.

A key next stage is to correct the regional pooling strategy, regenerate series-specific diagnostics and extend surrogate inference across the full network. These steps are essential for distinguishing robust climate-system signals from estimator and preprocessing artefacts.

## Author

**Ahmet Solmaz**

Geography | Climatology | Climate Variability and Change | Quantitative Climate Research

This research project was designed and developed by **Ahmet Solmaz** using R and NASA POWER data.
