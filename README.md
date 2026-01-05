# Predicting Injury Severity of Vehicle Accidents
Group project using predictive models that estimate the severity of injuries from traffic accidents. The goal is to understand the factors that contribute to injury outcomes and determine if it is possible to predict the severity of accidents as they occur, helping to prioritize resources.

**File Contents**
- "traffic_outcomes_project.ipynb" Jupyter Notebook
- "traffic_outcomes_presentation" Accompanying PowerPoint
- README.md 

The data is sourced from the Florida Department of Transportation (FDOT) using its [State Safety Office Geographic Information System](https://gis.fdot.gov/ssogis/) query tool. This project focuses on all traffic accidents in Orange County in 2020, but can be applied to any data sourced from the SSOGis query tool. The target variable is created by taking the three variables counting injuries (nonfatal, serious, and fatal injuries), then labeling the accident by the most severe injury counted. 

The Jupyter notebook includes all preprocessing, visualizations, and predictive models. The models used were Logistic Regression (baseline), K-Nearest Neighbors, SVM, CatBoost, XGBoost, and LightBGM. The presentation summarizes the most important findings of the notebook. 
