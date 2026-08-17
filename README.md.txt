# FLAM Curve Parameter Estimation

## Overview

This project solves a parameter estimation problem involving a parametric curve.

The objective is to estimate the three unknown parameters:

- `θ` (theta)
- `M`
- `X`

from a set of `(x, y)` data points.

## Curve Equation

The curve is defined parametrically as:

\[
x(t) = t\cos(\theta)
      - e^{M|t|}\sin(0.3t)\sin(\theta)
      + X
\]

\[
y(t) = 42
      + t\sin(\theta)
      + e^{M|t|}\sin(0.3t)\cos(\theta)
\]

with:

\[
6 < t < 60
\]

The parameter constraints are:

\[
0^\circ < \theta < 50^\circ
\]

\[
-0.05 < M < 0.05
\]

\[
0 < X < 100
\]

## Approach

The parameters are estimated using numerical optimization.

The general procedure is:

1. Load the `(x, y)` data from `xy_data.csv`.
2. Define the parametric curve.
3. Generate predicted curve points.
4. Calculate the difference between the observed and predicted points.
5. Use an optimization algorithm to minimize the error.
6. Obtain the estimated values of `θ`, `M`, and `X`.
7. Visualize the fitted curve against the input data.

The implementation uses the L1 error:

\[
L_1 = \sum_i (|x_i-\hat{x_i}| + |y_i-\hat{y_i}|)
\]

## Technologies Used

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

## Files

```text
flam-curve-fitting/
│
├── curve_fitting.ipynb
├── xy_data.csv
├── requirements.txt
└── README.md
