# Pre-registration: RQ3 – Does free secondary schooling reduce the climate penalty on newborns of adolescent mothers, alone and with free maternal healthcare?

**Version:** 1.0, 15 December 2026.
**Author:** Samuel Tekle, University of Oxford. **Supervisors:** Lucie Cluver, Jasmin Abdel Ghany, Neil Hart.
**Code:** https://github.com/teklesam/DPhil_Social_Policy_Oxford (git tag `prereg-RQ3-v1.0`). The SHA-256 hash of this file is recorded in `prereg/HASHES.txt`.
**Builds on:** RQ1 v1.0 (exposures, outcomes, age groups) and RQ2 v1.0 (free maternal care coding and verification).

## 1. Data already seen (disclosure)
The data are existing Demographic and Health Surveys (DHS). Before this registration the author has:
- plotted newborn mortality by mother's age by survey period in 14 study countries, with the start years of free lower secondary schooling marked (proposal Figure 4);
- run the RQ1 exploratory heat × age models described in the RQ1 pre-registration.

No model using schooling cohort exposure (Equation 8 or Section 5 below) has been run, and schooling, age at first birth and care use have not been tabulated by cohort exposure.

## 2. Hypotheses
- **H3.1 (pathway).** Women exposed to free lower secondary schooling complete more years of schooling, have their first birth later, and are less likely to give birth before age 20.
- **H3.2 (primary: deaths).** Exposure to free schooling reduces the excess effect of heat on newborn death among adolescent mothers: κˢ < 0 in Equation 8 for mothers under 20 against mothers aged 25–34.
- **H3.3 (population level).** Exposure to free schooling reduces heat-related newborn deaths to births before age 20 per 1,000 women in the cohort. This outcome does not depend on who becomes an adolescent mother.
- **H3.4 (joint, exploratory, two-sided).** Free schooling and free maternal care together reduce the adolescent heat penalty more than the sum of each alone (κᴾˢ < 0 in Equation 8).

## 3. Outcomes
- **Primary:** death within 28 days of a live birth (0/1).
- **Pathway outcomes (H3.1):** completed years of schooling; completed lower secondary school; age at first birth; first birth before age 20.
- **Population outcome (H3.3):** newborn deaths to births before age 20, per 1,000 women in each country × birth-year cohort, among women observed to age 20.
- **Secondary:** death on day 0, days 1–6 and days 7–27; the RQ2 care outcomes.

## 4. Policy exposure and groups
- **Free lower secondary schooling** (abolition year):

  | Country | Year | Source |
  |---|---|---|
  | Ghana | 1997 | Bhuwania & Heymann 2022 (primary and secondary together) |
  | Sierra Leone | 2000 | Bhuwania & Heymann 2022 |
  | Kenya | 2003 | Bhuwania & Heymann 2022 |
  | Nigeria | 2004 | Bhuwania & Heymann 2022 |
  | Senegal | 2005 | Bhuwania & Heymann 2022 |
  | Rwanda | 2009 | Bose et al. 2024 (2003 in Bhuwania & Heymann: sensitivity analysis) |
  | Liberia | 2011 | Bose et al. 2024 |
  | Zambia | 2011 | Bose et al. 2024 |

  Comparison countries: Benin, Burundi, Mozambique, Niger and Zimbabwe. As in RQ2, the dates and scope of fee abolition in every country are verified and logged in `prereg/policy_verification_RQ3.md` before any model is run, and the classification is then fixed.
- **Cohort exposure:** Sₘ = 1 if woman m was aged 12 or younger in the abolition year, i.e. young enough to enter lower secondary school after fees were removed. The country's official lower secondary entry age (UNESCO Institute for Statistics) replaces 12 where it differs. Women aged 13–15 in the abolition year are partially exposed and excluded from the primary analysis.
- **Placebo cohort:** women aged 16–19 in the abolition year, who had left lower secondary school before fees were removed.
- **Climate exposures and age groups:** as RQ2 (RQ1 primary heat measure; 24-month SPEI ≤ −0.5; under 20 pooled against 25–34, finer groups secondary).

## 5. Analyses
1. **Pathway (H3.1):** cohort difference-in-differences of each pathway outcome on Sₘ, with country and birth-year fixed effects and country-specific linear cohort trends.
2. **Primary (Equation 8, H3.2):** Equation 1 of RQ1 with Sₘ and its interactions with heat, age group and heat × age group, plus country and mother's birth-year fixed effects. κˢ on S × H × (under 20) is the primary estimand.
3. **Population level (H3.3):** cohort-level regression of the population outcome on cohort heat exposure, Sₘ and their interaction. H3.2 and H3.3 must agree in sign for the schooling effect to be interpreted as protection rather than a change in who becomes a young mother.
4. **Joint (H3.4):** Equation 8 with Pct (RQ2 coding), Sₘ and their product.
5. **Inference:** wild cluster bootstrap clustered by country (Webb weights, 9,999 draws). One-sided α = 0.05 for H3.2; H3.1 and H3.3 two-sided with Holm correction across hypotheses H3.1–H3.3; H3.4 reported without a confirmatory test.
6. **Hierarchical Bayesian version** with country-varying cohort effects (reported alongside).

## 6. Checks
- Placebo cohort test (Section 4): κˢ for the placebo cohort should be zero.
- Event-study by birth cohort relative to the first exposed cohort.
- Rwanda's alternative date; excluding countries where primary and secondary fees were abolished together (Ghana, Kenya, Nigeria, Senegal, Sierra Leone).
- Whether drought in childhood changes schooling independently of the policy (drought at ages 10–15 as a control).
- All RQ1 measurement and data-quality checks.

## 7. Power
Power depends mainly on the eight treated countries and on how many exposed women have reached childbearing age by their latest survey. For the latest abolitions, exposed women are at most about 20 at Liberia's latest survey (2019–20) and 25 at Zambia's (2024), so these countries contribute mostly births under 20. The minimum detectable κˢ will be computed by simulation before any outcome model is run; if it exceeds 10 deaths per 1,000 births per 10 heat days, H3.2 will be reported as underpowered and interpreted descriptively, and this will be logged.

## 8. Other
- **Deviations** are logged in `prereg/DEVIATIONS.md` with a new version and hash before any changed analysis is run.
- Changes to RQ1 or RQ2 definitions made through logged deviations carry over to this plan in a new version before RQ3 models are run.
