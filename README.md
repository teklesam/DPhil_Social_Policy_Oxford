# Heat, drought and the newborns of adolescent mothers in Sub-Saharan Africa

Code and pre-registrations for the DPhil in Social Policy project
**"Can Free Maternal Healthcare and School Fee Abolition Protect the Newborns of Adolescent Mothers from Extreme Heat and Drought in Sub-Saharan Africa?"**
(Samuel Tekle Mengistu, cited as **Mengistu S. T.**, Department of Social Policy and Intervention, University of Oxford).

**Pre-registrations:** [RQ1 – ResearchBox #12432](https://researchbox.org/12432) · [RQ2 – ResearchBox #12434](https://researchbox.org/12434) · [RQ3 – ResearchBox #12435](https://researchbox.org/12435) (see [How to cite](#how-to-cite)).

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
| RQ1 – heat, drought and the age gap | Registered 15 Dec 2026 (v1.0) | [`prereg-RQ1-v1.0`](../../tree/prereg-RQ1-v1.0/prereg) | [#12432](https://researchbox.org/12432) (code ZTBDRE) |
| RQ2 – free maternal healthcare | Registered 15 Dec 2026 (v1.0) | [`prereg-RQ2-v1.0`](../../tree/prereg-RQ2-v1.0/prereg) | [#12434](https://researchbox.org/12434) (code TRTBGG) |
| RQ3 – free secondary schooling | Registered 15 Dec 2026 (v1.0) | [`prereg-RQ3-v1.0`](../../tree/prereg-RQ3-v1.0/prereg) | [#12435](https://researchbox.org/12435) (code FKSISB) |

The ResearchBox boxes are in draft (peer-review) mode until the papers are accepted; open them
with the code shown. To check that a PDF is the registered version, compare its SHA-256 hash
(`shasum -a 256 prereg/prereg_RQ1_v1.0.pdf`) with `prereg/HASHES.txt`. The pre-registration
PDFs list the author as Samuel Tekle; this is the same person as Mengistu S. T.

## How to cite

- Mengistu ST. Heat, drought and the newborn survival gap between adolescent and adult mothers in Sub-Saharan Africa: pre-registration of Research Question 1, version 1.0. ResearchBox #12432; 2026. https://researchbox.org/12432
- Mengistu ST. Does free maternal healthcare reduce the climate penalty on newborns of adolescent mothers in Sub-Saharan Africa? Pre-registration of Research Question 2, version 1.0. ResearchBox #12434; 2026. https://researchbox.org/12434
- Mengistu ST. Does free secondary schooling reduce the climate penalty on newborns of adolescent mothers, alone and with free maternal healthcare? Pre-registration of Research Question 3, version 1.0. ResearchBox #12435; 2026. https://researchbox.org/12435

Code: Mengistu ST. DPhil_Social_Policy_Oxford [code repository]. GitHub; 2026. https://github.com/teklesam/DPhil_Social_Policy_Oxford

## Ethics and governance

The project uses anonymised secondary data only. Ethical approval will be sought from the
University of Oxford before analysis. Results are reported only in aggregate, and never
mapped at a scale that could identify a community. Use of AI tools is logged in
[`docs/AI_USE_LOG.md`](docs/AI_USE_LOG.md).

## Supervision

Professor Lucie Cluver (primary), Dr Jasmin Abdel Ghany and Prof. Seth Flaxman.



## Licence

Licence to be confirmed before the first code release.
