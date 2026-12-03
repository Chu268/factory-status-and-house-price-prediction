# Predicting Factory Machine Status & House Prices

Two supervised learning experiments in Python. The first predicts whether a factory machine is operating abnormally from sensor readings. The second estimates a sale price from housing characteristics.

## Results from the saved notebooks

| Task | Model | Reported test result |
| --- | --- | --- |
| [Machine status classification](factory-machine-status.ipynb) | Tuned Random Forest | F1 **0.893**, compared with **0.824** for the initial Random Forest |
| [House price regression](house-price-prediction.ipynb) | Random Forest tuned with randomized search | RMSE **130,118** in the dataset's price units and R² **0.551** |

The classification notebook prioritizes F1 because abnormal cases are less common. The regression notebook compares models using RMSE and R². Both results describe the saved coursework runs on their own datasets.

## Rerun locally

1. Set up a Python environment and install the notebook dependencies:

   ```bash
   python -m pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn optuna
   ```

2. Open the notebooks in JupyterLab. In the first load cell, replace the original Windows path with the path to `factory_data.csv` or `housing_price_data.csv`, respectively.
3. Run the cells in order. The tuning sections can take longer than the baseline runs.

## Data and slides

- [Factory machine dataset](factory_data.csv) and [house price dataset](housing_price_data.csv)
- [Data dictionary](data-dictionary.txt) for field definitions and target labels
- [Model comparison slides](model-comparison-slides.pptx) for a shorter walkthrough
