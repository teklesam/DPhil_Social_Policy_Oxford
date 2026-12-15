# Pre-registration: RQ2 – Does free maternal healthcare reduce the climate penalty on newborns of adolescent mothers in Sub-Saharan Africa?

**Version:** 1.0, 15 December 2026.
**Author:** Samuel Tekle, University of Oxford. **Supervisors:** Lucie Cluver, Jasmin Abdel Ghany, Neil Hart.
**Code:** https://github.com/teklesam/DPhil_Social_Policy_Oxford (git tag `prereg-RQ2-v1.0`). The SHA-256 hash of this file is recorded in `prereg/HASHES.txt`.
**Builds on:** RQ1 pre-registration v1.0 (tag `prereg-RQ1-v1.0`), whose definitions of exposures, outcomes and age groups are used here unchanged.

## 1. Data already seen (disclosure)
The data are existing Demographic and Health Surveys (DHS). Before this registration the author has:
- plotted newborn mortality by mother's age (under 20, 20–24, 25–34) by survey period in 14 study countries, with policy start years marked (proposal Figure 4b). The adolescent gap narrowed over time in countries with and without free maternal care;
- run the RQ1 exploratory heat × age models described in the RQ1 pre-registration.

No model estimating a policy effect (Equations 6 and 7 or Section 5 below) has been run. Care-use outcomes have not been tabulated by policy period.

## 2. Hypotheses
- **H2.1 (care gap under climate stress).** Heat and drought in pregnancy widen the gap in care use between adolescent mothers (under 20) and mothers aged 25–34.
- **H2.2 (primary: deaths).** Free maternal healthcare reduces the excess effect of heat on newborn death among adolescent mothers: κ < 0 in Equation 6 for mothers under 20 compared with mothers aged 25–34.
- **H2.3 (care).** Free maternal healthcare narrows the adolescent–adult gap in care use during heat and drought.
- **H2.4 (drought).** As H2.2, with drought (24-month SPEI ≤ −0.5) in place of heat.

## 3. Outcomes
- **Primary:** death within 28 days of a live birth (0/1).
- **Care outcomes (H2.1, H2.3), for the most recent birth in the 5 years before each survey:** four or more antenatal visits; birth in a health facility; postnatal check of mother or newborn within 2 days.
- **Secondary:** death on day 0, days 1–6 and days 7–27.

## 4. Policy, exposure and groups
- **Free maternal healthcare** (Pct = 1 from the start date; national free delivery or exemption from user fees for pregnancy and delivery care):

  | Country | Start | Role in primary analysis |
  |---|---|---|
  | Senegal | 2005 | treated |
  | Burkina Faso | 2007 | treated (80% delivery subsidy, full for the poorest) |
  | Ghana | July 2008 | treated (four poorest regions from Sept 2003: sensitivity analysis) |
  | Sierra Leone | April 2010 | treated |
  | Kenya | June 2013 | treated |
  | Zambia | 2006 | excluded (rural areas only, weakly implemented): sensitivity analysis |

  Comparison countries are never treated or not yet treated: Nigeria, Liberia, Rwanda, Benin, Burundi, Mozambique, Niger and Zimbabwe.
- **Policy-date verification (before any model is run):** the start date and scope of free maternal care in every comparison country will be checked against published sources and logged in `prereg/policy_verification_RQ2.md`. Burundi (2006), Niger (2006) and Benin (free caesarean section, 2009) are reported to have introduced partial free maternal care. A country with a national free delivery policy is moved to the treated group with its verified date; a country with a partial policy (e.g. caesarean only) stays a comparison in the primary analysis and is dropped in a sensitivity analysis. This classification is fixed and logged before any outcome model is run.
- **Exposures:** the RQ1 primary heat measure (days above the local 90th seasonal percentile of daily maximum wet-bulb temperature over the 270 days before birth) and drought (24-month SPEI ≤ −0.5).
- **Age groups:** primary contrast is mothers under 20 (pooled, for power) against mothers aged 25–34. Under 15, 15–17, 18–19 and 20–24 are reported separately as secondary analyses.

## 5. Analyses
1. **Primary model (Equation 6):** Equation 1 of RQ1 with the policy indicator Pct and its interactions with heat, age group and heat × age group, plus country and birth-year fixed effects. κ, the coefficient on P × H × (under 20), is the primary estimand.
2. **Staggered adoption:** to avoid comparisons with already-treated countries, κ is estimated with group-time effects that compare each treated country only with not-yet-treated and never-treated countries (Callaway and Sant'Anna, 2021), applied to the country-year adolescent–adult gap in the heat effect, Γct. Interaction-weighted estimates (Sun and Abraham, 2021) are a check.
3. **Event study (Equation 7):** effects by years since adoption from −10 to +10, binned in 2-year intervals, with the year before adoption as reference.
4. **Inference:** with only five treated countries, standard errors use the wild cluster bootstrap clustered by country (Webb weights, 9,999 draws). One-sided α = 0.05 for H2.2; H2.1, H2.3 and H2.4 are two-sided at α = 0.05 with Holm correction across the four hypotheses.
5. **Synthetic control and synthetic difference-in-differences** for Kenya and Sierra Leone separately (secondary), using comparison countries only.
6. **Hierarchical Bayesian version** of Equation 6 with country-varying policy effects (reported alongside, not used for the confirmatory test).

## 6. Checks
- Pre-trends: event-study coefficients before adoption; sensitivity of κ to bounded departures from parallel trends (Rambachan and Roth, 2023).
- Whether free care or drought changes who becomes an adolescent mother (age at first birth, education, wealth composition).
- Ghana's 2003 partial exemption and Zambia's rural policy as alternative codings.
- All RQ1 measurement and data-quality checks.

## 7. Power
With five treated countries, power depends more on the number of countries than on births. Before running any outcome model, the minimum detectable κ will be computed by simulation from the comparison-country data, and reported. If it exceeds 10 deaths per 1,000 births per 10 heat days, H2.2 will be reported as underpowered and interpreted descriptively, and this will be logged.

## 8. Other
- **Deviations** are logged in `prereg/DEVIATIONS.md` with a new version and hash before any changed analysis is run.
- **Timing:** this plan is registered before policy effects are estimated. If the RQ1 primary results change the exposure definition (through a logged RQ1 deviation), the RQ2 plan will be updated in the same way, with a new version, before RQ2 models are run.
