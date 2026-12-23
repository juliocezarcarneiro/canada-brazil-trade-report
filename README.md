![Canada and Brazil Trade Opportunities Analysis](assets/banner.svg)

# Canada and Brazil Trade Opportunities Analysis

**Bilateral trade reached CAD $14.5 billion in 2025, up 16.0% year over year. This executive report, prepared for FCBB, shows where that growth comes from and where the next opportunities are.**

![Python](https://img.shields.io/badge/Python-1F4E79?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-1F4E79?style=flat-square&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-1F4E79?style=flat-square&logo=python&logoColor=white) ![ReportLab](https://img.shields.io/badge/ReportLab-1F4E79?style=flat-square) ![Forecasting](https://img.shields.io/badge/Forecasting-1F4E79?style=flat-square)

**[Download the Executive Trade Report (PDF)](reports/canada_brazil_trade_report.pdf)**

![Canada and Brazil Trade Outlook](images/canada-brazil-2025-trade-outlook.png)

---

## Business problem

FCBB, a non-profit that strengthens ties between Canada and Brazil, needed a clear, data-backed view of bilateral trade to guide its business and community initiatives:

- How has trade volume evolved, and what is driving growth?
- How balanced is the trade relationship?
- Which product categories are expanding or declining?
- Which provinces drive trade, and where is the strongest momentum?
- What trade volume can be expected in 2026?

## Approach

1. **Source:** Statistics Canada, Canadian International Merchandise Trade Database, January 2024 to December 2025 (exports to and imports from Brazil, by product chapter and province).
2. **Validate:** missing values, duplicates and consistency checks, published as a separate [data validation report](reports/data_validation_report.pdf).
3. **Clean and engineer features:** growth rates, trade mix and provincial metrics in pandas.
4. **Analyze:** trade trends, product performance and provincial concentration, plus a volume-versus-growth quadrant to rank provinces.
5. **Forecast:** a baseline 2026 scenario with validation metrics.
6. **Report:** an automated executive PDF built in Python (ReportLab) for FCBB stakeholders.

## Key findings

| Finding | Number | What it means |
|---|---:|---|
| Total bilateral trade, 2025 | CAD $14.5B | A large and growing relationship |
| Year-over-year growth | +16.0% | Trade is expanding quickly |
| Trade balance | Net importer | Canada buys more from Brazil than it sells |
| Fastest-growing categories | Cocoa +212%, Lac/gums/resins +171%, Other base metals +170% | Growth is concentrated in a few chapters |
| Largest declines | Live animals down 83%, iron and steel down 62%, man-made staple fibres down 58% | Some traditional segments are contracting |
| Leading province | Ontario | Strongest mix of scale and momentum, but a concentration risk |

### Recommendations

| Priority | Action |
|---|---|
| 1 | Reduce geographic concentration risk by encouraging trade beyond Ontario |
| 2 | Focus trade promotion on the three fastest-growing categories |
| 3 | Review the causes of contraction in declining segments |
| 4 | Support export expansion to narrow the trade deficit |

## Visuals

**Trade expansion summary**
![Trade Expansion](images/chart_extra_trade_expansion_summary.png)

**Product performance**
![Product Performance](images/chart_q4_product_performance.png)

**Strategic provincial map (volume vs growth)**
![Strategic Provincial Map](images/chart_q7_strategic_provincial_map.png)

<details>
<summary>More charts: trade flow, trade mix, Ontario spotlight, forecast</summary>

![Annual Trade](images/chart_q1_annual_trade.png)
![Monthly Trade Flow](images/chart_q2_monthly_trade_flow.png)
![Trade Mix](images/chart_q3_trade_mix_donut.png)
![Provincial Trade Volume](images/chart_q5_provincial_trade_volume.png)
![Ontario Spotlight](images/chart_q8_ontario_spotlight.png)
![Ontario Top 5 Chapters](images/chart_q8_ontario_top5_chapters.png)
![Forecast Validation](images/chart_q9_forecast_validation.png)

</details>

## How to run

```bash
git clone https://github.com/juliocezarcarneiro/canada-brazil-trade-report.git
cd canada-brazil-trade-report
pip install -r requirements.txt
jupyter notebook notebooks/
```

Run `notebooks/canada-brazil-trade-report.ipynb` from top to bottom. It reproduces the analysis and generates the executive PDF in `reports/`. Technical details are in [CODE-DOCUMENTATION.md](CODE-DOCUMENTATION.md).

## Folder structure

```text
canada-brazil-trade-report/
├── data/
│   ├── raw/                  # Statistics Canada export and import files
│   ├── clean/                # validated dataset (CSV, XLSX)
│   └── logo-fcbb/            # report branding
├── notebooks/
│   ├── canada-brazil-trade-report.ipynb   # analysis + PDF generation
│   └── exploratory-analysis.ipynb         # EDA
├── reports/                  # executive report, validation report
├── images/                   # charts used in the report and README
├── CODE-DOCUMENTATION.md
└── requirements.txt
```

## Attribution

Prepared for **[FCBB](https://fcbb.org/)** as part of an executive trade analytics initiative.

**Contributors:** Flavia Batista, Julio Carneiro, Cristiane Giacomazzi

**Data source:** [Statistics Canada, Canadian International Merchandise Trade Database](https://www150.statcan.gc.ca/n1/pub/71-607-x/71-607-x2021004-eng.htm)

The analysis uses publicly available data and reflects the authors' interpretation of historical trade patterns and forecast results.

## Contact

**Julio Carneiro** · Data Analyst · Toronto, ON
[LinkedIn](https://www.linkedin.com/in/juliocezarcarneiro/) · [Portfolio](https://github.com/juliocezarcarneiro) · [Email](mailto:juliocezarcarneiro@outlook.com)
