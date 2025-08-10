# Association Rule Mining Lab (Apriori & FP-Growth)

This repository contains a Jupyter Notebook that demonstrates frequent itemset mining and association rule generation using **Apriori** and **FP-Growth**. It includes:
- Data preparation and cleaning stubs
- EDA with item frequency and co-occurrence heatmap
- Apriori and FP-Growth frequent itemset mining
- Association rules with support, confidence, lift
- Visualizations and a brief comparative analysis

## Files
- `Association_Rule_Mining_Lab.ipynb` – Main lab notebook
- `README.md` – This file

## How to Use
1. Open the notebook in Jupyter or VS Code.
2. (Optional) Replace synthetic data with a real dataset by editing the `USE_SYNTHETIC` flag and implementing the CSV loader.
3. Adjust `MIN_SUPPORT` and `MIN_CONFIDENCE` as needed.
4. Run all cells to reproduce results.

## Notes
- If `mlxtend` is installed, the notebook will use its optimized implementations. Otherwise, it falls back to pure-Python versions embedded in the notebook.
- Plots use Matplotlib to avoid extra dependencies in restricted environments (you can easily switch to Seaborn if desired).
- The synthetic generator plants realistic item bundles to produce interpretable rules.

Generated on August 10, 2025.