# Heat, drought and the newborns of adolescent mothers in Sub-Saharan Africa

Code and pre-registrations for the DPhil in Social Policy project
**"Can Free Maternal Healthcare and School Fee Abolition Protect the Newborns of Adolescent Mothers from Extreme Heat and Drought in Sub-Saharan Africa?"**
(Samuel Tekle, Department of Social Policy and Intervention, University of Oxford).

## Research questions

| RQ | Question | Design |
|----|----------|--------|
| RQ1 | How do extreme heat (wet-bulb temperature) and drought (24-month SPEI) in pregnancy change the survival gap between newborns of adolescent and adult mothers, on day 0, days 1–6 and days 7–27, and across residence, education and wealth? | Fixed-effects benchmark, g-estimation of a structural nested mean model, cross-fitted AIPW/TMLE |
| RQ2 | Does free maternal healthcare reduce this excess, and does it close climate-related gaps in care use? | Staggered difference-in-differences and event studies; synthetic control as a check |
| RQ3 | Does free lower secondary schooling reduce the excess through later first births and more care use, and do the two policies together protect more than either alone? | Cohort difference-in-differences |

Primary and sensitivity models are also estimated as hierarchical Bayesian models (Stan, brms, NumPyro).

## Repository structure

```
code/
  00_setup/            package versions (renv.lock, requirements.txt), paths, seeds
  01_policy_dates/     policy start-date database and source checks
  02_climate_linkage/  ERA5-Land wet-bulb and SPEI extraction at DHS cluster locations
  03_rq1/              RQ1 models (Equations 1–5) and checks
  04_rq2/              RQ2 staggered DiD, event studies, synthetic control
  05_rq3/              RQ3 cohort models and joint-policy model
prereg/                registered pre-registration PDFs, hashes and deviations log
docs/                  versioning rules and AI-use log
outputs/               aggregate tables and figures only
```

## Data

This repository contains **no survey or climate data**.

- **DHS** birth histories and GPS coordinates are available from the DHS Program
  (https://dhsprogram.com) after project registration. Under the DHS Terms of Use they
  may not be redistributed, so they are excluded by `.gitignore`, together with any
  cluster-level derived file.
- **ERA5-Land** daily reanalysis is available from the Copernicus Climate Data Store.
- **Policy dates** are compiled from national legislation and published evaluations
  and will be released in `code/01_policy_dates/` with sources for every date.

To reproduce the analysis, register with the DHS Program, download the listed surveys
into a local `data/` folder (never committed), and run the scripts in numbered order.

## Pre-registration and versioning

Each research question is pre-registered on ResearchBox (https://researchbox.org)
before any outcome model is run. The registered PDF is stored in `prereg/`, its SHA-256
hash is recorded in `prereg/HASHES.txt` and in the ResearchBox box, and the commit is
tagged (`prereg-RQ1-v1.0`, and so on). Any change after registration is logged in
`prereg/DEVIATIONS.md` before the changed analysis is run. Full rules are in
[`docs/VERSIONING.md`](docs/VERSIONING.md).

| Pre-registration | Status | Tag | ResearchBox |
|------------------|--------|-----|-------------|
| RQ1 | Drafting | – | – |
| RQ2 | Planned | – | – |
| RQ3 | Planned | – | – |

## Ethics and governance

The project uses anonymised secondary data only. Ethical approval will be sought from the
University of Oxford before analysis. Results are reported only in aggregate, and never
mapped at a scale that could identify a community. Use of AI tools is logged in
[`docs/AI_USE_LOG.md`](docs/AI_USE_LOG.md).

## Supervision

Professor Lucie Cluver (primary), Dr Jasmin Abdel Ghany and Dr Neil Hart.

## Licence

Licence to be confirmed before the first code release.
