# Data Science – Week 1 Assignment: Online Retail Sales Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1BDiHvAlaK_xBFX-mziN-DAeVzDYMAbV5?usp=drive_link)

## Project Overview
This project analyzes online retail transaction data (2010–2011) to understand sales performance across years, countries, and products. The data was cleaned and explored in Python (Google Colab), and the results were visualized in an interactive Power BI dashboard.

## Objectives
- Clean and prepare raw transaction data (handle missing values, duplicates, cancellations, and negative quantities)
- Calculate key business metrics: revenue, orders, customers, and units sold
- Identify top-performing countries and products
- Build a dashboard summarizing the findings

## Dashboard
![Sales Dashboard](outputs/dashboard/sales_dashboard.jpeg)

### Key Metrics (KPIs)
| Metric | Value |
|---|---|
| Total Revenue | 10.64M |
| Total Orders | 19.96K |
| Total Customers | 4,339 |
| Total Units Sold | 5,572,420 |

## Key Insights
1. **Strong growth:** Revenue grew sharply from 2010 to 2011, reaching close to 10M in 2011.
2. **UK dominates sales:** The United Kingdom accounts for about **84.6%** of total revenue (~9M). The next largest markets — Netherlands, EIRE, Germany, and France — each contribute only around 1–3%.
3. **Top products by units sold:** *Paper Craft, Little Birdie*, *Medium Ceramic Top Storage Jar*, *World War 2 Gliders*, *Jumbo Bag Red Retrospot*, and *White Hanging Heart T-Light Holder*.
4. **Top products by revenue:** *Dotcom Postage*, *Regency Cakestand 3 Tier*, *Paper Craft, Little Birdie*, *White Hanging Heart T-Light Holder*, and *Party Bunting*.
5. **Business takeaway:** The heavy dependence on the UK market is a risk; expanding in European markets offers clear growth opportunity.

## Repository Structure
```
data-science-week1-assignment/
├── data/
│   ├── raw/                  # Original dataset
│   └── cleaned/              # Cleaned dataset
├── notebooks/
│   └── week1_analysis.ipynb  # Analysis notebook (links to Colab)
├── outputs/
│   ├── charts/               # Exported charts
│   └── dashboard/            # Power BI dashboard
├── reports/
│   └── final_report.pdf      # Final report
├── screenshots/              # Dashboard & project screenshots
├── README.md
└── requirements.txt
```

## Tools & Technologies
- **Python** (Pandas, NumPy, Matplotlib, Seaborn) – data cleaning and analysis
- **Google Colab** – notebook environment
- **Power BI** – dashboard and visualization
- **GitHub** – version control

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/data-science-week1-assignment.git
   cd data-science-week1-assignment
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook in Jupyter, or click the **Open in Colab** badge above.

## Author
**<Your Name>**
