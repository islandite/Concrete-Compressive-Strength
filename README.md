# ConcreteProject

## Project Overview

This project analyzes concrete compressive strength data from the UCI Machine Learning Repository using MATLAB. The goal is to examine the relationship between the composition and curing age of concrete and its compressive strength, and compare three machine learning models to determine which can most accurately predict strength.

## Dataset

The dataset was obtained from the UCI Machine Learning Repository and contains 1,030 concrete samples.

The variables used were cement, blast furnace slag, fly ash, water, superplasticizer, coarse aggregate, fine aggregate, curing age, and compressive strength.

## Tools Used

- MATLAB R2026b
- Statistics and Machine Learning Toolbox

## Analysis

The dataset was divided using an 80/20 training and testing split, with 824 samples used for training and 206 used for testing.

Three regression models were trained:

- Linear regression
- Decision tree regression
- Bagged regression trees

The models were evaluated using MAE, RMSE, and R^2.

Seven graphs were created:

- Histogram of concrete compressive strength
- Scatter plot of age vs. compressive strength
- Scatter plot of cement content vs. compressive strength
- Correlation heatmap
- Scatter plot of predicted vs. actual compressive strength
- Residual plot
- Bar chart of feature importance

## Main Findings

Most of the concrete samples had a compressive strength between 20 and 50 MPa, with an average strength of 35.82 MPa.

The bagged trees model performed the best, with an MAE of 6.4593 MPa, an RMSE of 8.14 MPa, and an R^2 of 0.73726.

Curing age, cement content, and water content were found to be the three most influential variables in predicting concrete compressive strength.

The model could be useful for preliminary estimates of concrete strength, although the prediction error is still too high to rely on the model alone for final engineering decisions.

## How to Run

1. Download the project files.
2. Open the MATLAB file.
3. Make sure `Concrete_Data.xls` is in the current MATLAB folder.
4. Run the program.

The program uses MATLAB and the Statistics and Machine Learning Toolbox.

## Project Files

- `Concrete_Proj.m`: code, analysis, and visualizations
- `Concrete_Data.xls`: concrete compressive strength dataset
- `Concrete Compressive Strength Report.pdf`: interpretation and project report

## Data Source

UCI Machine Learning Repository, Concrete Compressive Strength:
https://doi.org/10.24432/C5PK67

## Author

Aydin Z. Arik
