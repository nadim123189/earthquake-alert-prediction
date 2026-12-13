# Earthquake Damage Analysis

## Project Description

Same Size, Different Damage: Why Some Earthquakes Hit Harder Than Others.

A magnitude 6.8 earthquake near the Kuril Islands in December 2024 started 146 km underground, was felt by 3 people, and got a green USGS alert. A magnitude 6.8 earthquake in the Atlas Mountains of Morocco in September 2023 started about 19 km down, was felt by almost 2,000 people, and got a red alert. This project uses data and machine learning to look at why two earthquakes of the same size can end so differently.

It uses every earthquake of magnitude 6.0 or higher from 2020 to 2025 (USGS Earthquake Catalog API) and country level facts about where each one hit (World Bank API). Two questions drive the work:

1. How much do magnitude and depth tell us about how strong the shaking is (a regression problem on MMI)?
2. Can we predict which earthquakes get a yellow, orange, or red USGS alert instead of a green one (a classification problem)?

DS 3000 final project at Northeastern University, by Nadim-Marc El Achkar and Jaden (Minh) Pham.

**[Final report (PDF)](report/DS3000_Final_Report.pdf)** · **[Presentation slides (PDF)](presentation/DS3000_Final_Presentation.pdf)**

## Project Status

* Phase I, project proposal: done
* Phase II, proof of concept (data pipeline, cleaning, merging, charts, and model checking functions): done
* Phase III, final models (a linear regression we built from scratch, and a scikit-learn decision tree): done

## Models

* **Model 1, linear regression (built by us):** predicts shaking (MMI) from magnitude and depth. Written from scratch in NumPy with the normal equation, and checked against scikit-learn's `LinearRegression`, which gives the same weights.
* **Model 2, decision tree (scikit-learn):** predicts green vs warning alerts. Uses balanced class weights because only 14.4% of earthquakes got a warning, and is tuned with `GridSearchCV` and 5 fold cross validation. Trained twice: Tree A with earthquake inputs only, and Tree B with country population density and GDP per capita added.

## Key Findings

* 795 earthquakes were pulled from the USGS API. After cleaning, 701 remain (600 green, 60 yellow, 23 orange, 18 red), and 638 match a World Bank country.
* **Depth triples what we can explain about shaking.** On the test set, magnitude alone explains 13% of the variation in shaking (R squared of 0.126). Adding depth brings it to 39% (R squared of 0.388, MAE of 1.03 MMI points).
* **The learned rule:** one extra unit of magnitude adds about 1.5 points of shaking, and every 100 km of depth takes away about 0.6 points.
* **Shallow earthquakes are hard to predict.** Errors for deep earthquakes stay within about half a point, while shallow ones range from about negative 3 to positive 4.4 points. Morocco was predicted at 6.1 but reached 8.5.
* **Warning alerts can be predicted.** Tree B caught all 24 warnings in the test set with 13 false alarms (recall 1.00, F1 0.79). Tree A, with earthquake inputs only, caught 21 with 11 false alarms.
* **Shaking decides most alerts, and wealth decides the close calls.** In Tree B, shaking has a feature importance of 0.825 and GDP per capita 0.148, while population density adds almost nothing (0.005).
* **A simple rule is hard to beat.** "Warning if MMI is 6.5 or higher" caught 23 of 24 test warnings, so the tree's edge is small.

## Selected Charts

[![Model 1 predicted shaking by magnitude for three depths](images/final_model1_predicted_shaking.png)](images/final_model1_predicted_shaking.png)

[![Model 1 errors by depth group](images/final_model1_error_checks.png)](images/final_model1_error_checks.png)

[![Decision tree confusion matrices](images/final_tree_confusion_matrices.png)](images/final_tree_confusion_matrices.png)

[![What decides a warning alert](images/final_tree_feature_importance.png)](images/final_tree_feature_importance.png)

[![Warning rate by size and depth](images/warning_rate_by_size_and_depth.png)](images/warning_rate_by_size_and_depth.png)

## Data Used

* USGS Earthquake Catalog API: magnitude, depth, location, shaking (MMI), felt reports, significance, and PAGER alert for every earthquake of magnitude 6.0 or higher from 2020 to 2025
* World Bank API: population density and GDP per capita for each country, using the most recent year available between 2018 and 2024
* A saved snapshot of the USGS pull is included in `data/earthquakes_2020_2025.csv`

## Tools Used

* Python
* pandas and NumPy
* scikit-learn
* Matplotlib
* requests
* SciPy
* Jupyter Notebook

## Repository Structure

* `notebooks/01_project_proposal.ipynb`: the problem, the data source, first charts, and the plan for both questions
* `notebooks/02_phase2_proof_of_concept.ipynb`: API pulls, cleaning, merging with World Bank data, four charts, a t test, model checking functions, baselines, and ethical considerations
* `notebooks/03_final_models.ipynb`: the final pipeline, both models, and every number and figure in the final report
* `report/DS3000_Final_Report.pdf`: final report
* `presentation/DS3000_Final_Presentation.pdf`: final presentation slides
* `data/`: saved USGS snapshot and notes on the data
* `images/`: charts exported from the Phase II and final notebooks
* `requirements.txt`: Python packages needed to run the notebooks

## How to Run

```
git clone https://github.com/nadim123189/earthquake-alert-prediction.git
cd earthquake-alert-prediction
pip install -r requirements.txt
jupyter notebook notebooks/03_final_models.ipynb
```

Run all cells. The notebook calls the USGS and World Bank APIs directly, so it needs an internet connection and no API keys. It cleans and merges the data, saves it as `earthquakes_final.csv`, trains both models, and prints every number used in the report. All splits use `random_state=42`, so the models give the same results each time on the same data.

## Limitations

The USGS alert is itself the output of a model (PAGER), so predicting it means learning patterns in a prediction, not measuring real damage, and PAGER uses estimated shaking to build its alert. Country averages for population density and GDP hide differences inside a country. Earthquakes in the same sequence can land in both the training and test sets, which can make scores look better than they are. With only 24 warnings in the test set, one earthquake moves recall by about 4 points. USGS keeps revising shaking and alert values, so a fresh API pull can differ slightly from our saved run. Results are for learning and research only, not for emergency decisions.

## About

DS 3000 project at Northeastern University on why earthquakes of the same magnitude cause very different levels of shaking and damage.
