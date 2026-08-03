Insurance Dataset Exploratory Data Analysis (EDA)
Project Overview

This project performs Exploratory Data Analysis (EDA) on an insurance dataset using Python. The analysis includes dataset inspection, statistical summaries, missing value analysis, and multiple visualizations to better understand the relationships between different variables.

The project is implemented using Pandas, NumPy, Matplotlib, and Seaborn.

Features
Load and inspect the dataset
Display dataset structure and dimensions
Generate descriptive statistics
Identify missing values
Display the first five records
Visualize data distributions
Compare smokers and non-smokers
Analyze the relationship between BMI and insurance charges
Generate a correlation heatmap for numerical variables
Technologies Used
Python 3.x
Pandas
NumPy
Matplotlib
Seaborn
Project Structure
Insurance-EDA/
│
├── 01-01-2021.csv        # Dataset
├── eda_analysis.py        # Python source code
├── README.md             # Project documentation
Installation
Install the required libraries before running the project.
pip install pandas numpy matplotlib seaborn
Dataset
The project reads the dataset from a CSV file.
Example:
df = pd.read_csv("01-01-2021.csv")
Update the file path if your dataset is stored in a different location.
Analysis Performed
1. Dataset Information
Data types
Number of rows and columns
Column names
2. Missing Value Analysis
Counts missing values in each column
3. Statistical Summary
Mean
Median
Standard deviation
Minimum and maximum values
Quartiles
4. Data Visualization
The project generates the following graphs:
Distribution of Insurance Charges
Age Distribution
Smoker vs Non-Smoker Count
BMI vs Insurance Charges Scatter Plot
Correlation Heatmap
Libraries Imported
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
