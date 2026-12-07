# Head Size vs Brain Weight: Linear Regression

## Overview
A simple linear regression project in Python that predicts brain weight (grams) from head size (cm³). The model is built in two ways: from scratch using the least-squares formulas, and with scikit-learn's LinearRegression, to confirm both give the same result.

## Dataset
- File: `data/headbrain.csv`
- 237 rows, 4 columns: Gender, Age Range, Head Size(cm^3), Brain Weight(grams)
- Input (X): Head Size(cm^3)
- Target (Y): Brain Weight(grams)

## Tools and Libraries
Python, Jupyter Notebook, NumPy, pandas, Matplotlib, scikit-learn

## Methodology
1. Loaded the data and checked its shape
2. Selected head size as X and brain weight as Y
3. Calculated the slope (b1) and intercept (b0) manually with a loop
4. Plotted the regression line over the scatter plot
5. Computed R² manually
6. Repeated the model with scikit-learn and compared the results

## Results
| Method | Slope | Intercept | R² |
|---|---|---|---|
| From scratch | 0.2634 | 325.57 | 0.639 |
| scikit-learn | 0.2634 | 325.57 | 0.639 |

Head size explains about 64% of the variation in brain weight.

## How to Run
1. Clone this repository
2. Install the libraries: `pip install -r requirements.txt`
3. Open `notebooks/HEADWEIGHT.ipynb` in Jupyter and run all cells

## Project Structure
data/ · notebooks/ · visualisation/ · README.md · requirements.txt

## Author
Mitche-y
