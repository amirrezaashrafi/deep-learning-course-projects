# Polynomial Regression and the Bias–Variance Trade-off

The [notebook](polynomial-regression.ipynb) fits polynomials of degree 1–6 to 50 independently sampled training sets, each with 20 noisy points from a cubic function. It estimates squared bias and variance against the noiseless function on a fixed 100-point grid. Degree three minimizes their sum at 2.4803 in the saved run. The estimate rises to 34.9126 at degree six as variance increases.

![Squared bias, variance, and total error by polynomial degree](results/bias-variance-by-degree.png)

A separate linear experiment fits two parameters by batch gradient descent and plots the loss surface and parameter trajectory. The saved linear fit has an MSE of 1.1011. A fresh top-to-bottom run gives 0.8264 because the interactive run produced a different noisy sample. The final section implements polynomial features and gradient descent in NumPy and compares its error profile with scikit-learn ordinary least squares. The iterative fit uses scaled features and a finite iteration budget.

Install the [shared requirements](../../README.md#getting-started) and start JupyterLab in this directory. The notebook generates its own data.
