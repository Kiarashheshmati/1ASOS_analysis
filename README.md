# ASOS Brand Pricing and Stockout Risk Analysis

This project explores an ASOS product dataset to understand how pricing and stock availability vary by brand. The notebook focuses on identifying brands that combine relatively high average prices with consistently high stockout rates, which can signal potential inventory risk.

## Project Focus

- Clean raw product listing data and standardize the fields used for analysis.
- Extract brand names from product titles.
- Estimate stockout activity from size availability text.
- Compare brands using price, stockout rate, product count, and stockout value exposure.

## Dataset

The analysis expects a local file named `products_asos.csv` in the project root. The dataset is excluded from version control because it is a large raw source file.

## Tools Used

- Python
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

## Key Outputs

- Dataset overview and cleaning summary
- Price distribution across products
- Top 10 brands by product count
- Average price by brand
- Brand-level stockout risk scatter plot
- Table of brands flagged as higher-risk inventory areas

## How To Run

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Open `asos_inventory_risk_analysis.ipynb` and make sure `products_asos.csv` is available in the project root.

## Repo Structure

- `asos_inventory_risk_analysis.ipynb`: main analysis notebook
- `requirements.txt`: minimal project dependencies
- `.gitignore`: local data and notebook artifact exclusions

## Notes

This repository is intentionally lightweight and notebook-first. The goal was to keep the original analysis intact while presenting it in a cleaner, more portfolio-ready format for GitHub.
