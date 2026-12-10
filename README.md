# Dealership Sales & Channel Performance Diagnostics (Power BI)

**Built during my Business Analyst internship at Vision Honda (Vision Motors Pvt. Ltd.), Kochi, Jun–Jul 2026. Leadership had four years of invoices in spreadsheets and no single view of which models were growing or which lead channels earned their spend. This three-page Power BI dashboard gives them that view, and it surfaced three year-on-year decline patterns the spreadsheet reporting had missed.**

![Executive overview page](https://github.com/user-attachments/assets/687bdc2f-8036-4135-b555-de8170d98432)

---

## The questions

1. How are sales trending, and which models carry the volume?
2. Which lead sources bring the most revenue per rupee of acquisition cost?
3. Where does each model sit in its life cycle: growing, mature or declining?

## What I found

- **The portfolio is mature, not expanding.** On a BCG Growth–Share Matrix no model qualifies as a Star: volume sits in high-share, flat-growth Cash Cows.
- **Referral and owned digital channels beat traditional advertising** on revenue per rupee of acquisition cost.
- **Three year-on-year decline patterns** surfaced that the existing spreadsheet reporting had not flagged.

**Recommendation:** defend share on the Cash Cow models instead of over-investing in acquisition, and move channel budget toward referral and owned digital sources.

![Channel effectiveness and model portfolio pages](https://github.com/user-attachments/assets/6a8f7bf2-dba8-47e7-a243-da484218000a)

## The dashboard

| Page | What it shows |
|---|---|
| **1. Executive overview** | Headline KPIs, monthly sales trend, model mix, FY × model heat map |
| **2. Channel effectiveness** | Revenue per CAC rupee by lead source; spend vs revenue vs volume bubble chart |
| **3. Model portfolio** | Every model by YoY growth vs volume across the four BCG quadrants |

## How it's built

- **Data:** invoice-level export, 1,407 records, FY2022–FY2025, 12 models, 22 lead sources.
- **Power Query** to clean and shape the export.
- **Star schema:** sales fact table linked to model-pricing and channel-CAC dimensions, plus a DAX `CALENDAR()` date table.
- **DAX** measures for revenue, YoY growth and revenue per CAC rupee, with fiscal year, quarter and month time intelligence.

The export had no price or cost fields, so pricing and CAC are **illustrative assumptions** kept in separate, editable reference tables. Sales volumes and lead sources are real, anonymised dealership records. Shared as a portfolio piece; not an official Honda deliverable.

## Files

| File | What it is |
|---|---|
| `Honda-Retail-Revenue-Diagnostics-Dashboard.pbix` | The Power BI report (open in Power BI Desktop) |
| `Annual Sales Data.xlsx` | The anonymised sales data |

**Skills:** Power BI · DAX · Power Query · star-schema data modelling · BCG Growth–Share analysis · channel ROI · executive recommendations
