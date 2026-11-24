# High Risk Project - Combining Machine Learning and Language Models to Improve Prediction Metrics & Interpretability
In this project we will try to combine the strengths of ML and AI to create a more robust modeling frameworks. The first goal of this work is to improve modeling when their is a lack of data or missing data. The second goal is to improve interpretability of ML models.  

## Notebooks
While AI was used to assist in coding (Claude Sonnet 5.5) the following notebooks I spent more time coding (01_data_pull.ipynb, 02_llm_in_models.ipynb, 03_explainability.ipynb). In the Ideation folder you will find quick prototyped notebooks made with AI. These notebooks allowed me to discover which final direction I wanted to go in, and focus on the specifics I was interested in. 

### 01_data_pull.ipynb

Pulls the cohort, label and features from the MIMIC-IV hospital tables with DuckDB and splits by time period (train 2008 to 2013, validation 2014 to 2016, test 2017 to 2022). This is the notebook that creates the training and testing data used for the research.

### 02_llm_in_models.ipynb

Here we will try mixing an LLM with an XGBoost model to improve predictive power. We will try 2 methods, first using an LLM to generate a feature column for the XGBoost. Second we will try inserting an LLM in the boosting step for an XGBoost model, that will help weigh the trees that might not make clincal sense less.

### 03_explainability.ipynb

SHAP values from XGBoost for each patient, and an LLM explanation written from the top SHAP features with and without the trees that matter most for that patient. I check the explanations against SHAP (features named, direction) and by removing the features the LLM names to see how much the prediction moves. It also has one group explanation for the 300 highest-risk patients and a small blind comparison of the LLM explanation against a plain SHAP list (human_pairs.csv and human_key.csv).

## What I need to run this
MIMIC-IV 3.1 (PhysioNet credentialed access), downloaded locally
heart.csv, the Cleveland heart disease data from the UCI repository, in the same folder as notebook 02
Ollama with ollama pull medgemma:4b
Python packages: duckdb, polars, comorbidipy, pandas, numpy, scipy, scikit-learn, xgboost, ollama

Notebook 01 depends on the size of the MIMIC tables and takes a while. The LLM steps in 02 and 03 take roughly 5 to 40 minutes each depending on the computer.

## Privacy

All LLM calls run locally with Ollama, so no MIMIC rows leave the machine. The csv files above are made from MIMIC rows, so I don't share or commit them, and I clear outputs that print patient values before submitting.

## Other notebooks

The ideation folder has the AI-generated notebooks I used to explore ideas before these.