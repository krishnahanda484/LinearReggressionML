# Linear Regression from Scratch

This project demonstrates how to build a Linear Regression model from scratch in Python without using libraries like `scikit-learn`.

We use a dataset of Years of Experience vs Salary, and fit the best straight line to predict salary.

## Project Steps

1. **Importing Libraries**
   - `pandas` — read datasets  
   - `numpy` — mathematical operations  
   - `matplotlib` — plotting graphs

2. **Reading the Dataset**  
   We load `Salary_Data.csv` which contains:
   - `YearsExperience` — how many years a person has worked  
   - `Salary` — how much they earn

3. **Data Visualization**  
   We plot the dataset to see the relationship between experience and salary.  
   Observation: More experience generally means a higher salary.

4. **Normalization**  
   We normalize the values of `YearsExperience` so calculations are easier and faster.

5. **Building the Linear Regression Class**  
   We create a class `SimpleLR` with methods:
   - `predict(X)` — predicts salary using the equation `y = weight * x + bias`  
   - `fit(X, Y)` — trains the model using gradient descent to reduce error step by step  
   - `plot(X, Y)` — shows actual data points (scatter plot) and the regression line

6. **Training the Model**  
   We use `fit()` to train the model. The error (loss) decreases after each iteration, showing that the model is learning.

7. **Visualizing the Result**  
   Finally, we plot the fitted line:
   - Blue points — actual data (real salaries)  
   - Red line — predicted salaries by the model

## Project Files

- `LinearRegressionML.ipynb` — Jupyter Notebook with full code  
- `Salary_Data.csv` — dataset used

## Learning Outcomes

- Understanding how linear regression works mathematically  
- How gradient descent updates weight and bias  
- Data visualization in Python

## Requirements

Install required libraries before running:

```bash
pip install numpy pandas matplotlib
