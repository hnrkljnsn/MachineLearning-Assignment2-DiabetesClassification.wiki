Welcome to the wiki for assignment 2 in the course machine learning!

# Assignment 
## Introduction

This document explores key risk factors for diabetes using a dataset from the CDC’s Behavioural Risk Factor Surveillance System (BRFSS) to analyze the most predictive features and evaluate the effectiveness of machine learning models in classifying diabetes risk. The project, completed in collaboration between Helena and Henrik, focuses on analyzing risk factors and applying machine learning techniques to predict diabetes risk based on 253,680 survey responses with 21 feature variables. Together, we explored key research questions and performed a thorough analysis using various machine-learning methods. 

## Key predictive factors for diabetes
Henrik suggested Gradient Boosting to manage data variability and improve predictive accuracy by correcting previous errors. Helena concurred, noting its effectiveness in revealing insights and enhancing performance in identifying most diabetes risk factors, making it the optimal choice. Using a gradient-boosting classifier, the top five most predictive risk factors were; 

* **High Blood Pressure (HighBP) - 0.285941:** This is the most significant predictor of diabetes risk. Individuals with high blood pressure are at a greater likelihood of developing diabetes, highlighting the importance of monitoring and managing blood pressure for diabetes prevention. 

* **General Health Status (GenHlth) - 0.275729:** The perception of one's general health is a strong indicator of diabetes risk. Those who report poor health are more likely to have or develop diabetes, suggesting that health status assessments can be valuable in identifying at-risk individuals. 

* **Body Mass Index (BMI) - 0.170019:** BMI is a well-established risk factor for diabetes. Higher BMI values correlate with increased risk, emphasizing the role of maintaining a healthy weight in diabetes prevention. 

* **Age - 0.075384:** Age is another important factor; as individuals grow older, the risk of diabetes typically increases. Age-related changes in metabolism and lifestyle factors may contribute to this heightened risk. 

* **High Cholesterol (HighChol) - 0.071381:** Elevated cholesterol levels are also relevant in predicting diabetes risk, indicating a potential link between lipid profiles and glucose metabolism. 

## Subset analysis for diabetes prediction
To determine whether a subset of the risk factors could still accurately predict diabetes, we used only the top five features (HighBP, GenHlth, BMI, Age, and HighChol) and developed a model that performed well but lacked some of the comprehensiveness because not all features were used. So, even with this smaller set of features, we achieved well-predictive results. Therefore, it is possible to use the most critical risk factors to capture a large part of the diabetes risk. 

## Model comparison
Gradient Boosting emerged as the best performer when compared with Random Forest and Logistic Regression. Its iterative learning process allows the model to learn from errors and reduce bias, making it more effective in handling imbalanced data.

## Conclusion
Our team worked collaboratively by leveraging each member's strengths, resulting in meaningful insights about diabetes risk factors and how machine learning can aid in classifying the level of risk factors causing the disease. Further data exploration and the inclusion of additional features could assist in predictions even further. 

# Questions
_1) Can survey questions asked from the CDC provide accurate predictions of whether an individual has diabetes? Do you recommend additional features in the data?_

The highest correlating feature in the dataset is below 0.3 (Column: GenHlth- General Health). 
This classifies as a low/moderate correlation between a persons general health and if they have diabetes or not.

To add more accuracy to the results of the survey questions about a persons family history with the disease and lifestyle could perhaps be added.

## Risk factors
_2) What risk factors are most predictive of diabetes risk?_

![image](https://github.com/user-attachments/assets/e9eedd97-b51d-4d54-b266-804b0e301e0c)

## Subset of risk factors
_3) Can we use a subset of the risk factors to accurately predict whether an individual has diabetes?_

![image](https://github.com/user-attachments/assets/602371a0-2103-46a9-adf6-3b87c064e25a)

## Different machine learning models
_4) What machine learning models are best for classifying the disease? Compare_
_models and explain why a model performed better based on the confusion matrix and_
_minimizing false negatives._

### Gradient Boosting
![image](https://github.com/user-attachments/assets/dbf84b07-aca0-401c-8b88-c4a7b5c98c30)

### Random Forest
![image](https://github.com/user-attachments/assets/461c6e36-d56f-4c76-b32c-be288a0927d8)

### Logistic Regression
![image](https://github.com/user-attachments/assets/d006e830-4740-4329-82ae-07c17e933c22)