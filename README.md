# Tech Properties: August 2023 Sales Analysis

An Excel-based analysis of Tech Properties' August 2023 leads and paid sales, built to find out what drives conversion and why sales looked weak despite a strong conversion rate.

| | |
|---|---|
| **Company** | Tech Properties, a real estate company specializing in land and property sales across Nigeria |
| **Period analysed** | 1 August 2023 to 31 August 2023 |
| **Dataset** | `sales_dataset.xlsx` |
| **Tools** | Microsoft Excel and Power Query (data loading and cleaning) |
| **Main metric** | Conversion rate (CR) = paid sales ÷ total leads |

---

## Table of Contents

1. [Background & Problem Statement](#background--problem-statement)
2. [Objectives](#objectives)
3. [Headline Results](#headline-results)
4. [Dataset](#dataset)
5. [Methodology](#methodology)
6. [Detailed Findings](#detailed-findings)
7. [Secondary Analysis: Correlations](#secondary-analysis-correlations)
8. [Recommendations](#recommendations)
9. [Limitations](#limitations)
10. [Data & Reporting Notes to Review](#data--reporting-notes-to-review)
11. [Suggested Repository Structure](#suggested-repository-structure)
12. [How to Reproduce](#how-to-reproduce)
13. [Next Steps](#next-steps)
14. [Glossary](#glossary)

---

## Background & Problem Statement

Tech Properties monitors monthly sales to track growth trends and market responsiveness. Management raised a concern about a **noticeable decline in property and land sales in August 2023**, inconsistent with general sales trends. This analysis was commissioned to identify the root causes and guide strategic decisions.

**What the data actually showed:** the dataset contains **no recorded sales in June or July**, and **100 paid sales in August**. That means the "decline" could not be confirmed from the data provided, and it points to a possible data gap (see [Limitations](#limitations)).

## Objectives

Analyse August 2023 sales data to find patterns, anomalies, and contributing factors, by assessing the effect on conversion rate (CR) of:

1. **Date** (week of the month)
2. **Location** (state)
3. **Product type** (residential, commercial, industrial)
4. **Client gender**
5. **Inspection program** (whether the client attended a property inspection)

## Headline Results

| Metric | Result |
|---|---|
| Total leads (August) | **225** |
| Paid sales (August) | **100** |
| Overall conversion rate | **44.44%** |
| Best-converting salesperson | Ngozi (71.43%) |
| Lowest-converting salesperson | Ahmed (22.73%) |
| Inspected vs. not inspected | 54.97% vs. 11.11% |
| Male vs. female clients | 72.28% vs. 21.77% |
| Lagos vs. Port Harcourt | 50.76% vs. 35.48% |
| Residential vs. commercial vs. industrial | 64.65% vs. 34.62% vs. 0% |
| Week 4 of August | **0% conversion for every salesperson** |

**Core takeaway:** the sales team converts leads well, so the main constraint looks like **lead volume**, not closing ability. Inspections are the strongest lever on conversion, and several segments (female clients, Port Harcourt, commercial and industrial properties, Week 4) need attention.

## Dataset

**Source:** `sales_dataset.xlsx`, covering leads and paid sales from 1 to 31 August 2023.

**Fields used in the analysis** (names may differ in the actual workbook):

| Field | Purpose |
|---|---|
| Lead date | Assign each lead to a week of the month |
| Salesperson | Compare individual performance |
| State | Lagos or Port Harcourt |
| Property type | Residential, Commercial, or Industrial |
| Client gender | Male or Female |
| Inspection status | Yes or No |
| **Sales status** *(added during cleaning)* | Paid vs. not paid, used to calculate conversion |
| **Week of month** *(added during cleaning)* | Weeks 1 to 4 (and any remainder) |

**Dataset size:** 225 leads, of which 124 are female and 101 are male clients.

## Methodology

All analysis was done in **Excel**, with **Power Query** for loading and cleaning.

1. **Data loading and cleaning**
   - Imported the Excel file into the analysis workbook with Power Query.
   - The dataset was missing a **sales status** column and a **week of the month** column, so both were created.
2. **Fixing data inconsistencies**
   - The **client phone number** column was incorrect and not relevant to the analysis, so it was removed.
   - The **state** column contained `PH` instead of `Port Harcourt`; this was corrected.
3. **Analysis**
   - **Primary analysis:** conversion rate by salesperson, gender, inspection status, state, property type, and week.
   - **Secondary analysis:** correlations between conversion rate and the factors above, calculated across salespeople.

**Conversion rate formula:**

```
Conversion Rate (%) = Paid Sales ÷ Total Leads × 100
```

## Detailed Findings

### Overall

225 leads produced 100 paid sales, a **44.44%** conversion rate. The report describes this as notably above the real estate industry average, but no benchmark source is cited. Despite the strong rate, total sales volume is low.

### By salesperson

| Salesperson | Paid clients | Total leads | Conversion rate |
|---|---:|---:|---:|
| Ahmed | 5 | 22 | 22.7% |
| Chioma | 20 | 48 | 41.7% |
| Chukwudi | 18 | 43 | 41.9% |
| Funmi | 28 | 49 | 57.1% |
| Ngozi | 15 | 21 | 71.4% |
| Olumide | 14 | 42 | 33.3% |

There is a wide performance gap. Funmi closes the most deals (28), and Ngozi has the best rate on a small lead base (21 leads).

### By inspection status

| Inspected? | Total leads | Paid sales | Conversion rate |
|---|---:|---:|---:|
| No | 54 | 6 | 11.11% |
| Yes | 171 | 94 | 54.97% |

Clients who attended an inspection converted at nearly **5 times** the rate of those who did not.

### By client gender

| Gender | Clients | Conversion rate |
|---|---:|---:|
| Male | 101 | 72.28% |
| Female | 124 | 21.77% |

Female clients make up more than half of leads but convert far less often.

### By state

| State | Paid clients | Total leads | Conversion rate |
|---|---:|---:|---:|
| Lagos | 67 | 132 | 50.76% |
| Port Harcourt | 33 | 93 | 35.48% |

### By property type

| Property type | Clients | Paid sales | Conversion rate |
|---|---:|---:|---:|
| Residential | 99 | 64 | 64.65% |
| Commercial | 104 | 36 | 34.62% |
| Industrial | 22 | 0 | 0% |

### By week of the month

Week 1 had the highest conversion rate (**51.72%**), suggesting early-month campaigns or follow-up work best. **Week 4 recorded 0% conversion for every salesperson**, which is flagged as a critical anomaly (possible operational issue or data-recording gap).

## Secondary Analysis: Correlations

Correlations were calculated across salespeople to see how each salesperson's client mix relates to their conversion rate.

| Relationship | Correlation with CR (from the correlation tables) |
|---|---:|
| Inspection attended (Yes) | **+0.88** |
| Male clients | **+0.89** |
| Female clients | **−0.89** |
| Residential properties | **+0.77** |
| Commercial properties | **−0.60** |
| Industrial properties | **−0.67** |

Interpretation: salespeople whose leads include more inspected, male, or residential clients tend to post higher conversion rates.

## Recommendations

1. **Clarify the data discrepancy.** Confirm with the Senior Business Analyst whether June and July data are complete, whether other sources exist, and what sales targets apply.
2. **Grow qualified lead volume.** Conversion is already strong, so expand marketing reach and new channels (digital marketing, partnerships, referrals) and ensure the team can handle more inquiries.
3. **Optimize the inspection funnel.** Increase inspection bookings and attendance through flexible scheduling, better pre-inspection materials, and virtual inspections.
4. **Tailor strategy for female clients.** Research their needs and barriers, adjust marketing and pitches, and run workshops where strong performers share best practices.
5. **Replicate Lagos success in Port Harcourt.** Study what works in Lagos, then provide targeted training or reallocate leads based on salesperson strengths.
6. **Focus on products.** Keep prioritizing residential properties, diagnose commercial challenges (demand, pricing, value messaging), and urgently review whether the industrial segment is viable.
7. **Close salesperson performance gaps.** Coach lower converters (e.g., Ahmed, Olumide) and set up peer-learning sessions led by top performers (e.g., Funmi, Ngozi).
8. **Investigate the Week 4 anomaly.** Find out whether the 0% conversion reflects an operational disruption, an external factor, or missing data.

## Limitations

- **Data scope:** the dataset shows no June or July sales, so a true month-over-month "decline" analysis is not possible.
- **Missing context:** no data on marketing campaigns, economic conditions, competitor activity, or detailed customer inquiries.
- **No price information:** sales across price ranges cannot be analysed.
- **Revenue assumption:** with no price or value column, each paid sale is counted as one unit of revenue.

## Data & Reporting Notes to Review

A few details in the source report do not line up. They are worth confirming before the findings are shared more widely.

| Item | Note |
|---|---|
| Lagos conversion rate | The body text says **50.79%**, while the table and executive summary say **50.76%**. The calculation (67 ÷ 132) gives 50.76%. |
| Gender correlation | The text states **±0.80**, but the correlation table shows **±0.89**. |
| Correlation sample size | The correlations appear to be calculated across the **6 salespeople**, so each coefficient rests on very few data points and should be treated as indicative only. |
| Correlation vs. causation | A strong link between inspections and sales does not prove that inspections cause sales; interested buyers may simply be more likely to book inspections. |
| Industry benchmark | The claim that 44.44% beats the industry average is not backed by a cited source. |
| Week 4 definition | The report does not define how weeks of the month were split, which matters when interpreting the 0% result. |
| Ngozi and female clients | Recommendation 4 says Ngozi shows strong female-client conversion, but no table in the report shows conversion by salesperson and gender. |

## Suggested Repository Structure

```
tech-properties-sales-analysis/
├── README.md
├── data/
│   ├── raw/
│   │   └── sales_dataset.xlsx          # original data
│   └── cleaned/
│       └── sales_dataset_cleaned.xlsx  # after Power Query cleaning
├── analysis/
│   └── Tech_Properties_Aug2023_Analysis.xlsx   # pivot tables, correlation tables, charts
├── docs/
│   └── report_for_tech_properties.docx         # full written report
└── images/                                     # charts exported from Excel (optional)
```

## How to Reproduce

1. **Load the data:** in Excel, use **Data → Get Data → From File → From Workbook** and select `sales_dataset.xlsx`. Open it in Power Query.
2. **Clean the data in Power Query:**
   - Remove the client phone number column.
   - Replace `PH` with `Port Harcourt` in the state column.
   - Add a **Sales Status** column (paid vs. not paid).
   - Add a **Week of Month** column derived from the lead date.
3. **Load the cleaned table** to a worksheet.
4. **Build PivotTables** for leads and paid sales by salesperson, inspection status, gender, state, property type, and week. Add a calculated conversion rate (paid ÷ leads).
5. **Run correlations** with `CORREL()` or the Data Analysis ToolPak (**Data → Data Analysis → Correlation**) on a salesperson-level table of client-mix percentages and conversion rates.
6. **Check your totals:** 225 leads, 100 paid sales, and a 44.44% overall conversion rate.

## Next Steps

- Obtain **June and July** data (or confirm they are genuinely empty) and rebuild a true month-over-month comparison.
- Break down **conversion by salesperson × gender** and **salesperson × state** to support the coaching recommendations.
- Add **price or deal value** to measure revenue, not just unit counts.
- Track **lead source** to see which channels produce the most qualified leads.
- Replace the salesperson-level correlations with a **lead-level analysis** (for example, logistic regression of paid vs. not paid on inspection, gender, state, and property type).
- Set up a **monthly dashboard** (Excel or Power BI) so conversion and Week-level drops are caught early.

## Glossary

| Term | Meaning |
|---|---|
| **Lead** | A prospective client who has shown interest in a property |
| **Paid sale** | A lead that converted into a completed, paid purchase |
| **Conversion rate (CR)** | Paid sales divided by total leads, as a percentage |
| **Inspection** | A client visit to view the property before buying |
| **Power Query** | Excel's tool for importing, cleaning, and reshaping data |
| **Correlation** | A measure from −1 to +1 of how strongly two variables move together |
