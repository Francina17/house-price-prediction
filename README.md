# House Price Prediction

This project uses exploratory data analysis and machine learning to
predict median home values in a historical housing dataset with 506
records. I compared Linear Regression, Decision Tree, and Random Forest
models to see which produced the lowest prediction error.

[View the project PDF](house_price_prediction.pdf)  
[Watch my video walkthrough](https://youtu.be/JNdbxlYTvpQ)

The PDF is an export of my Jupyter notebook and includes the Python
code, charts, and model outputs. In the video, hosted on a friend's
YouTube channel, I walk through the notebook and explain my findings.

## What I did

- Explored feature distributions and relationships with median home
  value using pandas and Matplotlib.
- Prepared the data using median imputation and feature scaling.
- Compared three regression models using 10-fold cross-validation on
  the training data and evaluated the selected model on a held-out test set.

## Results

| Model | Mean cross-validation RMSE |
|---|---:|
| Linear Regression | 5.04 |
| Decision Tree | 4.21 |
| Random Forest | 3.35 |

Random Forest had the lowest mean cross-validation error and achieved
an RMSE of **2.94** on **102 held-out records**. That corresponds to
about **$2,942** in the dataset's price units.

**Tools used:** Python, Jupyter Notebook, pandas, NumPy, Matplotlib,
and scikit-learn.
