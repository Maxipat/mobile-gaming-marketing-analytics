# mobile-gaming-marketing-analytics

# Mobile Gaming Marketing Intelligence

## User Acquisition, Campaign Performance & Growth Analytics

An end-to-end marketing analytics project focused on
evaluating mobile game user acquisition, advertising
performance, player retention, monetisation and
marketing budget allocation.

## Interactive Tableau Dashboard

[View Interactive Dashboard]((https://public.tableau.com/views/MobileGamingMarketingIntelligence/MarketingExecutiveOverview?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))

![Marketing Executive Overview](dashboards/marketing_executive_overview.png)

![Player Quality Deep Dive](dashboards/player_quality_deep_dive.png)

## Business Problem

Mobile gaming companies invest across multiple
advertising channels to acquire new players.

The objective of this project is to evaluate
acquisition efficiency, campaign performance,
player engagement and attributed revenue to support
data-driven marketing decisions.

## Business Objectives

- Evaluate marketing channel performance.
- Measure customer acquisition efficiency.
- Analyse campaign and creative effectiveness.
- Compare player retention across acquisition channels.
- Evaluate short-term and longer-term ROAS.
- Identify budget allocation opportunities.
- Build interactive self-service dashboards.
- Communicate actionable business recommendations.

## Tools and Technologies

- Python
- Pandas
- NumPy
- SQL (SQLite)
- Matplotlib
- Google Colab
- Tableau Public
- GitHub

## Data Source

The project uses reproducibly generated synthetic
mobile gaming advertising and player cohort data.

The dataset simulates marketing campaigns across
Meta, Google, TikTok and Snapchat.

Additional variables include geographic markets,
mobile platforms, creative formats, retention,
payer estimates and cumulative attributed revenue.

All data is synthetic and does not represent actual
Wooga, Playtika or advertising platform performance.

AppsFlyer and Kochava labels are simulated and do
not represent actual attribution integrations.

## Key Performance Indicators

| KPI | Description |
|---|---|
| CTR | Click-through rate |
| CPC | Cost per click |
| CPI | Cost per install |
| CPA | Cost per registration |
| D7 ROAS | Day 7 return on ad spend |
| D30 ROAS | Day 30 return on ad spend |
| D1 Retention | Day 1 player retention |
| D7 Retention | Day 7 player retention |
| D30 Retention | Day 30 player retention |
| D30 ARPU | Day 30 revenue per acquired user |
| Payer Conversion | Estimated paying user rate |
| Cost per Retained Player | Retained player acquisition cost |

## Analytical Methodology

1. Data generation and collection
2. Data quality and grain validation
3. Data cleaning and transformation
4. Feature engineering
5. Marketing KPI development
6. Exploratory data analysis
7. Marketing channel analysis
8. Campaign and creative analysis
9. Player retention and monetisation analysis
10. Geographic and platform segmentation
11. Budget allocation scenario modelling
12. SQL-based analytical validation
13. Interactive Tableau dashboard development

## Key Findings

- Total advertising expenditure: $221 406
- Total attributed installations: $131 006
- Overall cost per install: $1.69
- Day 7 player retention: 20%
- Day 30 ROAS: 1.40x
- Highest-performing channel: Google
- Lowest-cost acquisition channel: TikTok

## Business Recommendations

- Evaluate acquisition costs alongside player
  retention and monetization.

- Investigate channels with stronger simulated ROAS
  as candidates for controlled budget experiments.

- Monitor creative performance using engagement,
  acquisition, and revenue metrics.

- Validate proposed budget changes through
  controlled experiments and ongoing monitoring.

## Tableau Dashboards

### Marketing Executive Overview

- Advertising expenditure
- User acquisition
- Campaign efficiency
- Channel-level ROAS
- Weekly acquisition trends
- Campaign efficiency matrix

### Player Quality and Campaign Deep Dive

- Player retention
- Creative effectiveness
- Geographic performance
- iOS versus Android performance
- User acquisition funnel

## Reproducing the Analysis

Open the notebook in Google Colab and run all cells.

The notebook generates the synthetic dataset using
fixed random seeds, performs data validation,
calculates marketing KPIs and exports analytical
results for Tableau.

## Limitations

- The data is synthetic.
- Channel retention differences reflect simulation
  assumptions.
- Attribution providers are simulated labels.
- D30 revenue does not establish full lifetime value.
- Historical average ROAS does not guarantee
  future marginal returns.
- Budget scenarios demonstrate analytical
  methodology rather than causal commercial impact.

## Author

Patrick Udechukwu

Data Analytics | Python | SQL | Tableau |
Business Intelligence
