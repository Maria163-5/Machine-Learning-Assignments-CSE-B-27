
## Assignment 1: Linear Regression and Multiple Linear Regression

**Dataset:** Diabetes dataset (`sklearn.datasets.load_diabetes`): 442 samples, 10 input features (age, sex, bmi, bp, s1 to s6) and a target measuring disease progression one year after baseline.

**Tools:** Python, NumPy, pandas, Matplotlib, scikit-learn (run in Google Colab)

### What the notebook does

1. Loads the dataset and examines the features and target.
2. Checks for missing values and splits the data 80/20 into training and test sets (`random_state=42`).
3. Trains a **Simple Linear Regression** model using BMI as the only input.
4. Predicts on the test data and evaluates it with Mean Squared Error (MSE) and R² score.
5. Plots the test data points with the fitted regression line.
6. Trains a **Multiple Linear Regression** model using all 10 features and evaluates it with MSE and R².
7. Compares the two models and interprets the results.

### Results

| Model | MSE | R² Score |
|---|---|---|
| Simple Linear Regression (BMI) | 4061.83 | 0.2334 |
| Multiple Linear Regression (10 features) | 2900.19 | 0.4526 |

### Conclusion

Multiple Linear Regression performs better than Simple Linear Regression, with lower error and a higher R². Disease progression depends on several factors, not BMI alone. About half of the variance is still unexplained, so a linear model is only moderately accurate on this data. Simple Linear Regression remains easier to visualise and interpret.

### How to run

1. Open the notebook in Google Colab.
2. Select **Runtime → Run all**.
3. No dataset download is needed, because scikit-learn provides it.
