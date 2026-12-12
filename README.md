# Student Behavior Profiles

## Project Objective
This project aims to identify different student behavior profiles based on academic habits, family environment, and daily activities using unsupervised learning techniques.

## Dataset
The original dataset contains 351 university student responses and 53 attributes. Ten relevant attributes were selected for the analysis, resulting in 344 observations after data cleaning.

## Methodology
- Data cleaning and handling missing values.
- Outlier detection using the IQR method.
- Ordinal encoding and feature scaling.
- Exploratory Data Analysis (EDA).
- K-means and hierarchical clustering.
- Cluster evaluation using Silhouette Score and Davies–Bouldin Index.
- Principal Component Analysis (PCA) for visualization.

## Key Findings
K-means with two clusters provided the selected solution.

- Cluster 1: 178 students
- Cluster 2: 166 students
- Silhouette Score: 0.372
- Davies–Bouldin Index: 1.163

The results indicate two distinguishable student behavior profiles, although some overlap exists between the groups.

## Limitations
The dataset is based on self-reported responses from a single university, which limits the generalizability of the findings.
