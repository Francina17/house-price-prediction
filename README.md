# Real Estate Value Prediction

Trained a machine learning model to estimate residential property values, reducing prediction error by 33% compared with an existing model, from $5,037 to $3,352. The model achieved a prediction error of $2,942 on 102 housing records unseen during training.

[View the project PDF](house_price_prediction.pdf.pdf) · [Watch my YouTube walkthrough](https://youtu.be/JNdbxlYTvpQ)

The PDF includes my Jupyter notebook code, charts, and model results. In the video, hosted on a friend's YouTube channel, I explain how I explored the data, prepared it for modeling, and evaluated the results.

## Approach

- Explored housing features and their relationships with median home values using pandas and Matplotlib.
- Prepared the data using median imputation and feature scaling.
- Compared Linear Regression, Decision Tree, and Random Forest using 10-fold cross-validation, then evaluated Random Forest on the held-out test set.

## Results

| Model | Mean cross-validation RMSE |
|---|---:|
| Linear Regression | $5,037 |
| Decision Tree | $4,207 |
| Random Forest | $3,352 |

The 33% reduction compares Linear Regression and Random Forest using cross-validation. Random Forest achieved a separate test RMSE of **$2,942** on **102 held-out records**.

**Tools:** Python, pandas, Matplotlib, and scikit-learn.
