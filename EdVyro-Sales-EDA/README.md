# EdVyro Sales Exploratory Data Analysis

Data Science Internship — Task 1 | Kalidhasan A

## Overview

This project explores four years of fictional consumer-goods sales data using Python, Pandas and Matplotlib. It identifies monthly revenue trends, regional and product-category performance, and associations between revenue, festival seasons and promotions.

## Dataset

- Period: December 2022 – November 2026
- 576 records, 8 columns, 48 months, 4 regions and 3 product categories
- Total revenue: ₹30.30 crore
- Source: EdVyro fictional practice dataset

| Column | Description |
|---|---|
| month | Calendar month |
| region | Sales region |
| category | Product category |
| units | Units sold |
| avg_price_inr | Average selling price per unit in INR |
| revenue_inr | Revenue in INR |
| promotion | Promotion indicator (1 = active, 0 = inactive) |
| festival_month | Major festival season indicator (1 = yes, 0 = no) |

## Methodology

1. Load the CSV and inspect its structure and descriptive statistics.
2. Check missing values, duplicate month-region-category records and revenue consistency.
3. Convert the month column to datetime.
4. Aggregate revenue and create five visualizations.
5. Interpret findings and document business recommendations.

The data quality checks found zero missing values, zero duplicate keys and zero revenue mismatches beyond a ₹1 tolerance.

## Key findings

| Analysis | Result |
|---|---|
| Monthly revenue | Peak of ₹107.81 lakh in November 2026; low of ₹42.65 lakh in February 2023 |
| Regional revenue | West leads with ₹9.18 crore (30.31%) |
| Product categories | Electronics leads with ₹17.79 crore (58.71%) |
| Festival months | Average monthly revenue of ₹88.23 lakh versus ₹58.10 lakh in normal months (+51.85%) |
| Promotions | Average revenue per record of ₹5.59 lakh versus ₹5.18 lakh without promotions (+7.97%) |

## Business recommendations

- Investigate the East region's lower revenue and potential distribution or demand gaps.
- Prioritize electronics inventory while exploring revenue diversification.
- Plan inventory and distribution ahead of festival seasons.
- Evaluate promotion costs and margins before expanding campaigns.

Festival and promotion comparisons are descriptive associations, not causal estimates. Profitability cannot be established from revenue alone.

## Project structure

```text
EdVyro-Sales-EDA/
├── data/
│   ├── monthly-sales-sample.csv
│   └── data_dictionary.md
├── notebooks/
│   └── Kalidhasan_A_EDA_Analysis.ipynb
├── Kalidhasan_A_EDA_Report.docx
├── README.md
└── requirements.txt
```

## Getting started

Install Python 3, open a terminal in the project folder and run:

```bash
python -m pip install -r requirements.txt
cd notebooks
python -m notebook
```

Open `Kalidhasan_A_EDA_Analysis.ipynb`, select the Python kernel and run all cells. Keep the dataset in the `data` directory so the notebook's relative CSV path works. If the dataset is not included, obtain it from the original EdVyro project pack.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook.

## Acknowledgements

EdVyro provided the fictional practice dataset and task template. Dataset and template redistribution remain subject to the provider's permissions.
