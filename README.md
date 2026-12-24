# ASX 50 climate disclosure before and after mandatory reporting under AASB S2

## Status at 24 December 2026

This repository is between two versions of the study, and the files do not yet agree with each other.

- `codebook.md` is at version 3.0, a draft awaiting approval. It scores fourteen items drawn from AASB S2 in two periods per company, and records one descriptive indicator for transition plans. No report has been scored under it.
- `analysis.py`, `asx50_coding_workbook_v2_2_auditable.xlsx`, `results/` and `figures/` still implement codebook version 2.0, which scored one year of reports against the eleven TCFD recommended disclosures.
- Every number in this README sits under the heading "Results under codebook version 2.0" and predates version 3.0. Those numbers describe FY2025 reports on a 22-point TCFD scale. They are not results of the before-and-after study and they will be replaced after rescoring.

## Overview

This project evaluates the quality of climate-related disclosures by forty-four ASX 50 companies before and after climate reporting became mandatory in Australia. Each company is assessed in two consecutive financial years against fourteen disclosure items drawn from AASB S2 *Climate-related Disclosures*, using a transparent 0–2 coding scheme. A crosswalk in the codebook maps every item to one of the eleven recommended disclosures of the Task Force on Climate-related Financial Disclosures (TCFD), so results can be compared with earlier TCFD-based studies.

The project is designed as a lightweight, auditable research workflow. The qualitative coding remains a human judgement guided by `codebook.md`, while the Python analysis, statistical tables and figures are reproduced from an audited workbook.

## Research questions

The questions below are proposed for the before-and-after design and are not yet final.

1. **Level:** What was the level and distribution of disclosure scores in the last voluntary period and in the first mandatory period?
2. **Change:** How did scores change between the two periods, in total and for each of the fourteen items?
3. **Concentration:** Which items account for the largest remaining score gaps in the first mandatory period?
4. **Company characteristics:** Is the change in score associated with company size or climate-exposure type?

## Sample and reporting periods

- **Sample:** 44 of the 50 ASX 50 constituents identified from the included holdings data, dated 14 August 2026. Six constituents are screened out because they have no first mandatory period to compare.
- **Periods:** two per company. The first mandatory period is the first financial year beginning on or after 1 January 2025, which is when AASB S2 and the first reporting group under the Corporations Act 2001 (Cth) begin. The pre-mandate period is the financial year immediately before it.
- **Unit of analysis:** one company × one period × one disclosure item.

A company's first mandatory period depends on its balance date. For the five companies with a 31 December balance date (QBE, RIO, SCG, STO, WDS), the year ended 31 December 2025 is the first mandatory period and the year ended 31 December 2024 is the pre-mandate period. For companies with March, June, July and September balance dates, the financial year ending in 2025 is the pre-mandate period and the financial year ending in 2026 is the first mandatory period. Section 3 of `codebook.md` gives the full table.

**Screening.** Five constituents are incorporated outside Australia (JHX, LNW, NEM, RMD, XRO) and are not required to prepare a sustainability report under the Act. GPT is not in the first reporting group. Its 2025 climate statement describes itself as voluntary and says that GPT is deemed a registered scheme and expects to report against AASB S2 from 2027 onwards. None of the six has a mandatory period to compare with a voluntary one, so all six are left out. The first-group status of the remaining companies is confirmed from each company's own report as the reports are located.

**Source material.** In the first mandatory period the source is the statutory sustainability report, which consists of the climate statements, the notes to them and the directors' declaration, together with any report it cross-references. The statutory report may sit inside the annual report or be a standalone document. In the pre-mandate period the source is the annual report and any standalone sustainability, ESG or climate report.

The holdings source and processed company list are included in:

- `holdings-daily-au-en-sfy.xlsx`
- `companies_from_holdings.csv`

## Scoring method

Each item is scored from 0 to 2:

- **0:** Nothing is disclosed.
- **1:** The disclosure is present but one or more of the elements listed for the item is missing.
- **2:** Every element listed for the item is present.

The fourteen scored items and the transition plan indicator are listed below. Each element in the codebook cites the AASB S2 paragraph it comes from.

| Item | Short name | AASB S2 paragraphs | TCFD recommended disclosure |
|---|---|---|---|
| G_a | Governance body oversight | 6(a) | Governance (a) |
| G_b | Management's role | 6(b) | Governance (b) |
| S_a | Risks, opportunities and time horizons | 10 | Strategy (a) |
| S_b1 | Effects on business model, value chain, strategy and decision-making | 13, 14(a)(i)–(iii), 14(b) | Strategy (b) |
| S_b2 | Effects on financial position, financial performance and cash flows | 15–21 | Strategy (b) |
| S_tp | Transition plan (descriptive indicator, not in the total) | 14(a)(iv)–(v) | Strategy (b) |
| S_c | Climate resilience | 22, with Corporations Act s 296D(2B) | Strategy (c) |
| R_a | Identifying, assessing and prioritising risks | 25(a)(i)–(iv) | Risk Management (a) |
| R_b | Monitoring risks, process changes, and opportunities | 25(a)(v)–(vi), 25(b) | Risk Management (b) |
| R_c | Integration into overall risk management | 25(c) | Risk Management (c) |
| M_a | Cross-industry metrics other than emissions | 29(b)–(g) | Metrics and Targets (a) |
| M_b | Scope 1, 2 and 3 emissions | 29(a) | Metrics and Targets (b) |
| M_fe | Financed emissions | 29(a)(vi)(2), B58–B63 | Metrics and Targets (b) |
| M_c | Targets and performance | 33–36 | Metrics and Targets (c) |
| M_cc | Planned use of carbon credits | 36(e) | Metrics and Targets (c) |

M_fe applies only to companies with asset management, commercial banking or insurance activities, and M_cc applies only to companies with a net emissions target. A company's total is therefore the points it earned as a percentage of the points available to it.

S_tp is recorded and not scored. AASB S2 asks for information about any transition plan an entity has and does not require an entity to have one, so the codebook records whether a plan is disclosed, stated as absent or not mentioned, and how specific a disclosed plan is. The indicator is reported separately from the total.

The complete item-level decision rules and exclusions are documented in `codebook.md`. A score records whether the listed elements are present in the disclosure. It is not a finding on whether a company complied with AASB S2.

## Work remaining

1. Approve codebook version 3.0, including the judgement calls listed in the pull request that introduced it.
2. Locate the reports that are not yet in the corpus. These are the reports for the year ended 31 December 2024 for the five December balance dates, and the reports for the first mandatory period for every other company.
3. Calibrate version 3.0 on ten companies in both periods, as section 10 of the codebook describes.
4. Score all forty-four companies in both periods and record document, page, note and elements present for every score in a new workbook.
5. Update `analysis.py` for fourteen items, the transition plan indicator, percentage totals and a paired comparison of the two periods.
6. Replace `results/`, `figures/` and the results section of this README.

## Results under codebook version 2.0 (FY2025 reports, TCFD items, superseded)

Everything in this section was produced under codebook version 2.0. It covers one reporting year, FY2025, eleven TCFD recommended disclosures and a maximum of 22 points. It covers all fifty constituents, including the six that the current design screens out. For five December balance dates FY2025 was already a mandatory year, and for the other companies it was a voluntary year, so the section mixes the two regimes. The comparison below of six companies "classified as subject to AASB S2" counts GPT among them, and GPT's 2025 statement was voluntary. Item codes in this section follow version 2.0. S_b and R_b in particular do not mean what S_b1, S_b2 and R_b mean in version 3.0. The text below is kept as it was written.

### Key findings

- The mean disclosure score was **16.40 out of 22**, equivalent to **74.5%** of the maximum available score.
- The median was **17.50**, the observed range was **5–22**, and four companies received the maximum score.
- Disclosure quality was moderately positively associated with company size (**Spearman ρ = 0.516, p < 0.001**).
- The size association remained evident when size was modelled as continuous log10 index weight and when companies were divided into size tertiles.
- After controlling for size, the Transition and Physical climate-exposure groups scored higher than the heterogeneous Reference group in both model specifications. Evidence for the Indirect group was less conclusive.
- The largest aggregate disclosure gaps occurred in **M_a, S_c, G_b and R_b**.
- Cronbach's alpha was **0.861**, indicating relatively high internal consistency, although the items are ordinal and cover multiple TCFD dimensions.

### Results

#### Q1 — Overall level and distribution

The mean total score was 16.40 and the median was 17.50. The median exceeded the mean, and the distribution was negatively skewed, indicating that most companies were concentrated toward the higher end of the scale while a smaller group of low-scoring companies reduced the mean.

The Shapiro–Wilk test rejected normality (p = 0.007). Non-parametric statistics are therefore emphasised where appropriate.

#### Q2 — Coverage across the TCFD framework

Mean item scores ranged from 1.14 to 1.68:

| Item | Mean score | Companies scoring 2 |
|---|---:|---:|
| M_c | 1.68 | 38 |
| R_c | 1.64 | 32 |
| G_a | 1.62 | 31 |
| S_b | 1.62 | 33 |
| R_a | 1.56 | 30 |
| S_a | 1.52 | 26 |
| M_b | 1.46 | 24 |
| G_b | 1.40 | 20 |
| R_b | 1.40 | 22 |
| S_c | 1.36 | 25 |
| M_a | 1.14 | 15 |

The Friedman test indicated that item-level scores were not evenly distributed across the framework (χ² = 51.5, p < 0.001). Metrics & Targets had the lowest mean pillar score, while Risk Management had the highest, although the differences between pillar means were modest.

#### Q3 — Company size and climate exposure

Company size was the most consistent correlate of disclosure quality:

- Spearman correlation between index weight and total score: ρ = 0.516, p < 0.001.
- Pearson correlation between log10 index weight and total score: r = 0.470, p < 0.001.
- Continuous-size OLS coefficient: 4.299 total-score points per tenfold increase in index weight, p = 0.004.
- Size-tertile robustness check: large companies scored 3.395 points above small companies, p = 0.013.

The OLS coefficients are unstandardised and are expressed in total disclosure-score points out of 22. They are not correlation coefficients and are not restricted to the interval −1 to 1.

After controlling for company size in the continuous-size model:

| Climate-exposure group | Difference from Reference | p-value |
|---|---:|---:|
| Transition | +2.721 points | 0.035 |
| Physical | +3.338 points | 0.034 |
| Indirect | +2.001 points | 0.199 |

The size-tertile robustness model produced the same general pattern: the Transition and Physical coefficients remained positive with p < 0.05, while the Indirect coefficient remained less conclusive.

These climate-exposure categories are researcher-defined analytical groups and are not equivalent to GICS sectors. The project therefore does not establish that industry is unrelated to disclosure quality.

Additional descriptive comparisons show:

- Companies using standalone reports had a mean score of 16.67, compared with 16.00 for companies integrating disclosure into the annual report.
- The six companies classified as subject to AASB S2 had a mean score of 20.00, compared with 15.91 for the remaining companies. This small-group comparison does not isolate a regulatory effect.
- Domicile comparisons are not interpreted because almost all companies were Australian and the foreign-domicile groups were very small.

#### Q4 — Concentration of disclosure score gaps

Q4 calculates score points lost relative to every company receiving the maximum score of 2 on each item. It does not attempt to parse standardised `Missing:` phrases from the natural-language evidence notes.

| Item | Mean score | Companies below 2 | Points lost |
|---|---:|---:|---:|
| M_a | 1.14 | 35 | 43 |
| S_c | 1.36 | 25 | 32 |
| G_b | 1.40 | 30 | 30 |
| R_b | 1.40 | 28 | 30 |
| M_b | 1.46 | 26 | 27 |
| S_a | 1.52 | 24 | 24 |
| R_a | 1.56 | 20 | 22 |
| G_a | 1.62 | 19 | 19 |
| S_b | 1.62 | 17 | 19 |
| R_c | 1.64 | 18 | 18 |
| M_c | 1.68 | 12 | 16 |

The largest gap occurred in M_a, followed by S_c. This indicates that the most common weaknesses concerned climate-related metrics and scenario analysis. G_b and R_b also represented substantial gaps, including management responsibility and explicit links between identified risks and management responses.

### Interpretation

Company size was the most stable correlate of climate-disclosure quality. Larger companies may have greater reporting capacity and may face stronger regulatory, investor and public scrutiny. However, the cross-sectional design does not establish that company size causes better disclosure.

Climate-exposure type also contained information beyond company size. Transition- and physical-risk-exposed companies recorded higher adjusted scores than the heterogeneous Reference group. Because the exposure categories are not equivalent to industry sectors, the analysis cannot determine whether GICS industry has an independent effect.

The findings also show that disclosure weaknesses were concentrated in particular parts of the TCFD framework rather than evenly distributed. Many companies mentioned climate change, but fewer provided sufficiently specific metrics, scenario analysis or explicit risk-response linkages to obtain the maximum score under the codebook.

### Conclusion

ASX 50 companies generally provided relatively mature FY2025 climate-related disclosures, but quality varied substantially across companies and recommended disclosure items.

Company size was the most consistent correlate of disclosure quality. The positive association was observed in bivariate correlation analysis and remained evident under two alternative regression specifications: continuous log10 index weight and size tertiles.

Climate-exposure type was also partially associated with disclosure quality. Transition- and physical-risk-exposed companies scored higher than the Reference group after controlling for size, whereas evidence for the Indirect group was less conclusive. The analysis does not directly test industry effects.

The most important remaining disclosure gaps concerned climate-related metrics, scenario analysis, management responsibility and explicit connections between identified risks and management responses. All findings are descriptive and exploratory and should not be interpreted as causal effects.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── analysis.py
├── codebook.md
├── asx50_coding_workbook_v2_2_auditable.xlsx
├── holdings-daily-au-en-sfy.xlsx
├── companies_from_holdings.csv
├── results/
└── figures/
```

`codebook.md` is at version 3.0. The workbook, `analysis.py`, `results/` and `figures/` are at version 2.0 until rescoring is complete. The workbook `Sources` sheet records the score, document, page and company-specific evidence note for each of the 550 version 2.0 coding decisions.

The local `ASX50_annual_report/` directory contains the underlying reports but is excluded from Git because the verified corpus is approximately 915 MB and consists largely of third-party copyrighted documents. The `Sources` sheet in the coding workbook records the document and page for every coding decision, so each score can be traced back to the original report.

## Reproducing the version 2.0 analysis

The steps below reproduce the version 2.0 tables and figures from the version 2.2 workbook. They do not produce results for the before-and-after design.

Python 3.11 or later is recommended.

### 1. Create a virtual environment

macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Run the analysis

```bash
python analysis.py
```

The default input is:

```text
asx50_coding_workbook_v2_2_auditable.xlsx
```

A different workbook can be supplied explicitly:

```bash
python analysis.py another_workbook.xlsx
```

The script validates that:

- exactly 50 companies are present;
- all item scores are 0, 1 or 2;
- all companies are assigned to an exposure group;
- all 550 company-item source records are present;
- the `Scores` and `Sources` sheets contain matching scores;
- every source record contains a document, page and evidence note.

It then writes reproducible CSV tables to `results/` and publication-ready PDF and PNG figures to `figures/`.

## Reproducibility boundary

The statistical analysis and figures are reproducible from the audited workbook. The original coding cannot be recreated deterministically by Python because the scores depend on document interpretation under the codebook.

Auditability is instead provided through three linked components:

1. `codebook.md` defines the scoring rules and exclusions.
2. The workbook `Sources` sheet records document-level and page-level evidence for every score.
3. `analysis.py` verifies the coding structure and reproduces all statistical outputs.

The strongest future extension would be a second independent coder and an inter-rater reliability statistic such as weighted Cohen's kappa.

## Limitations

Section 11 of `codebook.md` sets out the limitations of the before-and-after design. The limitations below were written for the version 2.0 results.

- The analysis covers one reporting year and 50 companies.
- The design is cross-sectional and does not support causal inference.
- Index weight is a proxy for float-adjusted market capitalisation, not a complete measure of company size.
- Climate-exposure groups are researcher-defined and contain judgement.
- The Physical group contains only eight companies, limiting statistical power.
- GICS industry effects are not directly estimated because several sectors contain very small numbers of companies.
- Cronbach's alpha measures internal consistency, not coding validity or inter-rater agreement.
- The scores are based on public disclosure quality and do not measure companies' actual climate performance.
