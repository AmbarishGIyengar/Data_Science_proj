# Student Performance Analysis

A project to learn data science basics: what goes with a higher exam score, and do extracurricular activities hurt?

The notebook is [`Data_Science_practice/student_data.ipynb`](Data_Science_practice/student_data.ipynb).

## What it found

- **Activities:** students with extracurricular activities scored about half a point higher on average (67.4 against 66.9). That is statistically clear but too small to matter much, and it does not show cause.
- **Prediction:** a linear regression predicts exam scores to within about 1.8 points (RMSE) on data it hadn't seen. Always guessing the average is off by about 3.8. The model explains 77% of the variation (R² 0.77).
- **Biggest factors in the model:** attendance, then hours studied.

## Method

1. Explore the data and compare the two groups with a t-test.
2. Turn categories into numbers, keeping the order of Low, Medium and High.
3. Split into training and test sets, filling gaps using the training set only.
4. Fit a linear regression and compare it with a simple baseline.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Data_Science_practice/student_data.ipynb
```

The data is the [Student Performance Factors dataset](https://www.kaggle.com/datasets/mosapabdelghany/student-performance-factors-dataset) from Kaggle: 6,607 students, included in this repo.
