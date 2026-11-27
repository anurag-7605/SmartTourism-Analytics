# SmartTourism-Analytics






Predicting Tourist Satisfaction in a VR-Based Smart Tourism System
A machine learning mini-project that explores whether tourist profile, tour details, and smart-tourism system performance can be used to predict tourist satisfaction.

The project uses a dataset of 5,000 tourist records and treats satisfaction prediction as a three-class classification problem (classes 3, 4, and 5). It also explores unsupervised tourist segmentation and dimensionality reduction.

Important finding: Tourist Rating directly determines the Satisfaction label in this dataset. Using it as an input would cause target leakage and produce a misleading 100% result. Therefore, it is deliberately excluded from the model features. After removing leakage, the other available columns do not provide enough predictive signal to reliably outperform the majority-class baseline. This is an important experimental result, not a failed project.

Table of contents
Project overview
Problem statement
Dataset
Feature engineering
Project workflow
Machine learning methods
Evaluation
Key findings
Technologies used
Repository structure
Installation and execution
Limitations and future improvements
Contributors
Project overview
Smart tourism platforms can recommend destinations and routes based on a tourist's interests and requirements. Some systems also provide a Virtual Reality (VR) preview of tourist destinations before a trip.

This project investigates whether information such as a tourist's age, interests, accessibility requirements, preferred tour duration, visited sites, system response time, recommendation accuracy, and VR experience quality can help predict their satisfaction level.

The notebook follows a complete machine learning workflow, from data inspection and exploratory data analysis (EDA) to classification, feature selection, PCA, clustering, ensemble learning, and final evaluation.

Problem statement
Given information about a tourist and their tour experience, predict the tourist's satisfaction class:

Class 3
Class 4
Class 5
This is a supervised multiclass classification task.

The project also investigates whether tourists form meaningful groups based on their numerical profile and experience features.

Dataset
The notebook is designed for a CSV file named:

tourism_dataset_5000.csv
Dataset summary:

Property	Description
Number of records	5,000 tourists
Original columns	14
Target column	Satisfaction
Target classes	3, 4, and 5
Features after preprocessing	26
Task	Multiclass classification
The original columns describe:

Tourist identifiers: Tourist ID, Route ID
Tourist profile: Age, Interests, Accessibility
Tour information: Preferred Tour Duration, Site Name, Sites Visited, Tour Duration
System experience: System Response Time, Recommendation Accuracy, VR Experience Quality
Rating and target: Tourist Rating, Satisfaction
Dataset availability: The CSV is not included in this repository by default. Add your own authorized copy of tourism_dataset_5000.csv to the project folder before running the notebook. Do not publish private, licensed, or restricted data without permission.

Feature engineering
The original dataset contains 14 columns, but not all of them should be used as model inputs.

The notebook removes:

Tourist ID and Route ID: identifiers, not useful predictive information.
Tourist Rating: excluded because it directly determines the target and would cause data leakage.
Satisfaction: the target variable (y), not an input feature (X).
The remaining information is transformed into 26 model features.

Numerical and engineered features
Age
Preferred_Duration
Accessibility
Tour_Duration
Duration_Gap
Response_Time
Recommendation_Accuracy
VR_Quality
Num_Interests
Num_Sites_Visited
Encoded categorical/list features
Five Interest_* multi-hot columns
Five Visited_* multi-hot columns
Five MainSite_* one-hot columns
Main_Site_Visited
The actual site-specific column names are generated from the values present in the CSV.

Project workflow
Data loading and preparation — load the CSV, validate required columns, and parse list-valued columns.
Exploratory Data Analysis (EDA) — inspect data types, missing values, duplicates, class distribution, feature distributions, relationships, correlations, and outliers.
Data leakage investigation — identify the direct relationship between Tourist Rating and Satisfaction, then exclude the rating from model inputs.
Train-test split and baseline — use a stratified 80:20 split and a majority-class DummyClassifier baseline.
Cross-validation — compare models with 5-fold StratifiedKFold.
Classification using all features — train and compare five classifiers.
Feature selection — test filter, wrapper, and embedded selection methods.
PCA — examine explained variance and train models using principal components.
Clustering — explore tourist segments with K-Means and DBSCAN.
Ensemble learning — compare hard voting and soft voting.
Final evaluation — compare cross-validation and held-out test results, including the baseline.
Machine learning methods
Supervised classification
Algorithm	Purpose
Logistic Regression	Linear multiclass classification baseline
K-Nearest Neighbors (KNN)	Predicts using nearby training examples
Decision Tree	Learns rule-based splits in the feature space
Random Forest	Combines multiple decision trees
Histogram Gradient Boosting	Builds trees sequentially to improve predictions
Voting Classifier	Combines predictions from multiple classifiers
Feature selection
VarianceThreshold
SelectKBest with ANOVA F-test
SelectKBest with Mutual Information
Recursive Feature Elimination (RFE)
SelectFromModel with Random Forest
Dimensionality reduction
Principal Component Analysis (PCA)
Explained variance and cumulative explained variance analysis
Unsupervised learning
K-Means clustering (elbow method and silhouette score)
DBSCAN clustering (k-distance plot, eps, and min_samples)
Evaluation
The project uses:

Accuracy
Macro-F1 score
Classification report
Confusion matrix
5-fold stratified cross-validation
Silhouette score for clustering
Adjusted Rand Index (ARI) to compare clusters with known satisfaction classes
The majority-class baseline is essential because the target classes are imbalanced. A model should not be considered useful merely because it has a seemingly reasonable accuracy; its performance must be compared with the baseline and examined using macro-F1 and class-wise metrics.

Preprocessing, feature selection, and PCA are placed inside pipelines where applicable so that they are fitted on training folds rather than on the full dataset.

Key findings
The notebook reports the following observations for this dataset:

The satisfaction target is directly derived from Tourist Rating. Including that column would leak the answer into the model.
Satisfaction class 3 represents approximately 61% of the records, so a model that always predicts class 3 already achieves about 61% accuracy.
After excluding Tourist Rating, the remaining features do not provide enough information for the tested classifiers to reliably outperform the majority-class accuracy baseline.
K-Means and DBSCAN do not reveal clear tourist groups that correspond meaningfully to satisfaction classes.
Feature selection, PCA, and voting ensembles do not materially change the overall conclusion.
The evenly distributed values and weak relationships may suggest that the dataset is synthetic. This is an observation, not proof of how the data was generated.
Interpretation: The project demonstrates why data leakage checks and baseline comparisons are necessary. A high score is not meaningful if the model is using information that would not be available at prediction time.

Technologies used
Python
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook / Google Colab




Limitations and future improvements
The conclusions apply to this particular dataset and may not generalize to real tourist populations.
The target is derived from Tourist Rating, so it is not an independent satisfaction label.
The remaining features show weak predictive relationships with the target.
The dataset appears to have limited realistic variation; real-world validation is needed.
Possible future improvements:

Collect real tourist survey data with independently measured satisfaction.
Add useful context such as trip cost, travel season, group size, guide quality, waiting time, and previous travel experience.
Define a target that is available independently of the input features.
Test class-weighted models or resampling methods if class imbalance remains.
Explore regression if the objective is to predict a continuous rating.







