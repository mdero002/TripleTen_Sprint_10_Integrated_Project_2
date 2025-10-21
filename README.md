# TripleTen_Sprint_10_Integrated_Project_2
The project simulated a real-world data science problem for Zyfra Mining, an international company from Russia that leverages technology for more profitable and sustainable mining. I developed a model to predict the amount of gold extractable from ore, enhancing the efficiency and environmental safety of mining processes.

# Gold Recovery Prediction Project

## Overview

This project aims to develop a model for Zyfra Mining to predict the amount of gold that can be mined from ore. The goal is to increase mining profits while ensuring environmentally safer and more efficient processes through the use of information technology.

## Project Summary
The project involves several key steps, including data preparation, data analysis, model building, and testing. The primary objective is to accurately predict gold recovery from the ore using machine learning techniques.

## Table of Contents
1. [Task Explanation](#task-explanation)
2. [Data Preparation](#data-preparation)
   * [Download Libraries and Datasets](#download-libraries-and-datasets)
   * [Data Exploration](#data-exploration)
      * [Gold Train Dataset](#gold-train-dataset)
      * [Gold Test Dataset](#gold-test-dataset)
      * [Gold Full Dataset](#gold-full-dataset)
   * [Check the Recovery Calculations](#check-the-recovery-calculations)
   * [Analyzing the Features Not Available in Our Testing Set](#analyzing-the-features-not-available-in-our-testing-set)
   * [Processing the Data](#processing-the-data)
      * [Change the Datatype for the Date Column](#change-the-datatype-for-the-date-column)
      * [Dropping the Extra Columns from the Training Set](#dropping-the-extra-columns-from-the-training-set)
      * [Adding the Targets to the Testing Set](#adding-the-targets-to-the-testing-set)
      * [Dropping Rows with Missing Values from the Target Columns](#dropping-rows-with-missing-values-from-the-target-columns)
      * [Fill in Missing Values from the Features Columns](#fill-in-missing-values-from-the-features-columns)
   * [Summary of Data Preparation](#summary-of-data-preparation)
3. [Analyzing the Data](#analyzing-the-data)
   * [Change of Concentration of Metals (Au, Ag, Pb)](#change-of-concentration-of-metals-au-ag-pb)
      * [Creating the Function for Visualization](#creating-the-function-for-visualization)
      * [Gold Visualization](#gold-visualization)
      * [Silver Visualization](#silver-visualization)
      * [Lead Visualization](#lead-visualization)
      * [Analysis](#analysis)
   * [Compare the Feed Particle Size](#compare-the-feed-particle-size)
      * [rougher . input . feed_size](#rougher--input--feed_size)
      * [primary_cleaner . input . feed_size](#primary_cleaner--input--feed_size)
      * [Analysis](#analysis)
   * [Considering the Total Concentrations of All Subtances at Different Stages](#considering-the-total-concentrations-of-all-subtances-at-different-stages)
      * [Defining New Variables and Columns](#defining-new-variables-and-columns)
      * [Reviewing Statistical Information](#reviewing-statistical-information)
      * [Reviewing Visual Information](#reviewing-visual-information)
      * [Eliminating Abnormalities](#eliminating-abnormalities)
      * [Analysis](#analysis)
4. [Building the Model](#building-the-model)
   * [Writing a Function to Calculate Final sMAPE Value](#writing-a-funciton-to-calculate-final-smape-value)
   * [Training Different Models and Using Cross Validation](#training-different-models-and-using-cross-validation)
      * [Train the Models](#train-the-models)
      * [Analysis](#analysis)
   * [Test the Random Forest Regressor Model](#test-the-random-forest-regressor-model)
      * [Final Test Analysis](#final-test-analysis)
5. [Conclusion](#conclusion)

## Task Explanation

### Technological Process

The technological process for extracting gold from ore involves two main steps:

*   **Flotation**: Gold ore mixture is fed into float banks to obtain rougher Au concentrate and rougher tails.
*   **Purification**: The rougher concentration undergoes two stages of purification to get the final concentrate and new tails.

### Data Description

The data includes parameters related to:

*   **Rougher feed**: Raw material.
*   **Rougher additions (or reagent additions)**: Flotation reagents like Xanthate, Sulphate, and Depressant.
*   **Rougher process**: Flotation process.
*   **Rougher tails**: Product residues.
*   **Cleaner process**: Purification process.

### Feature Naming

Features are named using the following convention: `[stage].[parameter_type].[parameter_name]`

*   **[stage]**: `rougher`, `primary_cleaner`, `secondary_cleaner`, `final`
*   **[parameter_type]**: `input`, `output`, `state`, `calculation`

### Recovery Calculation

The recovery rate is calculated using the formula:

Recovery = (C \* (F - T)) / (F \* (C - T)) \* 100

*   C = share of gold in the concentrate
*   F = share of gold in the feed
*   T = share of gold in the rougher tails

### Evaluation Metric

The project uses the symmetric Mean Absolute Percentage Error (sMAPE) to evaluate the model's performance. sMAPE is calculated as:

sMAPE = 1/N \* Σ (2 \* |yᵢ - ŷᵢ| / (|yᵢ| + |ŷᵢ|)) \* 100

The final metric includes two values: rougher concentrate recovery and final concentrate recovery.

## Data Preparation

### Download Libraries and Datasets

Importing necessary libraries and reading datasets.
* Libraries - pandas, numpy, matplotlib, seaborn, scikit-learn

### Data Exploration

Exploratory data analysis to understand the structure and characteristics of the datasets.

#### Gold Train Dataset

*   16860 rows and 87 columns
*   Most columns have missing data
*   No duplicated values
*   Date column needs to be converted to datetime datatype

#### Gold Test Dataset

*   5856 rows and 53 columns
*   Most columns have missing data
*   No duplicated values
*   Date column needs to be converted to datetime datatype

#### Gold Full Dataset

*   22716 rows and 87 columns
*   Most columns have missing data
*   No duplicated values
*   Date column needs to be converted to datetime datatype

### Check the Recovery Calculations

Verifying the accuracy of recovery calculations in the training set. The mean absolute error (MAE) between the calculated and given recovery values is close to zero, indicating accurate calculations.

### Analyzing the Features Not Available in Our Testing Set

Identified 34 columns in the training set that are not in the testing set. These columns contain data gathered during different stages of the extraction process, mainly related to metal concentration levels.

### Processing the Data

#### Change the Datatype for the Date Column

Converted the datatype of the date column to datetime in all three datasets.

#### Dropping the Extra Columns from the Training Set

Removed columns from the training set that are not present in the testing set to prevent data leakage.

#### Adding the Targets to the Testing Set

Added the target columns (`rougher.output.recovery` and `final.output.recovery`) to the testing set by merging data from the full dataset.

#### Dropping Rows with Missing Values from the Target Columns

Removed rows with missing values in the target columns to ensure accurate model training and evaluation.

#### Fill in Missing Values from the Features Columns

Replaced missing values in the feature columns with the median value of each column to preserve data integrity.

### Summary of Data Preparation

Data preparation steps included:

*   Changing the date column to datetime datatype
*   Dropping extra columns from the training set
*   Adding target columns to the testing set
*   Removing rows with missing values from target columns
*   Filling missing values in feature columns

## Analyzing the Data

### Change of Concentration of Metals (Au, Ag, Pb)

#### Creating the Function for Visualization

Defined functions to calculate statistics and visualize the concentration of metals (gold, silver, lead) at different stages of the purification process.

#### Gold Visualization

The concentration of gold increases with each purification cycle.

#### Silver Visualization

The concentration of silver varies, but the overall concentration decreases by the final stage.

#### Lead Visualization

The concentration of lead increases with each purification cycle.

#### Analysis

The concentration of gold and lead increases, while silver decreases from the beginning to the end of the purification process.

### Compare the Feed Particle Size

Comparing the feed particle size distribution between the training set and test set.

#### rougher . input . feed_size

#### primary_cleaner . input . feed_size

#### Analysis

The particle size distributions are similar in both datasets.

### Considering the Total Concentrations of All Subtances at Different Stages

#### Defining New Variables and Columns

Created new columns to represent the total concentrations of all substances at different stages:

*   `raw_material`
*   `draft_concentrate`
*   `final_concentrate`

#### Reviewing Statistical Information

Descriptive statistics were generated for the new concentration columns, identifying potential outliers.

#### Reviewing Visual Information

Box plots and distribution plots were used to visualize the concentrations at different stages and identify outliers.

#### Eliminating Abnormalities

Outliers were removed from both the training and testing datasets using the interquartile range (IQR) method.

#### Analysis

Removing the outliers resulted in a loss of 1.59% of the data from the training set and 3.99% from the testing set, which is considered acceptable.

## Building the Model

### Writing a Function to Calculate Final sMAPE Value

A function was defined to calculate the final sMAPE value, combining the sMAPE values for rougher and final concentrate recovery with weights of 0.25 and 0.75, respectively.

### Training Different Models and Using Cross Validation

#### Train the Models

Trained and evaluated the following models using cross-validation:

*   Dummy Regressor
*   Random Forest Regressor
*   Decision Tree Regressor
*   Linear Regression

#### Analysis

The Random Forest Regressor performed the best during training, achieving the lowest sMAPE score.

### Test the Random Forest Regressor Model

#### Final Test Analysis

The Random Forest Regressor was tested on the testing dataset. The Dummy Regressor had better performance.

## Conclusion

This project simulated a real-world data science problem by creating a model to predict the amount of gold that can be mined from ore. While the Random Forest Regressor model showed promise, the Dummy Regressor had better final results on the test data.
