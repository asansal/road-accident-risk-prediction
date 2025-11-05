# Road Accident Risk Prediction

This repository contains the analysis and machine learning model for the Kaggle "Playground Series - 2025: Predicting Road Accident Risk" competition. The objective is to predict the likelihood of accidents on different types of roads.

---

## 1. Project Overview

* **Objective:** To develop a regression model capable of accurately predicting road accident risk.
* **Context:** This project is part of the Kaggle Playground Series, which provides datasets for practicing machine learning skills.
* **Dataset:** The data (train.csv, test.csv) provided by Kaggle includes features such as road type, speed limit, weather conditions.

---

## 2. Methodology

This project follows a standard data science pipeline:

1. **Exploratory Data Analysis (EDA):**

   * Investigated variable distributions and data types.
   * Handled missing values and identified outliers.
   * Analyzed correlations between features and the target variable.
2. **Feature Engineering:**

   * Created new features from existing data.
   * Encoded categorical variables (One-Hot Encoding).
   * Scaled numerical features (StandardScaler) to prepare them for modeling.
3. **Modeling and Training:**

   * **Models Tested:** Random Forest, XGBoost.
   * **Validation:** Utilized a K-Fold cross-validation strategy to ensure the model's robustness and prevent overfitting.
   * **Optimization:** Performed hyperparameter tuning (GridSearchCV) to find the best model configuration.

---

## 3. Results

* **Final Model:** The best-performing model was a XGBoost within a processing pipeline.
* **Evaluation Metrics:** The final model achieved the following metrics on the held-out test set:

  * **R-squared Score (R²):** 0.8846
  * **Mean Squared Error (MSE):** 0.0032
  * **Root Mean Squared Error (RMSE):** 0.0565
  * **Mean Absolute Error (MAE):** 0.0438
* **Conclusion:** The model explains approximately 88.5% of the variance in road accident risk, demonstrating a strong predictive capability. The most influential features were [Mention 1-2 top features].

---

## 4. How to Use This Repository

**Requirements:**

You will need Python 3.x and the following main libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```
