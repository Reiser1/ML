
# BLEVE Pressure Prediction

## Dependencies

Install the required packages using:

```bash
pip install optuna xgboost scikit-learn numpy matplotlib pandas torch
```

If using **Google Colab**, make sure to install missing libraries by running:

```python
!pip install optuna
```

---

## 📝 How to Run

1. Load the Jupyter notebook in Google Colab.
2. Upload `train.csv` and `test.csv` files.
3. Run all cells in order, beginning with the preprocessing steps.
4. Evaluate the final model predictions and generate the performance report.

---

## 🔧 Model Overview

- **Linear Regression**: Baseline model with custom gradient descent and L1/L2 regularization.
- **XGBoost**: Tree-based ensemble model, tuned using Optuna to minimize validation MAPE.
- **Neural Network (BLEVENet)**: Custom architecture implemented in PyTorch with tuned layer sizes, dropout, and weight decay. This was the model eventually chosen for my final test MAPE