# Utility Usage Prediction Tool

A Machine Learning project that predicts household utility consumption based on family size and daily usage hours. Built with Python and Scikit-Learn, featuring a full ML pipeline from data generation to model evaluation and interactive prediction.

---

## Project Structure

```
Utility-Usage-Prediction/
├── dataset.csv                            # Dataset with 50 records
├── main.py                                # Console-based CRUD and prediction app
├── generate_dataset.py                    # Script to generate synthetic dataset
├── Utility_Prediction_Enhanced.ipynb      # Enhanced Google Colab notebook
├── requirements.txt                       # Python dependencies
└── README.md                              # Project documentation
```

---

## Features

- View, Add, Update, and Delete records via console menu
- CSV-based persistent data storage
- Linear Regression model for utility usage prediction
- Enhanced Colab notebook with 4 ML models and full evaluation pipeline
- Interactive prediction cell in Colab

---

## Machine Learning Models

| Model | Description |
|-------|-------------|
| Linear Regression | Baseline model |
| Ridge Regression | L2 regularization |
| Lasso Regression | L1 regularization |
| Random Forest | Ensemble tree-based model |

Best model is selected automatically based on R2 Score.

---

## Dataset

| Column | Description |
|--------|-------------|
| members | Number of family members (1-8) |
| hours | Daily usage hours (1-12) |
| usage | Utility consumption in units (target) |

Formula used for generation:
```
usage = (members * 25) + (hours * 15) + random_noise
```

---

## How to Run

### Console App

```bash
pip install -r requirements.txt
python main.py
```

### Google Colab Notebook

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `Utility_Prediction_Enhanced.ipynb`
3. Run all cells (`Runtime > Run All`)
4. Upload `dataset.csv` when prompted in Phase 2

---

## Evaluation Metrics

- MAE — Mean Absolute Error
- MSE — Mean Squared Error
- RMSE — Root Mean Squared Error
- R2 Score — Coefficient of Determination
- 5-Fold Cross Validation

---

## Technologies Used

- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib

---

## Author

**Ahmad**  
BS Artificial Intelligence — Emerson University Multan  
GitHub: [ahmadtech-lab](https://github.com/ahmadtech-lab)
