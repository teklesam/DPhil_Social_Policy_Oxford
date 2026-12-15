# Pre-registration: RQ1 – Heat, drought and the newborn survival gap between adolescent and adult mothers in Sub-Saharan Africa

**Version:** 1.0, 15 December 2026.
**Author:** Samuel Tekle, University of Oxford. **Supervisors:** Lucie Cluver, Jasmin Abdel Ghany, Neil Hart.
**Code:** https://github.com/teklesam/DPhil_Social_Policy_Oxford (git tag `prereg-RQ1-v1.0`). The SHA-256 hash of this file is recorded in `prereg/HASHES.txt`.

## 1. Data already seen (disclosure)
The data are existing Demographic and Health Surveys (DHS). Before this registration the author has:
- computed descriptive newborn mortality by mother's age from 166 DHS surveys in 38 countries (proposal Figures 1, 2 and 4);
- run exploratory heat × maternal-age models (November 2026) on 2.40 million births from 89 GPS-linked surveys in 34 countries. These used a different exposure (Excess Heat Factor heatwave days by trimester, and a 5-day window) and different age bands (10–15, 16–17, 18–24, 25+). The estimates were imprecise and their confidence intervals included zero for every age band.

No model in Section 5 has been run with the exposures, sample and specification registered here. Because the exploratory runs used most GPS-linked surveys, the **confirmatory sample is held out**: the 17 DHS surveys with fieldwork in 2021 or later (Angola 2023, Burkina Faso 2021, DR Congo 2023, Côte d’Ivoire 2021, Ethiopia 2024, Ghana 2022, Kenya 2022, Lesotho 2023, Madagascar 2021, Malawi 2024, Mali 2023, Mozambique 2022, Nigeria 2024, Rwanda 2025, Senegal 2023, Tanzania 2022, Zambia 2024). Together they hold about 513,000 eligible births and 12,500 newborn deaths, including 6,331 births to mothers under 15. Any of these surveys found to have entered the exploratory runs will be dropped from the confirmatory sample, and the drop will be logged before analysis. The same models fitted to all surveys are reported as secondary analyses.

## 2. Hypotheses
- **H1 (heat).** Heat in pregnancy raises the risk of newborn death (death within 28 days) more for adolescent mothers than for mothers aged 25–34: δₐ > 0 in Equation 1 for at least the under-18 groups.
- **H2 (drought).** Drought in pregnancy (24-month SPEI) raises newborn death more for adolescent mothers than for mothers aged 25–34.
- **H3 (gradient).** The excess is largest for mothers under 15, then 15–17, then 18–19, and smallest (possibly zero) for mothers aged 20–24.
- **H4 (timing).** For heat in the 7 days before birth, the age gap is concentrated on day 0 and days 1–6 rather than days 7–27.
- **H5 (modifiers, two-sided).** The age gap differs by residence, education and household wealth. Interpretation: a larger gap among poor and rural mothers points to access to care; a gap that persists among richer, educated, urban mothers points to maternal biology.

## 3. Outcomes
- **Primary:** death within 28 days of a live birth (0/1).
- **Secondary:** death on day 0, days 1–6 and days 7–27; stillbirth plus day-0 death where full pregnancy histories exist.

## 4. Exposures and groups
- **Maternal age at birth:** under 15, 15–17, 18–19 (adolescence, WHO definition) and 20–24 (late adolescence in the extended 10–24 definition; Sawyer et al., 2018, *Lancet Child & Adolescent Health* 2:223–228); reference 25–34. Births to mothers 35+ are excluded from the main comparison. The confirmatory tests concern the three groups under 20; the 20–24 contrast is reported as a secondary, two-sided test.
- **Primary heat exposure:** number of days in the 270 days before birth on which daily maximum wet-bulb temperature in the cluster's ERA5-Land cell exceeded the local 90th percentile for that calendar season, based on the three years before conception.
- **Secondary heat exposures:** the same count at the 75th, 80th, 85th and 95th percentiles; the 7-day window; mean and maximum excess wet-bulb temperature; length of the longest spell of 3+ consecutive days above the 95th percentile.
- **Primary drought exposure:** 24-month SPEI to the month of birth ≤ −0.5 (any drought). Secondary: ≤ −1.3 (severe drought); 3- and 12-month SPEI.

## 5. Analyses
1. **Primary model (Equation 1):** a linear probability model of newborn death on heat, heat × age-group indicators, age-group main effects and confounders (drought and rainfall in the same window for heat models; rainfall and pre-conception drought for drought models; sex, birth order, multiple birth, mother's education, household wealth, residence), with cluster, birth-year and region × calendar-month fixed effects. DHS survey weights. Standard errors clustered by survey cluster.
   **Confirmatory test:** δₐ for each group under 20, one-sided α = 0.05, with Holm correction across the three groups within each exposure (heat, drought). δ for 20–24 is two-sided and secondary.
2. **Structural nested mean model (Equations 2–3)** and **cross-fitted AIPW (Equations 4–5)**, with TMLE as a check: excess deaths per 1,000 births among adolescents' newborns. Learners: stacked penalised regression, random forest and gradient boosting; 5-fold cross-fitting by cluster.
3. **Hierarchical Bayesian version** (logit link; random effects for cluster, region and country; country-varying age effects; exposure measurement model). Reported alongside, not used for the confirmatory test.
4. **Subgroups (H5):** Equation 1 fitted by residence, education and wealth tercile; the differences are reported with 95% CIs and not corrected for multiplicity (exploratory).
5. Secondary exposures and outcomes are reported with Benjamini–Hochberg false discovery rate control.

## 6. Exclusions and checks
- **Sample:** live births in the 15 years before each confirmatory survey to women aged 10–34 at birth. Births are linked to climate at the survey cluster where GPS coordinates are released, and otherwise at the DHS region. Births in the month of interview are excluded because their exposure to death is incomplete.
- **Checks:**
  - mother fixed effects (siblings);
  - reassigning deaths heaped at day 7 and one month;
  - restricting to women who lived at the survey location before the birth;
  - restricting to surveys with GPS coordinates;
  - testing whether heat and drought predict data-quality indicators (heaping, missing or imputed dates, incomplete histories).

## 7. Sample size and power
The analysis uses all eligible births in the confirmatory surveys. Before running any outcome model, the minimum detectable δₐ for each age group will be computed from the number of exposed births. If the minimum detectable effect for mothers under 15 (80% power, one-sided α = 0.05) exceeds 10 deaths per 1,000 births per additional 10 heat days, under-15 and 15–17 births will be pooled, and the decision will be logged.

## 8. Other
- **Deviations** will be logged in `prereg/DEVIATIONS.md`, with a new version and hash, before any changed analysis is run.
- **Separate pre-registrations:** RQ2 and RQ3 will be pre-registered separately before their outcome models are run.
- **Age definition (decided 2026-12-15):** adolescence is primarily 10–19, as defined by WHO; 20–24 is analysed separately as extended adolescence, following Sawyer et al. (2018). Pooled DHS data (2000 onwards) show newborn deaths per 1,000 births of 64.6 at 10–14, 37.9 at 15–19, 27.8 at 20–24 and 25.8 at 25–29, so pooling 20–24 with under-20s would dilute the contrast.
