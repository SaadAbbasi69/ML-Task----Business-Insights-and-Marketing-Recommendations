# Business Insights & Marketing Recommendations — AI Lab 99 ML Internship 2026 (Module 8)

Turns the customer segmentation from the Module 4/7 EDA into practical
marketing and business strategy: personas, business-opportunity
analysis, marketing/product/pricing strategy, retention and
reactivation plans, a campaign action plan, a consolidated strategy
matrix, a business dashboard, and an executive management summary.

**Program:** AI Lab 99 Internship Program 2026 — Machine Learning Track
**Module:** Module 8 — Business Insights and Marketing Recommendations (`ML-M08`)
**Intern:** Usman Khan

## Project Structure

```
├── data/
│   └── marketing_campaign.csv                      # Source dataset
├── notebooks/
│   └── Business_Insights_Marketing_Recommendations.ipynb   # Tasks 1–12
├── src/
│   ├── data_loader.py                               # Loading + cleaning
│   ├── segmentation.py                               # Segments, personas, strategy tables
│   ├── dashboard.py                                   # Dashboard chart generation
│   └── business_insights_full_analysis.py            # Notebook exported as a script
├── visuals/                                           # All dashboard charts (.png)
├── reports/
│   ├── Marketing_Strategy_Report.pdf                  # Tasks 1–11, full findings
│   ├── Executive_Management_Summary.pdf               # Task 12 (5 pages)
│   └── tables/                                        # Key tables as CSV
│       ├── segment_summary.csv
│       ├── customer_personas.csv
│       └── campaign_action_plan.csv
├── scripts/                                           # Scripts used to build the notebook/reports
├── requirements.txt
└── README.md
```

## Customer Segments

| Business Name | Customers | % |
|---|---|---|
| Premium Loyal Customers | 554 | 25.0% |
| Steady Regulars | 323 | 14.6% |
| Deal-Driven Shoppers | 531 | 24.0% |
| Frequent Shoppers | 113 | 5.1% |
| Budget Buyers | 559 | 25.3% |
| At-Risk / Inactive Customers | 112 | 5.1% |
| Campaign-Engaged Customers | 20 | 0.9% |

## Tasks Covered

1. Review customer segments (business names, counts, percentages)
2. Develop customer personas
3. Analyze business opportunities per segment
4. Marketing strategy design (message, tone, offer, channel, timing)
5. Product recommendation strategy (primary/secondary, cross-sell, upsell, bundles)
6. Pricing and discount strategy
7. Customer retention strategy
8. Customer reactivation strategy (win-back plan for inactive customers)
9. Campaign action plan
10. Consolidated marketing strategy matrix
11. Business insights dashboard (6 charts)
12. Executive management summary (5-page PDF)

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Business_Insights_Marketing_Recommendations.ipynb
```

Or run as a plain script:

```bash
cd src
python business_insights_full_analysis.py
```

## Key Findings

- **Premium Loyal Customers** (25%) drive the largest share of revenue —
  top priority for retention and premium upsell.
- **At-Risk / Inactive Customers** (5.1%) are a clear, low-cost
  reactivation opportunity (avg. recency ~88 days).
- **Budget Buyers** (25.3%) are the largest segment by count but the
  lowest by value — a long-term nurture target rather than a discount trap.
- Wine and Meat dominate preferred-product recommendations across
  nearly every segment.

Full recommendations are in
[`reports/Executive_Management_Summary.pdf`](reports/Executive_Management_Summary.pdf).

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook · ReportLab
