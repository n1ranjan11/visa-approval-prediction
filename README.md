# Visa Approval Prediction System

A machine learning project that analyzes employment visa applications and predicts whether a case is likely to be **Certified** or **Denied**. The notebook uses the EasyVisa dataset and compares multiple classification models, with attention to recall and the cost of missed outcomes.

## Project overview

The notebook works through the main stages of a classification workflow:

- Exploratory data analysis to understand the application data and outcome patterns
- Data cleaning and preprocessing for numeric and categorical features
- Feature engineering, outlier handling, and feature selection
- Training and evaluation of K-Nearest Neighbors, Decision Tree, and Random Forest classifiers
- Review of classification metrics, confusion matrices, and feature importance

## Results

The Random Forest model performed best among the models compared in the notebook:

| Metric | Test result |
| --- | ---: |
| Accuracy | 75.1% |
| F1 score | 0.735 |

The notebook prioritizes recall when evaluating outcomes, since missed certifications can be costly for applicants. These results are from this dataset and experiment; they should not be treated as advice or as a decision about an individual application.

## Dataset

The notebook expects an `EasyVisa.csv` file. The dataset is not included in this repository. Obtain it from a source that permits your use, then place it alongside the notebook. The original notebook currently loads `/content/EasyVisa.csv`, which is a Google Colab path; for a local run, change that cell to:

```python
data = pd.read_csv("EasyVisa.csv")
```

## Run the notebook

1. Install Python and Jupyter, or open the notebook in Google Colab.
2. Install the notebook dependencies if needed:

   ```bash
   pip install numpy pandas seaborn matplotlib scikit-learn
   ```

3. Place `EasyVisa.csv` where the notebook expects it, or update the CSV path as described above.
4. Open `Visa_Approval_Prediction_System (1).ipynb` and run the cells from top to bottom.

## Files

- `Visa_Approval_Prediction_System (1).ipynb` — data exploration, preprocessing, model training, and evaluation
- `README.md` — project overview, results, and run instructions

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.
