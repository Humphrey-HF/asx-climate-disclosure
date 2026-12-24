# Codebook

Scoring rules for fourteen disclosure items drawn from AASB S2 *Climate-related Disclosures* (AASB, 2024), and one descriptive indicator for transition plans, with a crosswalk to the eleven TCFD recommended disclosures (TCFD, 2017).

**Version 3.0. Draft for approval, not yet applied to any report.** Version 2.0 scored one year of reports against the TCFD recommended disclosures. Version 3.0 scores two periods per company against AASB S2, so that the last voluntary period can be compared with the first mandatory period on one instrument. The revision log at the end records every change. Version 2.0 scores stay in `asx50_coding_workbook_v2_2_auditable.xlsx` and are not overwritten.

The rule I work under: criteria are fixed before coding starts and do not change mid-pass. If they turn out to be unworkable, I change them, log it, and rescore everything already done. That is what happened between versions 1.0 and 2.0. Version 3.0 is a different kind of change. The research question moved from a one-year description to a comparison before and after the mandate, and the instrument moved with it.

## 1. The fourteen items and one indicator

AASB S2 has four parts, and they are the four TCFD pillars: governance, strategy, risk management, and metrics and targets. The fourteen scored items sit beneath them. Twelve apply to every company. Two apply only where the requirement itself is conditional. The transition plan is recorded as a descriptive indicator and does not enter a company's total.

| Item | Short name | AASB S2 paragraphs | TCFD recommended disclosure | Version 2.0 item | Applies to |
|---|---|---|---|---|---|
| G_a | Governance body oversight | 6(a)(i)–(v) | Governance (a) | G_a | All |
| G_b | Management's role | 6(b)(i)–(ii) | Governance (b) | G_b | All |
| S_a | Risks, opportunities and time horizons | 10(a)–(d) | Strategy (a) | S_a | All |
| S_b1 | Effects on business model, value chain, strategy and decision-making | 13(a)–(b), 14(a)(i)–(iii), 14(b) | Strategy (b) | S_b, elements 1 and 3, and R_b, element 2 | All |
| S_b2 | Effects on financial position, financial performance and cash flows | 15–21 | Strategy (b) | S_b, elements 2 and 3 | All |
| S_tp | Transition plan, descriptive indicator, not in the total | 14(a)(iv)–(v) | Strategy (b) | None | All |
| S_c | Climate resilience | 22, with Corporations Act s 296D(2B) | Strategy (c) | S_c | All |
| R_a | Identifying, assessing and prioritising risks | 25(a)(i)–(iv) | Risk Management (a) | R_a | All |
| R_b | Monitoring risks, process changes, and opportunities | 25(a)(v)–(vi), 25(b) | Risk Management (b) | R_b, redefined | All |
| R_c | Integration into overall risk management | 25(c) | Risk Management (c) | R_c | All |
| M_a | Cross-industry metrics other than emissions | 29(b)–(g) | Metrics and Targets (a) | M_a | All |
| M_b | Scope 1, 2 and 3 emissions | 29(a)(i)–(v), 29(a)(vi)(1) | Metrics and Targets (b) | M_b | All |
| M_fe | Financed emissions | 29(a)(vi)(2), B58–B63 | Metrics and Targets (b) | None | Companies with asset management, commercial banking or insurance activities |
| M_c | Targets and performance | 33–35, 36(a)–(d) | Metrics and Targets (c) | M_c | All |
| M_cc | Planned use of carbon credits | 36(e)(i)–(iii), B70–B71 | Metrics and Targets (c) | None | Companies with a net emissions target |

**Why AASB S2.** The Corporations Act 2001 (Cth) requires an entity that reports under Chapter 2M and meets a threshold in s 292A to prepare a sustainability report (ASIC, 2025, RG 280.1), and AASB S2 sets the content of that report. AASB S2 applies to annual reporting periods beginning on or after 1 January 2025 (AASB, 2024, para. AusC1.1). The study asks how disclosure changed when the requirement began, so both periods are scored against what the requirement asks for.

**Why the TCFD column stays.** Earlier disclosure indices, including version 2.0 of this one, are built on the eleven TCFD recommended disclosures. The crosswalk lets a version 3.0 result be regrouped under those eleven headings and set beside earlier work. The pairing follows the IFRS Foundation's comparison of IFRS S2 with the TCFD recommendations (IFRS Foundation, 2023). That comparison was written for IFRS S2. AASB S2 keeps the IFRS S2 paragraph numbers, marks paragraphs 12, 23, 28(b), 32 and 37 as deleted, and adds paragraphs with an Aus prefix, so the pairing carries over.

**Which text the paragraph numbers refer to.** Paragraph numbers are those of AASB S2 as made in September 2024. The December 2025 compilation incorporates AASB S2025-1, which applies to annual periods beginning on or after 1 January 2027, with earlier application permitted (AASB, 2025, paras. C1A–C1B). Reports in this study fall under the September 2024 text unless a company states that it applied the amendments early. The amendments that touch a scored item are those to paragraphs 29(a)(ii) and 29(a)(vi)(2) and to the financed emissions guidance, where B62A and B63A were added and AusB63.1 was deleted. I record early application in the evidence note where a company reports it.

**Why items and not pillars.** Pillar-level scoring would be too coarse. Forty-four companies across four pillars gives too few possible totals to compare anything, and no way to check whether items meant to measure the same thing behave alike. Clarkson et al. (2008) built their index directly on the GRI guidelines on the same reasoning: an index anchored to a published framework measures better than one invented for the occasion.

## 2. The scale

| Score | Meaning |
|---|---|
| 0 | Nothing disclosed, or a cross-reference leading nowhere. |
| 1 | Disclosed in general terms. Says it does something without saying what, who, when, or how much. |
| 2 | Every element listed for that item is present. |

Ties go to the lower score. Consistent harshness is a bias I can name and discuss; inconsistency is not fixable.

**Why not binary.** A yes-or-no index counts topics addressed, not disclosure quality. Clarkson et al. (2008) separate "hard" items, which can be verified and which a poor performer cannot cheaply fake, from "soft" ones, which are unverifiable claims any company can make for free. Binary scoring gives both the same mark, so a company could tick every box without saying anything checkable.

**Why specificity.** Wiseman (1982) scored environmental disclosures on whether companies gave numbers or only words. I use the same logic with one adjustment: several items ask about governance and internal process, which do not come with numbers. So the test is verifiability rather than quantification. Can the reader check it, argue with it, or compare it against another company.

**Why only three points.** More gradations mean more of my judgement in the data (Beattie et al., 2004). One coder, no second opinion: a coarse scale with clear edges beats a fine one with fuzzy edges.

**Elements are conjunctive.** Each item below lists the elements a disclosure must contain to score 2, and all of them must be present. Missing one gives a 1. Where an item lists disqualifiers, a disqualifying pattern caps the score at 1 regardless of what else appears. Version 1.0 awarded a 2 for a named body or process plus *any one* supporting detail. Against the ASX 50 that separated nothing: three items scored 2 for all fifty companies, and thirty-eight of fifty sat within a point of the maximum.

**Where the elements come from.** In version 3.0 each element is a sub-paragraph of AASB S2, and the paragraph number follows the element in brackets. Version 2.0 took its elements from the TCFD guidance. Where a threshold is mine and not the standard's, the item says so. The main cases are the 2035 date for an interim target in M_c, the three-step rule for amounts in S_b2, and the evidence check in R_c. Taking the elements from the standard's own paragraphs is what keeps the criteria from being a standard I invented after seeing the data.

**Elements are recorded one by one.** The evidence record for every score lists the elements that were present, by number. The item score follows from that list by rule. The list also gives a second measure, the share of elements present, which separates companies inside the wide band that scores 1.

**Conditional items and the total.** M_fe and M_cc are scored only for the companies they apply to and are left blank for the rest. A company's total is the points it earned as a percentage of the points available to it, which is twice the number of scored items that apply. S_tp is not a scored item and is outside the total. Totals under version 3.0 are therefore percentages, not points out of 22.

**A score is not a compliance finding.** AASB S2 asks for information that is material, lets an entity omit some quantitative information on stated conditions, and gives relief in the first period. A score of 1 means that an element in this codebook was absent from the disclosure. It does not mean that the company failed to comply with AASB S2.

## 3. Sample and reporting periods

**Sampling frame.** The fifty constituents of the SPDR S&P/ASX 50 ETF (SFY), from the fund's daily holdings file dated 14 August 2026, less cash and SPI 200 futures. Ticker, name, shares, weight and GICS classification carry into `companies_from_holdings.csv` unchanged. I use the fund's holdings export rather than an index page because it is a dated primary document anyone can download and check.

**Screening.** The study compares a company's last voluntary period with its first mandatory period, so a company stays in the sample only if the Act required it to report in the first group, which covers financial years commencing from 1 January 2025 to 30 June 2026 (ASIC, 2025, RG 280.33 and Table 2). Two screens follow from that, and they remove six of the fifty.

- **Incorporated outside Australia: JHX, LNW, NEM, RMD, XRO.** The five are incorporated in Ireland, the United States and New Zealand. An entity incorporated in a foreign jurisdiction is not required to prepare a sustainability report under the Act (ASIC, 2025, RG 280.47). These companies have no mandatory period, so there is nothing to compare.
- **Not in the first reporting group: GPT.** GPT's *Climate and Nature Disclosure Statement 2025* describes itself as a voluntary statement and says that GPT is deemed a registered scheme and expects to report against AASB S2 from 2027 onwards (GPT Group, 2026, p. 3). The first reporting group excludes registered schemes (ASIC, 2025, RG 280.33 and Table 2). Neither the year ended 31 December 2024 nor the year ended 31 December 2025 was mandatory for GPT.

The sample is the remaining forty-four companies. Version 2.0 scored all fifty, and its workbook recorded GPT as a mandatory reporter for 2025, which was wrong.

A company's place in the first group is confirmed from its own report for the first mandatory period, which states the basis on which it was prepared. At 24 December 2026 that check has been made for seven companies. The 2025 reports of QBE, RIO, SCG and WDS and the 2026 reports of SGP, TCL and SIG each present a sustainability or climate report under AASB S2. The other thirty-seven are checked as each report is located. A company found not to be in the first group is removed under the same screen, and the removal is logged.

Index weight proxies company size. The index is float-adjusted market capitalisation weighted, so weight tracks float-adjusted rather than total market capitalisation, and companies with large founder or strategic stakes sit lower than their headline market capitalisation implies. WiseTech and Soul Patts are the clearest cases here.

Weights move daily with share prices, so the snapshot date is part of the method. It falls after the end of both periods for most companies, and about seven weeks before the end of the first mandatory period for the four September balance dates. That mismatch touches the size variable only, but it is reason enough to treat the size association as indicative.

**Two periods per company.** The study compares two consecutive financial years for each company.

- **First mandatory period.** The first financial year beginning on or after 1 January 2025.
- **Pre-mandate period.** The financial year immediately before it.

The Corporations Act brings entities into sustainability reporting in three groups. The first group reports for financial years commencing from 1 January 2025, and it covers an entity that meets at least two of three size tests, which are consolidated revenue of $500 million or more, consolidated gross assets of $1 billion or more, and 500 or more employees (s 292A; ASIC, 2025, RG 280.33 and Table 2). A company's first mandatory period therefore depends on its balance date, not on the label of the financial year.

| Balance date | Companies in the sample | Pre-mandate period ends | First mandatory period ends |
|---|---|---|---|
| 31 December | QBE, RIO, SCG, STO, WDS | 31 December 2024 | 31 December 2025 |
| 31 March | ALQ, MQG | 31 March 2025 | 31 March 2026 |
| 30 June | APA, ASX, BHP, BSL, BXB, CAR, CBA, COH, COL, CPU, CSL, EVN, FMG, GMG, IAG, LYC, MPL, NST, ORG, PLS, QAN, S32, SGP, SHL, SIG, SUN, TCL, TLC, TLS, WES, WOW, WTC | 30 June 2025 | 30 June 2026 |
| 31 July | SOL | 31 July 2025 | 31 July 2026 |
| 30 September | ALL, ANZ, NAB, WBC | 30 September 2025 | 30 September 2026 |

SIG is placed with the June balance dates. Its statutory financial year still ends on 31 January, but under ASIC relief it reports for a year ending 30 June. Its *Annual Report 2026* covers 1 July 2025 to 30 June 2026, carries its AASB S2 disclosures, and gives the year ended 30 June 2025 as the comparative (Sigma Healthcare, 2026). The version 2.2 workbook records SIG with a 31 January balance date.

The other balance dates are those recorded in the version 2.2 workbook. I confirm each one against the report for the first mandatory period before scoring it. A company that changed its balance date is placed by the rule above, not by the table.

Version 2.0 scored the most recent financial year ending on or before 31 December 2025 for every company. For the five December balance dates that year is the first mandatory period, and for the other companies in the sample it is the pre-mandate period. Those reports are rescored under version 3.0 in the period they belong to. The five December companies need a report for the year ended 31 December 2024 as well, and every other company needs a report for its first mandatory period. For SIG, both reports are located afresh under the rule above, for the years ended 30 June 2025 and 30 June 2026, and the report scored under version 2.0 is not reused unless it is the report for the year ended 30 June 2025.

## 4. General rules

**Which document, first mandatory period.** I score the sustainability report that the Act requires. It consists of the climate statements for the year, the notes to them, any further statements required by legislative instrument, and the directors' declaration (s 296A(1); ASIC, 2025, RG 280.3). ASIC describes it as the fourth report in the annual report, beside the financial report, the directors' report and the auditor's report, and an entity may prepare it as a standalone document (ASIC, 2025, RG 280.89, RG 280.93). AASB S2 permits information to be included by cross-reference to another report of the same entity (ASIC, 2025, RG 280.86). I follow each cross-reference and score what is there. A voluntary publication that the sustainability report does not cross-reference is not scored. `report_location` records where the content sat.

**Which document, pre-mandate period.** I read the annual report first, then any standalone sustainability, ESG or climate report. Where both exist I read both, take the higher score, and record both in the evidence record.

The two rules are not the same, and the difference runs against the mandatory period. A pre-mandate score draws on every climate document the company published. A mandatory-period score draws on the statutory report and what it cross-references. I say so wherever a change between the periods is reported.

**This period only.** Text repeated verbatim from last year counts. A pointer to last year's report that is not reproduced here does not.

**Length is not evidence.** Three paragraphs of general statements score what one paragraph of the same would (Beretta & Bozzolan, 2008).

**A framework index is not an element.** Many companies publish a content index mapping each TCFD or AASB S2 disclosure to a page. The index never earns a score. I follow it to the page and score what is there. An index pointing at a general assertion scores 1.

**Elements must be in the disclosure.** If the risk committee is named on page 40 of the governance section but the climate section never connects it to climate, the element is not satisfied. I score what a reader of the climate disclosure learns.

**Evidence as I go.** Document, page and a one-line reason in the evidence record while scoring, not reconstructed afterwards. Each record also carries the numbers of the elements that were present, in a field of its own, so anyone can see why a 1 is not a 2. Under version 2.0 the notes for R_b and S_b were prose with no parseable element field, and those two items dropped out of the element-level analysis. Version 3.0 keeps the element field for every item.

**Reliefs are recorded and not scored.** AASB S2 gives three reliefs in the first annual reporting period in which an entity applies it. The entity need not give comparative information (para. C3). It may keep a measurement method other than the Greenhouse Gas Protocol if it used that method in the period before (para. C4(a)). It need not disclose Scope 3 emissions, including financed emissions (para. C4(b)). Each relief a company states that it used is recorded in a field of its own. The score does not change: an element that is absent is absent, whatever the reason. The results for M_b and M_fe are reported with and without the Scope 3 and financed emissions elements for that reason. Version 3.0 has no element that asks for a prior-year comparative, because the first mandatory period is every company's first period under the standard.

**Consolidation.** I score at group level where a company reports on a consolidated basis.

## 5. Governance

### G_a Governance body oversight

| Score | Criteria |
|---|---|
| 0 | Nothing about board or committee involvement in climate. |
| 1 | Board involvement described, one or more element missing. |
| 2 | All five elements. |

1. **Named body and its mandate.** The specific board, committee or individual responsible for oversight of climate, and the document that gives it that responsibility: terms of reference, a charter, a mandate, a role description or a policy (6(a), 6(a)(i)).
2. **Skills.** How the body determines whether the skills and competencies to oversee the climate response are available or will be developed (6(a)(ii)). A board skills matrix that names climate, a board evaluation that covers it, or named training in the period satisfies this. A statement that the board has the right skills does not.
3. **How and how often informed.** A meeting count, a stated cadence, a number of times in the period (6(a)(iii)). Not "regularly" or "as required".
4. **Climate in decisions.** At least one climate matter the body took into account this period when overseeing strategy, a major transaction, or risk management (6(a)(iv)).
5. **Oversight of targets.** How the body oversees the setting of climate targets and monitors progress towards them (6(a)(v)). Where the company states that it has set no climate targets, this element does not apply and the item is scored on the other four.

*Basis:* AASB S2 paragraph 6(a). Paragraph 6(a)(iv) also asks whether the body considered trade-offs, and 6(a)(v) asks whether performance metrics are included in remuneration policies. Neither is required for the element. Remuneration is scored under M_a.

*Does not count:* a committee charter that lists ESG or sustainability without naming climate. A skills matrix counts towards element 2 only, and says nothing about what the board did.

### G_b Management's role

| Score | Criteria |
|---|---|
| 0 | Nothing about management responsibility for climate. |
| 1 | Responsibility described, one or more element missing. |
| 2 | All three elements. |

1. **Named role or committee.** A specific management-level position or management-level committee to which the role is delegated (6(b)(i)). Not "management" or "the sustainability team".
2. **Oversight of that role.** How oversight is exercised over the position or committee: the reporting line to the board or to a named board committee (6(b)(i)).
3. **Controls and procedures.** At least one control or procedure management uses to support oversight of climate, and how it is integrated with another internal function such as risk, finance or internal audit (6(b)(ii)).

*Basis:* AASB S2 paragraph 6(b).

*Does not count:* an organisation chart with no description. A named Chief Sustainability Officer with no reporting line and no described function. A list of responsibilities is not a control or a procedure.

## 6. Strategy

### S_a Risks, opportunities and time horizons

| Score | Criteria |
|---|---|
| 0 | No specific risks or opportunities identified. |
| 1 | Identified, one or more element missing. |
| 2 | All five elements. |

1. **Horizons in years.** Short, medium and long term each given a period (10(d)).
2. **Horizons tied to planning.** How those definitions are linked to the planning horizons the company uses for strategic decisions (10(d)).
3. **Specific risks, classified.** Named risks, each identified as physical or transition (10(a)–(b)). At least one of each kind, or a statement that one kind was assessed and none was identified. Physical risks name hazards and the assets, operations or regions exposed. "Extreme weather" and "regulatory change" are not specific.
4. **A specific opportunity.** At least one named opportunity (10(a)).
5. **Mapped to horizons.** Which risks and opportunities are expected to have their effects in which horizon (10(c)).

*Basis:* AASB S2 paragraph 10.

*Does not count:* a generic risk table with no time dimension. Considering climate "over the short, medium and long term" with no years attached, which scores 1.

### S_b1 Effects on business model, value chain, strategy and decision-making

| Score | Criteria |
|---|---|
| 0 | No description of effects or responses. |
| 1 | Effects or responses described, one or more element missing. |
| 2 | All four elements. |

1. **Named areas affected.** The parts of the business model and value chain affected now or expected to be affected: products and services, operations, supply chain, customers (13(a)).
2. **Concentration.** Where in the business model and value chain the risks and opportunities are concentrated: named geographical areas, facilities or types of assets (13(b)).
3. **A named risk linked to a named response.** One identified risk or opportunity paired with what the company has done or plans to do about it: a change to the business model or to resource allocation, a direct mitigation or adaptation effort, or an indirect one through customers or suppliers (14(a)(i)–(iii)). The disclosure has to make the connection.
4. **Resourcing.** How the company is resourcing, or plans to resource, the response: an amount, a named budget or programme, or a funding source (14(b)).

*Basis:* AASB S2 paragraphs 13 and 14. Version 2.0 scored the link between a risk and a response under R_b, following the TCFD risk management guidance. AASB S2 places it in the strategy requirements, and the IFRS Foundation's comparison notes the same placement (IFRS Foundation, 2023). Paragraph 14(c) asks for progress on plans disclosed in previous reporting periods under paragraph 14(a). A first report under the standard has no such plans, so 14(c) is not an element.

*Does not count:* a materiality matrix. Climate risks that "may affect" the business with no response named. A list of sustainability initiatives, emissions projects or community programmes not tied to an identified risk or opportunity. Every company in the sample publishes such a list.

### S_b2 Effects on financial position, financial performance and cash flows

| Score | Criteria |
|---|---|
| 0 | No description of financial effects, or a qualitative description that gives no amounts and no reason for their absence. |
| 1 | One or more element missing, and either at least one amount is given under element 1 or 3, or the company explains why it has not provided quantitative information (21(a)). |
| 2 | All three elements. |

1. **Current effects, quantified.** At least one amount or range for how a climate risk or opportunity affected financial position, financial performance or cash flows in the period, tied to a line item or a note in the financial statements (15(a), 16(a), 17). An impairment, a provision, a cost or a capital expenditure figure.
2. **Next-year carrying amounts.** The risks and opportunities that carry a significant risk of a material adjustment, within the next annual reporting period, to the carrying amounts of assets and liabilities, or a statement that there are none (16(b)).
3. **Anticipated effects, quantified.** At least one amount or range for an anticipated effect over a stated horizon: investment or disposal plans, planned sources of funding, or the expected change in financial performance or cash flows (15(b), 16(c)–(d), 17).

*Basis:* AASB S2 paragraphs 15 to 21. The requirement for amounts in elements 1 and 3 is stricter than the standard. An entity need not give quantitative information where the effects are not separately identifiable or the measurement uncertainty is too high (para. 19), and for anticipated effects where it lacks the skills, capabilities or resources (para. 20). It must then explain why, give qualitative information that identifies the line items, totals and subtotals affected, and give quantitative information on the combined effects unless that would not be useful (para. 21). The three scores follow that structure. A company that gives the amounts scores 2. A company that gives qualitative information and explains why it has not quantified scores 1, and a field of its own records which of paragraphs 19 and 20 it relied on. A company that gives qualitative information with no explanation scores 0, because it has neither the amounts nor the explanation the standard asks for in their place. The purpose is to show the gap between the three kinds of disclosure.

*Does not count:* climate "may affect" future results. A capital expenditure figure for sustainability with no climate risk or opportunity attached to it.

### S_tp Transition plan (descriptive indicator)

S_tp is recorded for every company in both periods. It is not scored on the 0 to 2 scale and does not enter the total. AASB S2 asks for information about any transition plan the entity has, and it does not require an entity to have one (14(a)(iv)). A score of 0 for a company with no plan would measure whether the company has a plan, not how well it discloses. The report also rarely shows whether a company has no plan or has one and does not disclose it, and one coder cannot settle that reliably.

Two things are recorded.

**Whether a plan is disclosed.** One of three values.

- **Disclosed.** The company states that it has a climate-related transition plan and sets it out in the report or in a cross-referenced document. AASB S2 defines a transition plan as an aspect of the entity's overall strategy that lays out its targets, actions or resources for its transition towards a lower-carbon economy.
- **Stated none.** The company states that it has no transition plan.
- **Silent.** The report says nothing either way.

**How specific the disclosed plan is.** For a company in the first category, each of three elements is recorded as present or absent, which gives a count from 0 to 3.

1. **Key assumptions.** The assumptions used in developing the plan: a carbon price path, a technology cost, a policy setting, a demand outlook (14(a)(iv)).
2. **Dependencies.** What the plan relies on that the company does not control: a technology reaching scale, grid decarbonisation, a supplier or customer action, a permit or policy (14(a)(iv)).
3. **Actions tied to targets.** How the company plans to achieve its climate targets, with named actions linked to a named target (14(a)(v)).

*Basis:* AASB S2 paragraphs 14(a)(iv) and 14(a)(v).

*Does not count as a disclosed plan:* a net zero commitment with no plan behind it. A decarbonisation roadmap graphic with no targets, actions or resources attached.

The indicator is reported on its own: the number of companies in each of the three categories in each period, and the distribution of the count among companies with a disclosed plan.

### S_c Climate resilience

| Score | Criteria |
|---|---|
| 0 | No scenario analysis done or mentioned. |
| 1 | Mentioned, one or more element missing. |
| 2 | All six elements. |

1. **Two scenarios at the statutory temperatures.** One scenario at 1.5°C above pre-industrial levels and one that well exceeds 2°C. This element comes from the Corporations Act and not from AASB S2 (s 296D(2B); Climate Change Act 2022 (Cth), s 3(a)). ASIC reads "well exceeds" as 2.5°C or higher (ASIC, 2025, RG 280.99), and I apply that reading. The temperature of the higher scenario is recorded.
2. **Named, with source.** Which scenarios were used and where they came from: NGFS, IEA, IPCC SSPs, or equivalent (22(b)(i)(1)).
3. **Scope and horizon.** The operations covered and the time horizons used (22(b)(i)(6)–(7)).
4. **Key assumptions.** At least one stated assumption for each scenario on climate policy, macroeconomic trends, national or regional variables, energy use and mix, or technology (22(b)(ii)).
5. **Differentiated implications.** What the assessment implies for strategy and business model, with results that differ between scenarios (22(a)(i)). One conclusion of resilience, identical across scenarios, does not satisfy this.
6. **Capacity to adjust.** The company's capacity to adjust or adapt its strategy and business model: the financial resources available, the ability to redeploy, repurpose, upgrade or decommission assets, or the effect of current and planned investment (22(a)(iii)).

*Basis:* AASB S2 paragraph 22. Paragraph 22(a)(ii), on significant areas of uncertainty, and paragraph 22(b)(iii), on the period in which the analysis was carried out, are not elements. AASB S2 lets an entity update the analysis in line with its strategic planning cycle (para. B18), so an analysis carried out in an earlier period counts when this period's report describes it.

AASB S2 gives no transitional relief for scenario analysis. Version 2.0 said that it did, and that was wrong. See the note on the three-year provisions at the end of section 8.

## 7. Risk Management

### R_a Identifying, assessing and prioritising risks

| Score | Criteria |
|---|---|
| 0 | No process described. |
| 1 | Process described, one or more element missing. |
| 2 | All four elements. |

1. **Inputs and parameters.** The data sources used and the scope of operations the process covers (25(a)(i)).
2. **Use of scenario analysis.** Whether and how scenario analysis informs the identification of risks (25(a)(ii)). A statement that it is not used satisfies this.
3. **How effects are assessed.** How the nature, likelihood and magnitude of effects are assessed: a likelihood and impact scale, a quantitative threshold, or other stated criteria applied to climate (25(a)(iii)).
4. **Prioritisation.** Whether and how climate risks are prioritised relative to other types of risk (25(a)(iv)).

*Basis:* AASB S2 paragraph 25(a)(i) to (iv).

*Does not count:* climate risks identified "through the enterprise risk management process", with no account of what that process does.

### R_b Monitoring risks, process changes, and opportunities

| Score | Criteria |
|---|---|
| 0 | Nothing about monitoring climate risks or about a process for opportunities. |
| 1 | Described, one or more element missing. |
| 2 | All three elements. |

1. **Monitoring.** How the company monitors climate risks: the register, indicator, review or report used, and who receives it or how often (25(a)(v)).
2. **Changes from the previous period.** Whether and how the processes changed compared with the previous reporting period (25(a)(vi)). A statement that they did not change satisfies this.
3. **Opportunities.** The process used to identify, assess, prioritise and monitor climate opportunities (25(b)).

*Basis:* AASB S2 paragraphs 25(a)(v), 25(a)(vi) and 25(b). Version 2.0 asked how the company chooses between mitigating, transferring, accepting and controlling a risk, and for a named risk linked to a named response. The first comes from the TCFD guidance and has no counterpart in paragraph 25. The second is now element 3 of S_b1.

*Does not count:* a statement that climate risks are "monitored on an ongoing basis", with nothing about how.

### R_c Integration into overall risk management

| Score | Criteria |
|---|---|
| 0 | No mention of integration. |
| 1 | Integration claimed, one or more element missing. |
| 2 | All four elements. |

1. **Named framework.** The enterprise risk framework, policy or register climate sits within (25(c)).
2. **Shared machinery.** Same materiality thresholds, escalation paths or reporting channels as other risks, rather than a parallel process (25(c)).
3. **Evidence in the period.** Climate appears as a named principal or material risk in the company's own risk disclosure.
4. **Opportunities.** Whether and how the process for climate opportunities is part of, or informs, the overall risk management process (25(c)).

*Basis:* AASB S2 paragraph 25(c) asks for the extent to which, and how, the processes for climate risks and opportunities are integrated into and inform the overall risk management process. Elements 1, 2 and 4 answer how. Element 3 is my check on extent, carried over from version 2.0, and is not a sub-paragraph of the standard.

*Does not count:* a sentence saying climate risk is integrated into enterprise risk management, and nothing further.

## 8. Metrics and Targets

### M_a Cross-industry metrics other than emissions

| Score | Criteria |
|---|---|
| 0 | No metrics beyond greenhouse gas emissions. |
| 1 | Non-emissions metrics given, one or more element missing. |
| 2 | All five elements. |

1. **Assets or activities vulnerable to risk.** A figure for the assets or business activities vulnerable to transition risks, and a figure for those vulnerable to physical risks (29(b)–(c)).
2. **Assets or activities aligned with opportunities.** A figure for the assets or business activities aligned with climate opportunities (29(d)).
3. **Capital deployment.** The amount of capital expenditure, financing or investment deployed towards climate risks and opportunities (29(e)).
4. **Internal carbon price.** Whether and how a carbon price is applied in decision-making, and the price per tonne used (29(f)). A statement that no internal carbon price is used satisfies this.
5. **Remuneration.** Whether and how climate considerations are factored into executive remuneration, and the percentage of executive management remuneration recognised in the period that is linked to them (29(g)). A statement that remuneration is not linked to climate satisfies this.

*Basis:* AASB S2 paragraph 29(b) to (g). Paragraphs 29(b) to (d) ask for an amount and a percentage. I accept either as the figure and record which was given. Version 2.0 asked for two of the cross-industry categories, with a definition and a prior-year comparative. The standard asks for all of them, and paragraph C3 means a comparative cannot be expected in the first mandatory period.

Emissions are scored under M_b and not counted twice here.

### M_b Scope 1, 2 and 3 emissions

| Score | Criteria |
|---|---|
| 0 | No figures, or Scope 1 only. |
| 1 | Figures given, one or more element missing. |
| 2 | All four elements. |

1. **Scope 1 and Scope 2 with figures**, in tonnes of CO2 equivalent, with Scope 2 on a location-based basis (29(a)(i)(1)–(2), 29(a)(v)). A market-based figure may be given as well. It does not replace the location-based one.
2. **Scope 3 with a figure, and the categories included** (29(a)(i)(3), 29(a)(vi)(1)). AASB S2 asks which of the fifteen Greenhouse Gas Protocol categories are in the measure (para. B32). It does not ask for an amount per category. I record whether amounts by category were given.
3. **Measurement approach.** The method, inputs and assumptions used: the Greenhouse Gas Protocol or another method, the boundary, the source of emission factors (29(a)(ii)–(iii)).
4. **Group and other investees.** Scope 1 and Scope 2 split between the consolidated accounting group and other investees such as associates and joint ventures, or a boundary statement showing that all reported emissions belong to the consolidated group (29(a)(iv)).

*Basis:* AASB S2 paragraph 29(a). The standard requires the Greenhouse Gas Protocol unless a jurisdictional authority or an exchange requires a different method, in which case the entity may use that method (29(a)(ii), B24). A company that measures Australian emissions under the NGER methods on that basis satisfies element 3 when it says so.

An entity need not disclose Scope 3 in its first period under the standard (para. C4(b)). Element 2 is scored as absent when it is absent, the relief is recorded, and M_b is reported with and without element 2.

External assurance is noted in the evidence record but does not affect this score.

### M_fe Financed emissions

Applies to companies with asset management, commercial banking or insurance activities (29(a)(vi)(2)). I take these to be the four banks (ANZ, CBA, NAB, WBC), Macquarie (MQG) and the four insurers (IAG, QBE, SUN, MPL). ASX and SOL are also in the GICS Financials sector and are not on the list. A company outside the list is added if its own report says that paragraph 29(a)(vi)(2) applies to it. The item is left blank for every other company.

| Score | Criteria |
|---|---|
| 0 | No financed emissions figure. |
| 1 | A figure given, one or more element missing. |
| 2 | All four elements. |

1. **Absolute gross financed emissions, by scope.** Split into the Scope 1, Scope 2 and Scope 3 emissions of the investees or counterparties (B61(a), B62(a), B63(a)).
2. **Broken down and sized.** For commercial banking and insurance, financed emissions by industry and by asset class, with the gross exposure to each (B62(a)–(b), B63(a)–(b)). For asset management, the assets under management included in the measure (B61(b)). The September 2024 text names the six-digit GICS industry code for the industry breakdown. The classification used is recorded.
3. **Coverage.** The percentage of assets under management or of gross exposure included in the calculation, with exclusions explained (B61(c), B62(c), B63(c)).
4. **Methodology.** The method used to calculate financed emissions, including how emissions were allocated to the company's share (B61(d), B62(d), B63(d)).

*Basis:* AASB S2 paragraphs 29(a)(vi)(2) and B58 to B63. Financed emissions are part of Scope 3 and fall under the first-period relief in paragraph C4(b). The relief is recorded and the item is reported with and without the companies that used it.

### M_c Targets and performance

| Score | Criteria |
|---|---|
| 0 | No emissions or climate targets. |
| 1 | Targets given, one or more element missing. |
| 2 | All six elements. |

1. **An interim target, fully specified.** A target dated 2035 or earlier, with the metric used, the period it covers and the base period (33(a), 33(d)–(f)). A 2050 net zero aspiration alone does not satisfy this. The 2035 date is my threshold, carried over from version 2.0. The standard asks for any milestones and interim targets without naming a year.
2. **Scope and type.** Which emissions scopes the target covers, and whether it is absolute or intensity-based (33(g), 36(b)).
3. **Gross or net.** Whether the target is a gross or a net emissions target, with the associated gross target where it is net (36(c)).
4. **Third-party validation.** Whether the target and the method for setting it have been validated by a third party (34(a)). A statement that they have not satisfies this.
5. **International agreement.** How the latest international agreement on climate change, including jurisdictional commitments under it, informed the target (33(h)). The standard's definition names the Paris Agreement of December 2015.
6. **Quantified progress.** Performance against the interim target as a figure for this period, on a metric the report discloses (34(c), 35). "On track" without a number does not satisfy this.

*Basis:* AASB S2 paragraphs 33 to 36.

I record absolute versus intensity because an intensity target can be met while absolute emissions rise.

### M_cc Planned use of carbon credits

Applies to a company with any emissions target expressed as net, including net zero. The item is left blank for a company whose targets are all gross.

| Score | Criteria |
|---|---|
| 0 | A net target, and nothing about carbon credits. |
| 1 | Carbon credits addressed, one or more element missing. |
| 2 | All three elements. |

1. **Reliance.** The extent to which achieving the net target relies on carbon credits, as a quantity, a share of the target, or a statement that none will be used (36(e)(i)).
2. **Scheme.** Which third-party scheme will verify or certify the credits (36(e)(ii)).
3. **Type.** Whether the offset is nature-based or based on technological removal, and whether it is a reduction or a removal (36(e)(iii)).

*Basis:* AASB S2 paragraph 36(e) and paragraphs B70 and B71. The requirement covers planned use. Paragraph 36(e)(iv), on any other factors needed to judge the credibility and integrity of the credits, is open-ended and is not an element. A company that states it will use no carbon credits satisfies element 1, and elements 2 and 3 do not apply to it, so it scores 2.

*Does not count:* a report of credits already retired, with nothing about planned use.

### The three-year provisions

Version 2.0 said that scenario analysis and Scope 3 have transitional relief for the regime's first three years. AASB S2 has no such relief. Its transition paragraphs apply to the first annual reporting period only, and they cover comparative information, the measurement method and Scope 3 (paras. C3–C4). Nothing in Appendix C relieves an entity from scenario analysis.

The three-year period belongs to the Corporations Act, and it concerns liability and not disclosure. A statement about Scope 3 emissions, scenario analysis or a transition plan, made in a sustainability report to comply with a sustainability standard, is protected from legal action other than criminal proceedings and proceedings brought by ASIC, for financial years commencing from 1 January 2025 to 31 December 2027 (s 1707D; ASIC, 2025, RG 280.61–280.63). Statements about the future that relate to climate have the same protection for financial years commencing in 2025. In the same three years the directors declare that the entity has taken reasonable steps to ensure the report complies, where they will later declare that it does comply (ASIC, 2025, RG 280.58–280.59). None of this removes a disclosure requirement.

Low scores on M_b and M_fe in the first mandatory period are therefore read against the first-period relief in paragraph C4(b), not against a three-year phase-in. Low scores on S_c have no relief behind them.

## 9. Climate exposure grouping

Used in analysis only. It played no part in scoring any company. The counts are for the forty-four companies in the sample. Under version 2.0 the groups also held the six companies that section 3 screens out: JHX and NEM in Transition, GPT in Physical, and LNW, RMD and XRO in Baseline.

GICS sectors are not used directly: five of the eleven sectors here hold one or two companies each, and a mean from two companies moves entirely if either changes.

| Group | n | Definition |
|---|---|---|
| Transition | 14 | Revenue tied to emissions-intensive activity; exposed to carbon pricing, policy, technology substitution |
| Physical | 7 | Assets fixed in place, or supply chains exposed to weather |
| Indirect | 10 | Few own emissions; exposure through lending, underwriting, investment portfolios |
| Baseline | 13 | Residual: no concentrated climate exposure |

**Transition:** BHP, BSL, EVN, FMG, LYC, NST, PLS, RIO, S32, STO, WDS, ORG, APA, QAN.
**Physical:** SGP, GMG, SCG, TCL, COL, WOW, BXB.
**Indirect:** ANZ, CBA, NAB, WBC, ASX, MQG, SOL, IAG, QBE, SUN.
**Baseline:** TLS, CAR, WES, ALL, TLC, CSL, COH, SHL, SIG, MPL, ALQ, CPU, WTC.

The baseline group is a residual, not a benchmark and not a low-exposure sector. It holds software, biotechnology, medical devices, gaming, professional services, telecommunications and retail, and it is internally heterogeneous. Dummy coding requires one group to be omitted so the rest have something to be measured against; which one is omitted changes neither model fit nor predicted scores.

Four assignments are judgement calls, recorded so a reader can disagree with the decision rather than the whole grouping:

- **QAN to Transition.** Aviation is hard to abate and faces direct carbon pricing. It also carries physical exposure through airports and route disruption, so the other placement is defensible.
- **BXB, COL, WOW to Physical.** Timber supply for pallet pooling, cold chain and agricultural supply for the grocers. All three are less geographically fixed than a REIT, so this is the weaker end of the group.
- **SOL to Indirect.** GICS puts it in Financials and it is an investment holding company, though its holdings lean towards coal and resources.
- **MPL to Baseline.** Health insurance carries none of the property catastrophe exposure IAG, Suncorp and QBE underwrite.

Physical has seven members. Group means involving it are imprecise, and the coefficients move if two or three companies change groups. I say so wherever exposure results appear.

## 10. Calibration

Version 1.0 piloted on the first three companies, chosen from sectors with different climate exposure. Three was too few to reveal that the criteria did not discriminate; the ceiling effect only appeared once all fifty were coded and the distribution could be seen.

Version 2.0 calibrated against the observed range instead. I rescored the five highest and five lowest scorers under version 1.0 first. Had those ten failed to separate, the revision had failed and I would have come back to this file before rescoring the other forty.

They separated. Across all fifty, standard deviation rose from 2.41 to 4.07, companies at maximum fell from 23 to 4, and the range widened from 12–22 to 5–22. No company's score rose on any item under the stricter criteria, which is the check that the revision was applied as written.

Version 3.0 has not been applied to any report. Before the full pass I score ten companies in both periods, the five highest and five lowest totals under version 2.0. An item that shows no variance across those twenty reports sends me back to this file before the other thirty-four companies are scored. Version 3.0 scores are not expected to sit at or below version 2.0 scores item by item, because the elements changed and were not only tightened.

## 11. What this cannot tell you

**Disclosure, not performance.** A company reporting carefully on a bad emissions trajectory scores well. Wiseman (1982) found environmental disclosures incomplete and unrelated to what companies were actually doing, and the literature since has not settled it (Clarkson et al., 2008).

**One coder.** Content analysis carries the coder's judgement (Beattie et al., 2004). Criteria were fixed before each pass and every score points to a document and page, so a reader can check any judgement. There is no inter-rater statistic. The coder also knows which period a report belongs to.

**Criteria revised after seeing results.** Version 2.0 tightened thresholds after version 1.0 found no variance, which risks fitting the instrument to a wanted result. Version 3.0 changes the framework after the version 2.0 results were known. Against that: the elements come from the standard's own paragraphs rather than being chosen to produce spread, nothing is rescored before this file is final, and version 2.0 scores are published alongside.

**The instrument is the mandate.** The pre-mandate reports are scored against requirements that did not yet bind them. A rise in scores shows that disclosure moved towards what AASB S2 asks. It does not show that the reports became more useful to investors.

**No untreated comparison.** Every company in the sample entered the regime in the first group. The change between the two periods cannot be separated from whatever else changed between those years. The six companies screened out in section 3 are too few, and too different from the rest, to serve as a control.

**The documents differ between periods.** Section 4 describes the difference and its direction.

**Equal weights.** All items count the same. Weighting is possible but adds another layer of my judgement.

**Two periods.** Two points show a change, not a trend.

## Revision log

| Date | Item | Change | Reason |
|---|---|---|---|
| 2026-08-18 | All eleven | A score of 2 changed from a named body or process plus any one supporting detail, to a set of elements all of which must be present. | Version 1.0 did not discriminate. G_a, G_b and R_b scored 2 for all fifty, giving three items zero variance; mean total was 20.56 of 22 with 38 of 50 at 21 or above. |
| 2026-08-18 | All eleven | Required elements sourced item by item to the TCFD guidance for all sectors and topic guidance. | To keep the tightened criteria framework-anchored rather than author-defined. |
| 2026-08-18 | G_a | Frequency and a named matter decided in the period both required, alongside the named body. | The guidance asks for body, frequency, and what the board considers. Version 1.0 accepted any one. |
| 2026-08-18 | G_b | Reporting line and a described process both required, alongside the named role. | Same reason. |
| 2026-08-18 | S_a | Physical and transition risks both specific, and risks mapped to the defined horizons. | Defining horizons and not applying them tells the reader nothing. |
| 2026-08-18 | S_b | A specific consequence, figure or named decision, now required. | Version 1.0 made quantification sufficient but not required, so process description alone carried the item. |
| 2026-08-18 | S_c | Scope and horizon of the analysis, and findings differing between scenarios. | An analysis whose result does not vary by scenario has not been usefully reported. |
| 2026-08-18 | R_a | Explicit criteria for determining significance now required. | The guidance asks how relative significance is determined. Version 1.0 accepted any of who, how often, or what goes in. |
| 2026-08-18 | R_b | Decision logic and an explicit risk-to-response pairing both required. Initiative lists not tied to an identified risk disqualified. | Zero variance under version 1.0, because a sustainability initiative list satisfied the item and every company publishes one. |
| 2026-08-18 | R_c | Climate must appear as a named principal or material risk in the period. | To separate real integration from a claim of it. |
| 2026-08-18 | M_a | Two of the seven cross-industry categories, with definitions and comparatives. | Version 1.0 needed only one non-emissions metric with a definition and a comparative, which a single energy metric met. |
| 2026-08-18 | M_b | Basis of preparation and prior-year comparatives added. | Consistency over time and a stated basis of preparation are part of effective disclosure in the metrics guidance. |
| 2026-08-18 | M_c | Quantified progress and linkage to a disclosed metric now required. | Version 1.0 asked for progress but not a number, which "on track" met. |
| 2026-08-23 | Documentation only | Added section 3 (sample source, snapshot date, reporting year rule) and section 9 (exposure grouping and its four judgement calls). Fixed section numbering, which skipped 6. | These decisions were made and applied but lived only in the analysis code and README. A codebook that does not record them cannot be audited. No criterion changed, nothing rescored. |
| 2026-08-23 | R_b, S_b | Recorded in section 4 that these two items' evidence notes are prose rather than the structured present/missing format. | The general rule said every note records present and missing elements. That stopped being true for these two after the notes were rewritten. |
| 2026-12-24 | All | Version 3.0. Framework changed from the eleven TCFD recommended disclosures to fourteen scored items drawn from AASB S2 and one descriptive indicator. Every element re-sourced to an AASB S2 paragraph. TCFD crosswalk kept as a column in section 1. | The research question changed to a comparison of the last voluntary period with the first mandatory period. Both periods have to be scored against what the mandate asks for. |
| 2026-12-24 | Section 3 | One reporting year replaced by two periods per company, defined by the first financial year beginning on or after 1 January 2025. | Under a single year label, December balance dates are inside the regime and the others are outside it. The comparison has to be made in each company's own first mandatory period. |
| 2026-12-24 | Section 3 | Sample screened from fifty to forty-four. JHX, LNW, NEM, RMD and XRO removed as incorporated outside Australia. GPT removed as not in the first reporting group. SIG moved from a 31 January to a 30 June reporting year. Exposure group counts in section 9 updated. | A company outside the first reporting group has no mandatory period to compare. GPT's own 2025 statement says it is voluntary. SIG reports to 30 June under ASIC relief. |
| 2026-12-24 | Documentation only | References to `data/scores_v1.csv`, `sources.csv` and `companies.csv` removed. | None of those files is in the repository. They are named again when the version 3.0 files exist. |
| 2026-12-24 | Section 4 | Document rule split by period. The first mandatory period is scored from the statutory sustainability report and what it cross-references. | The statutory report is the document the mandate produces. |
| 2026-12-24 | Section 4 | Elements present recorded in a field of their own for every item. First-period reliefs recorded and not scored. | Version 2.0 lost R_b and S_b from the element-level analysis. The reliefs explain absent elements without changing what was disclosed. |
| 2026-12-24 | Section 2 | Totals changed from points out of 22 to a percentage of the points available to each company. | M_fe and M_cc do not apply to every company. |
| 2026-12-24 | G_a | Skills (6(a)(ii)) and oversight of targets (6(a)(v)) added. The named body now needs the document that gives it the mandate (6(a)(i)). A skills matrix that names climate now counts towards the skills element. | Each is a sub-paragraph of paragraph 6(a). Version 2.0 excluded the skills matrix, which paragraph 6(a)(ii) contradicts. |
| 2026-12-24 | G_b | "What it does" replaced by controls and procedures and their integration with other internal functions (6(b)(ii)). | Paragraph 6(b)(ii) asks for this specifically. |
| 2026-12-24 | S_a | Horizons tied to planning horizons added (10(d)). Risks must be classified as physical or transition (10(b)). A specific opportunity made an element of its own. | Sub-paragraphs of paragraph 10. |
| 2026-12-24 | S_b | Split into S_b1 and S_b2. | AASB S2 sets out effects on business model, value chain, strategy and decision-making (paras. 13–14) apart from effects on financial position, financial performance and cash flows (paras. 15–21). Under version 2.0 one figure or one decision earned a 2, so a company could score full marks with no financial effect disclosed. |
| 2026-12-24 | S_b1 | New. Named areas affected, concentration, a named risk linked to a named response, and resourcing. | Paragraphs 13 and 14. The link between a risk and a response moved here from R_b. |
| 2026-12-24 | S_b2 | New. Quantified current effects, next-year carrying amounts, quantified anticipated effects. A qualitative disclosure scores 1 when the company explains why it has not quantified, and 0 when it does not. | Paragraphs 15 to 21. Paragraphs 19 to 21 allow qualitative information only with an explanation, so the three scores separate amounts, explained absence and unexplained absence. |
| 2026-12-24 | S_tp | New, as a descriptive indicator outside the total. Records whether a transition plan is disclosed, stated as absent or not mentioned, and for a disclosed plan whether key assumptions, dependencies and actions tied to targets are present. | Paragraph 14(a)(iv) and (v). The standard does not require an entity to have a plan, so a 0 for a company without one would measure having a plan and not disclosure quality. |
| 2026-12-24 | S_c | The two-scenario element re-sourced from AASB S2 to the Corporations Act, s 296D(2B), with the higher scenario at 2.5°C or more. Key assumptions (22(b)(ii)) and capacity to adjust (22(a)(iii)) added. The sentence on three years of transitional relief removed. | AASB S2 does not specify scenario temperatures. The Act does. AASB S2 gives no transitional relief for scenario analysis. |
| 2026-12-24 | R_a | "Who and how often" removed. Use of scenario analysis (25(a)(ii)) and prioritisation against other risks (25(a)(iv)) added. | Paragraph 25(a) does not ask who or how often. It asks for the two added elements. |
| 2026-12-24 | R_b | Redefined as monitoring (25(a)(v)), changes from the previous period (25(a)(vi)) and the process for opportunities (25(b)). Decision logic removed. Risk-to-response pairing moved to S_b1. | The choice between mitigating, transferring, accepting and controlling comes from the TCFD guidance and is not in paragraph 25. AASB S2 places responses in paragraph 14. |
| 2026-12-24 | R_c | Integration of the process for opportunities added (25(c)). | Paragraph 25(c) covers risks and opportunities. |
| 2026-12-24 | M_a | Elements changed to the cross-industry categories in 29(b) to (g), all required. Definition and comparability elements removed. | The standard asks for every category. Paragraph C3 relieves comparatives in the first period. |
| 2026-12-24 | M_b | Scope 2 must be location-based (29(a)(v)). Scope 3 needs the categories included, not amounts by category (29(a)(vi)(1), B32). Split between the group and other investees added (29(a)(iv)). Prior-year comparatives removed. The sentence on three years of Scope 3 relief corrected to first-period relief (C4(b)). | Paragraph 29(a) and Appendix C. Version 2.0 misstated the length of the Scope 3 relief. |
| 2026-12-24 | M_fe | New, for companies with asset management, commercial banking or insurance activities. | Paragraphs 29(a)(vi)(2) and B58 to B63. |
| 2026-12-24 | M_c | Gross or net (36(c)), third-party validation (34(a)) and the international agreement (33(h)) added. Linkage to a disclosed metric folded into quantified progress. | Paragraphs 33 to 36. |
| 2026-12-24 | M_cc | New, for companies with a net emissions target. | Paragraph 36(e). |

## References

Australian Accounting Standards Board. (2024). *AASB S2 Climate-related disclosures*. AASB. https://standards.aasb.gov.au/sites/default/files/2025-01/AASBS2_09-24.pdf

Australian Accounting Standards Board. (2025). *AASB S2 Climate-related disclosures* (compiled version incorporating amendments to 15 December 2025). AASB. https://standards.aasb.gov.au/sites/default/files/2025-12/AASBS2_09-24_ACOMPdec25_01-27.pdf

Australian Securities and Investments Commission. (2025). *Regulatory Guide 280: Sustainability reporting* (issued March 2025, updated December 2026). ASIC. https://download.asic.gov.au/media/iw1frzlv/rg280-published-31-march-2025-20261210.pdf

Beattie, V., McInnes, B., & Fearnley, S. (2004). A methodology for analysing and evaluating narratives in annual reports. *Accounting Forum, 28*(3), 205–236. https://doi.org/10.1016/j.accfor.2004.07.001

Beretta, S., & Bozzolan, S. (2008). Quality versus quantity: The case of forward-looking disclosure. *Journal of Accounting, Auditing & Finance, 23*(3), 333–376. https://doi.org/10.1177/0148558X0802300304

Clarkson, P. M., Li, Y., Richardson, G. D., & Vasvari, F. P. (2008). Revisiting the relation between environmental performance and environmental disclosure. *Accounting, Organizations and Society, 33*(4–5), 303–327. https://doi.org/10.1016/j.aos.2007.05.003

*Climate Change Act 2022* (Cth).

*Corporations Act 2001* (Cth).

GPT Group. (2026). *Climate and nature disclosure statement 2025*. https://www.gpt.com.au/sites/default/files/inline-uploads/Climate%20and%20Nature%20Disclosure%20Statement%202025_1.pdf

IFRS Foundation. (2023). *Comparison: IFRS S2 Climate-related Disclosures with the TCFD recommendations*. IFRS Foundation. https://cdn.ifrs.org/content/dam/ifrs/supporting-implementation/ifrs-s2/ifrs-s2-comparison-tcfd-july2023.pdf

Sigma Healthcare Limited. (2026). *Annual report 2026*. https://announcements.asx.com.au/asxpdf/20260827/pdf/0739hmf8jw17dh.pdf

Task Force on Climate-related Financial Disclosures. (2017). *Recommendations of the Task Force on Climate-related Financial Disclosures*. Financial Stability Board.

Wiseman, J. (1982). An evaluation of environmental disclosures made in corporate annual reports. *Accounting, Organizations and Society, 7*(1), 53–63. https://doi.org/10.1016/0361-3682(82)90025-3
