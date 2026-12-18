# Day-51: Regularization in Machine Learning

## Topics Covered

- Ridge Regression (L2 Regularization)
- Lasso Regression (L1 Regularization)
- LassoCV
- ElasticNet
- Alpha Parameter
- Feature Scaling
- Model Evaluation
- Coefficient Comparison

## 1. Ridge Regression

Ridge Regression uses L2 regularization to reduce overfitting by penalizing large coefficients.

- Shrinks coefficients toward zero.
- Generally does not make coefficients exactly zero.
- Controlled by the alpha parameter.

## 2. Lasso Regression

Lasso Regression uses L1 regularization.

- Shrinks coefficients.
- Can make some coefficients exactly zero.
- Helps in feature selection.

## 3. LassoCV

LassoCV automatically selects the best alpha value using cross-validation.

## 4. ElasticNet

ElasticNet combines both L1 and L2 regularization.

- L1 component helps in feature selection.
- L2 component helps control large coefficients.
- Controlled by alpha and l1_ratio.

## Practical Implementation

Implemented using Scikit-learn:

- Linear Regression
- Ridge
- Lasso
- LassoCV
- ElasticNet

Compared models using:

- Mean Squared Error (MSE)
- R2 Score
- Model Coefficients

## Learning Outcome

Understood different regularization techniques and their role in reducing overfitting and improving model generalization.

## Tools & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn