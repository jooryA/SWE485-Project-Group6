# CCO Retail Intelligence and Customer Retention Advisory System

**SWE485: Selected Topics in Software Engineering**
Software Engineering Department, King Saud University
1st Semester 1448

**Group #:** [6]

## Group Members

| # | Name | ID |
|---|------|----|
| 1 | Danah Alsayari | 445201210 |
| 2 | Raghad Alabrah | 445202369 |
| 3 | Lulwah Alqadi | 445201197 |
| 4 | Latifah Almarshad | 445200273 |
| 5 | Joory Alharbi | 445203081 |
| 6 | Madawi Aldayel | 445201395 |

## Project Title

CCO Retail Intelligence and Customer Retention Advisory System (Chief Customer Officer)

## Motivation

Customer churn is one of the most critical challenges in retail and e-commerce. Retaining an existing customer is generally cheaper than acquiring a new one, so even a small improvement in retention can significantly impact revenue and long-term growth. Executives need to know early which high-value customers are at risk of defecting so they can act before it is too late.

This project builds an advisory system for a Chief Customer Officer (CCO) that:

- predicts high-value retail customer defection (churn) from shopping behavior and engagement signals,
- uncovers behavioral customer personas through unsupervised clustering.
- equips executive teams with GenAI-driven retention intervention strategies through an interactive dashboard.

We selected the **Retail Intelligence: Customer Churn Dataset** (Kaggle, 100,000 customer records, 18 columns) because it combines customer demographics, purchasing behavior, engagement signals, and loyalty indicators with a binary churn label (`churn_flag`), which makes it well suited to classification, customer segmentation, and decision support.


## General Information

### Group Work

The project work is distributed among the six team members as follows. Each member is responsible for completing the assigned tasks, documenting the work, and communicating progress to the team.

| Team Member           | Phase 2 Responsibilities                                                                                                                                          |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Danah Alsayari**    | Design and develop the Interactive Executive Decision-Making Interface, integrate ML models and visual analytics, and implement the executive dashboard (Part C). |
| **Joory Alharbi**     | Development, testing, and evaluation of the generative AI component using structured prompt engineering to transform machine learning outputs into actionable business insights and personalized customer retention recommendations.                                         |
| **Lulwah Alqadi**     | Implement the Gaussian Mixture Model (GMM), determine the optimal number of clusters, evaluate clustering performance, and interpret cluster profiles.            |
| **Madawi Aldayel**    | Implement the K-Means clustering model, tune its parameters, evaluate clustering performance, and interpret the results.                                          |
| **Raghad Alabrah**    | Handle Prompt Selection & Justification, compare prompt templates, evaluate their effectiveness, and justify the selected prompts.                                |
| **Latifah Almarshad** | Development, testing, and evaluation of the generative AI component using structured prompt engineering to transform machine learning outputs into actionable business insights and personalized customer retention recommendations.                            |



### AI Tools Usage and Acknowledgment

AI-assisted tools were used as supplementary resources during the project to support the team's learning, documentation, and problem-solving process.

The tools were used for the following purposes, where applicable:

- **Documentation and Writing:** Improving the clarity, grammar, and organization of project documentation.
- **Code Debugging:** Assisting with investigating errors.



# Executive Decision-Making Interface & Dashboard

The project includes an interactive executive dashboard that integrates customer churn predictions, customer segmentation, and GenAI-supported retention insights to support customer retention decisions.

## Setup and Accessing the Dashboard
The project dashboard is hosted online and ready to use. No local setup is required.

Simply click the link below to access the live application:

- **Live Dashboard:** [https://ui-p2iak52wy-danah7.vercel.app/](https://ui-danah7.vercel.app/?_vercel_share=LQp6Z6Dx5rpOS9TTGbLAATJLcLSyQYA3)

If you would like to explore the source code, you can visit our GitHub repository:
- **Repository:** [https://github.com/DanahAlsayari/ui](https://github.com/DanahAlsayari/ui)

### Dashboard Features

- **Overview Dashboard:** Presents executive KPI summaries, including the overall churn rate, number of churned customers, the customer segment with the highest churn rate, and key driver charts.
  
  ![Overview Dashboard Screenshot](ui_screenshots/overview-dashboard.png)

- **Churn Prediction & GenAI Explanation:** Predicts customer churn using Logistic Regression and displays the predicted status and churn probability.Uses Zero-Shot or Few-Shot prompting to generate an AI-powered explanation, including Risk Summary, Retention Recommendations, and Strategic Rationale, based on the customer's churn prediction and K-Means and GMM segments.

  ![Churn Prediction Screenshot](ui_screenshots/churn-prediction.png)
  ![Churn Prediction Screenshot](ui_screenshots/genAI.png)

- **K-mean Customer Segmentation:** Uses the K-Means model to identify customer segments, visualize their profiles, and present recommended retention actions.

  ![Customer Segmentation Screenshot](ui_screenshots/customer-segmentation1.png)
 ![Customer Segmentation Screenshot](ui_screenshots/customer-segmentation2.png)
  ![Customer Segmentation Screenshot](ui_screenshots/customer-segmentation3.png)

- **GMM Customer Segmentation:** Uses the Gaussian Mixture Model (GMM) to assign customers to segments, display their membership confidence, and explain each segment's characteristics.


  ![GMM Screenshot](ui_screenshots/GMM1.png)
 ![GMM Screenshot](ui_screenshots/GMM2.png)
  ![GMM Screenshot](ui_screenshots/GMM3.png)

### Visual Analytics Integration

The dashboard incorporates interactive visual analytics components to help users explore customer behavior, interpret model predictions, and understand key business performance indicators.

- **Scenario Sliders:** Allow users to adjust customer input values and explore how different inputs affect the prediction results.
  
  ![Scenario Sliders Screenshot](ui_screenshots/scenario-sliders.png)

- **interactive scenario filters:**  Allows users to set a percentage threshold (0–100%) to filter clusters based on the selected customer attribute and condition. It compares the threshold against each cluster’s average attribute value and displays the matching clusters dynamically.
   ![Scenario Sliders Screenshot](ui_screenshots/scenario-sliders1.png)

- **Confidence Metrics:** Display the prediction confidence alongside the churn probability to help users interpret the model's output.

  ![Confidence Metrics Screenshot](ui_screenshots/confidence-metrics.png)

- **KPI Summaries:** Present key business indicators, including the overall churn rate, number of churned customers, and highest-risk customer segment.

  ![KPI Summaries Screenshot](ui_screenshots/overview-dashboard.png)
