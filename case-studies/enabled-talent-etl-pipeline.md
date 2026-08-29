# Disability Employment ETL Pipeline — Enabled Talent

**MSBA Capstone, Costello College of Business, George Mason University**
Team: Nicholas Asasouk · Suleyman Karimov · Ehtisham Khan · Dat Le · Niza Simunyola

[← Back to portfolio](../README.md) · [GitHub repo](https://github.com/dat-c-le/enabled-talent-etl-pipeline)

---

## Overview

Enabled Talent connects people with disabilities to employers and was preparing to expand into the U.S. market. They needed reliable disability employment intelligence to prioritize where to expand, but had no way to produce it beyond manual spreadsheet work.

We built them a reusable data system instead of a one-time report: a Python ETL pipeline that pulls disability employment data from the Census Bureau and BLS, loads it into Google BigQuery, and feeds a Looker Studio dashboard the client can filter and refresh on their own.

**Stack:** Python · Census ACS API · BLS API · Google BigQuery · Looker Studio

**Delivered:**
- 5 production BigQuery tables (~85,000 rows): 4 ACS tables at 52 states × 14 years (2010–2024, excluding 2020) and one national BLS CPS table covering 818 disability labor-force series (2008–2024)
- A validated, one-click pipeline (`run_pipeline.bat`) a non-technical user can run to refresh the warehouse
- A full handoff package: GitHub repo, setup tutorial, technical build log, and client documentation

---

## Business Problem

The data Enabled Talent needed existed, but not in a usable form:

- **No unified source** — relevant data lived across Census ACS tables, BLS publications, and disconnected raw files, each with its own format and variable codes.
- **Manual research load** — every refresh or new question meant re-downloading, re-cleaning, and re-interpreting data by hand, which didn't scale and introduced error every time it was repeated.
- **Limited market targeting** — without a consistent dataset, the client couldn't reliably compare states or industries to decide where U.S. expansion made sense.

The core ask: turn scattered public data into a repeatable market-intelligence tool, and hand it off in a state where the client could run it without us.

---

## Methodology

We worked in four phases — research, build, deliver, transition:

**1. Research.** Identified the Census ACS tables with disability breakdowns (S1810, S1811, B18120, B18121 — population, employment, and earnings by disability status) and the BLS CPS "Persons with a Disability" series (818 series covering disability status × sex × age × race/ethnicity × labor-force status, plus occupation, industry, and class-of-worker detail).

**2. Build.** A four-stage pipeline (`main.py`, runnable end-to-end or by step):
- **Extract** — pulls ACS 1-year estimates and BLS CPS series from their public APIs
- **Transform** — normalizes column names across years (Census changed variable labels mid-series), converts percent-estimate columns to actual counts, decodes BLS dimension codes into readable labels, and attaches FIPS geography
- **Validate** — checks row counts, duplicates, FIPS coverage, null rates, and year completeness before anything loads
- **Load** — writes cleaned tables into BigQuery (`disability_employment` dataset)

**3. Deliver.** Connected BigQuery directly to Looker Studio so dashboard views update from the warehouse rather than static exports.

**4. Transition.** Documented the refresh process, wrote a non-technical step-by-step tutorial, and kept API credentials out of the codebase entirely (`.env`, service-account JSON, both git-ignored).

**A representative engineering problem:** while preparing the correlation analysis below, we found that two ACS tables (B18120, B18121) had *no real state-level data* for 2010–2023 — only 2024 — despite the extractor appearing to run cleanly. The cause was a merge artifact (`NAME.1`) left in cached raw CSVs by an older bug; a state-extraction fast path was reading that artifact as if it were a real Census variable ID, which made the Census API silently reject the whole batch request (HTTP 204, no error). The fix replaced a column *blacklist* with a regex *whitelist* matching actual Census variable ID patterns, so any future artifact gets excluded regardless of its name — then we backfilled all 13 missing years for both tables and reloaded BigQuery.

**Data ethics:** public, aggregated data only (state/county level, no PII), sources disclosed (Census Bureau, BLS), known limitations documented (2020 ACS gap, small-sample suppression, CPS state-level data not available), and credentials kept out of source control.

---

## Insights

Once the warehouse was reliable, we ran Pearson correlation analysis across state-year observations (2010–2024, excluding 2020) to see what actually moves the disability employment rate:

| Driver | Pearson r | p-value | n |
|---|---|---|---|
| Less than high school education (share) | **−0.79** | <0.001 | 570 |
| Some college / associate degree (share) | **+0.58** | <0.001 | 570 |
| Bachelor's degree or higher (share) | +0.52 | <0.001 | 570 |
| High school grad, no college (share) | −0.12 | 0.005 | 570 |
| Cognitive difficulty prevalence | +0.61 | <0.001 | 468 |
| Hearing difficulty prevalence | +0.59 | <0.001 | 468 |
| Independent living difficulty prevalence | +0.36 | <0.001 | 468 |
| Vision difficulty prevalence | +0.31 | <0.001 | 468 |
| Ambulatory / self-care difficulty prevalence | ~0.08–0.12 | not significant / weak | 468 |
| Disability population share of state | −0.40 | <0.001 | 721 |

**What stands out:**
- **Education is the strongest lever by far.** The share of a state's disability population without a high school diploma is the single strongest predictor of a *lower* disability employment rate (r = −0.79); some-college attainment is the strongest positive predictor (r = 0.58). This dwarfs every other variable we tested.
- **Disability-type prevalence correlates positively with employment rate**, which is counterintuitive on its face — states with more people reporting cognitive or hearing difficulties don't have *lower* disability employment rates, they have somewhat higher ones. We read this as a state-composition effect (likely tied to which states have stronger reporting, services, or labor markets overall) rather than a causal claim that a given disability type helps employment — it's a pattern worth flagging to the client, not a driver to act on directly.
- **Bigger disability populations, modestly lower employment rates.** States where people with disabilities make up a larger share of the population tend to have slightly lower disability employment rates (r = −0.40). Useful as a targeting signal, not a causal one.
- The national CPS series (818 series, 2008–2024) lets the dashboard track disability labor-force participation and unemployment trends over time, independent of any state comparison.

---

## Recommendation

### Where to expand first

We turned the education/employment-rate insight above into a concrete shortlist: using the 2024 state-level ACS estimates, we scored all 50 states (DC and Puerto Rico excluded — different economic structure) on a composite of employment rate, some-college/associate-degree share (strongest positive driver, r = +0.58), less-than-high-school share (strongest negative driver, r = −0.79, inverted), and market size (log of the employed disability population).

**Tier 1 — strong fit *and* real scale** (best first-wave candidates):

| State | Disability employment rate | Some-college share | Employed disability population |
|---|---|---|---|
| Colorado | 36.7% | 32.5% | ~243,000 |
| Washington | 31.9% | 34.4% | ~324,000 |
| Minnesota | 33.5% | 31.7% | ~217,000 |
| Oregon | 30.4% | 35.6% | ~193,000 |
| Utah | 38.9% (highest in the U.S.) | 35.3% | ~134,000 |
| Kansas | 33.1% | 33.6% | ~122,000 |

**Tier 2 — strongest fit, smaller markets** (good pilot/partnership footholds, not a first HQ market): South Dakota, Nebraska, Idaho, Alaska, North Dakota, and Wyoming all score in the top 8 nationally on the same composite, but each has fewer than 100,000 employed disability-population individuals — better suited to a targeted employer pilot than a lead market.

**Lower priority for a first wave, despite size:** California (~4.7M disability population), New York (~2.7M), and New Jersey (~1.0M) are the largest potential markets in the dataset but currently combine the lowest disability employment rates (27%, 26%, 29%) with the weakest education profiles we measured (highest less-than-high-school shares). We'd treat these as long-term markets that need deeper local workforce-program partnerships before a direct push, not markets to avoid.

This ranking is a data-driven starting point built from public ACS variables only — it should be paired with each state's disability-employment-service infrastructure and Enabled Talent's existing employer relationships before finalizing a market list. The full state-by-state table is reproducible from `output/analysis/education_vs_employment.csv` and `talent_pool_vs_employment.csv` in the pipeline repo, or queryable directly in BigQuery.

- **Prioritize by education infrastructure, not just population size.** Educational attainment — specifically some-college/associate-degree access and reducing the less-than-high-school share — is the strongest measurable lever tied to disability employment outcomes. States or regions with existing vocational and community-college pathways for people with disabilities are a stronger expansion signal than raw disability population count alone.
- **Treat the disability-type correlations as descriptive, not directional.** They're useful for understanding what a state's disability population looks like, but shouldn't be read as "hire more people with X disability type raises employment" — pair them with local labor-market and program context before using them in an expansion decision.
- **Assign one technical owner post-handoff.** ACS refreshes annually (after the new 1-year release), CPS can refresh monthly as new periods publish. The one step that can't be automated away is a human reviewing the validation report and confirming dashboard labels after each load — we recommend the client name one owner for that.
- **The pipeline is modular by design.** QCEW industry data was evaluated and deliberately excluded (disability-specific breakdowns already come from ACS and CPS occupation/industry detail; QCEW would have been redundant general-employment data) but is fully recoverable from the commit history if Enabled Talent later wants a broader industry-employment baseline alongside the disability-specific numbers.

---

*Full technical documentation — architecture, data dictionary, and a step-by-step non-technical tutorial for refreshing the data — lives in the [pipeline repo](https://github.com/dat-c-le/enabled-talent-etl-pipeline).*
