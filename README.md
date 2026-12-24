# Extreme Value Theory: Tail Modeling and Index Estimation

## Overview

This project studies Extreme Value Theory (EVT), which models rare and extreme events, using simulated data. The first part fits extreme value distributions, and the second compares estimators of the Extreme Value Index.

## Theoretical Study

- Generalized Extreme Value (GEV) and Generalized Pareto (GPD) distributions.
- Block Maxima and Peak Over Threshold (POT) approaches.
- Mean Excess Function for threshold selection.
- Hill, Pickands, Moment and GPD maximum likelihood estimators.
- Bias-variance trade-off and the choice of the number of order statistics.

## Practical Implementation

- **Part 1:** Simulation of 5,000 GEV observations and fitting with Block Maxima and POT, using maximum likelihood and weighted moment estimation.
- **Part 2:** Simulation study on Pareto, Uniform and Exponential samples, comparing the four estimators by bias and RMSE.

## Technologies Used

- Python
- NumPy, SciPy and Pandas
- Matplotlib, Seaborn and statsmodels
- Jupyter Notebook
- LaTeX

## Key Results

- True shape parameter: 0.2.
- GEV Block Maxima estimate: 0.1786.
- GPD estimates: 0.1576 (maximum likelihood) and 0.1777 (weighted moments).
- Mean Excess Function estimate: 0.1470.
- The Hill estimator performed well on heavy-tailed Pareto data but failed on Uniform data.

## Repository Contents

- `EVS_Part1.ipynb`: GEV and GPD modeling.
- `EVS_Part1_Report.pdf`: Report for Part 1.
- `EVS_Part1_Presentation.pdf`: Presentation for Part 1.
- `EVS_Part2.ipynb`: Extreme Value Index estimation study.
- `EVS_Part2_Report.pdf`: Report for Part 2.
- `EVS_Part2_Presentation.pdf`: Presentation for Part 2.

## Author

- Anis Khabcheche

National Higher School of Mathematics (NHSM), Algeria
