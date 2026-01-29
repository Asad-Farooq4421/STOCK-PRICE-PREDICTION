# Example Usage

This document provides example commands and code snippets for using the Stock Price Prediction Project.

## 1. Setup Environment
```bash
conda env create -f environment.yml
conda activate stock-price-prediction
```

## 2. Download or Prepare Data
Place raw stock data CSVs in `data/raw/` or run the data collection notebook:
```bash
jupyter notebook notebooks/01_data_collection.ipynb
```

## 3. Preprocess and Feature Engineer
Run the feature engineering notebook:
```bash
jupyter notebook notebooks/03_feature_engineering.ipynb
```

## 4. Train Models
Run the model training notebook:
```bash
jupyter notebook notebooks/04_model_training.ipynb
```
Or use scripts in `src/` for programmatic training.

## 5. Evaluate Models
Run the evaluation notebook to generate metrics and plots:
```bash
jupyter notebook notebooks/05_evaluation.ipynb
```

## 6. Run Tests
```bash
pytest tests/
```

## 7. Add New Features or Models
- Add new scripts to `src/` and update notebooks as needed.
- Add new tests to `tests/`.

For more details, see the README.md and notebooks.
