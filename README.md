Student Performance Analysis and Grade Prediction
Project Overview
This project analyzes a student performance factors dataset to uncover the impact of extracurricular activities on exam scores and builds a regression model to predict future grades. Key goals include:

Evaluating if giving up extracurricular activities correlates with improved academic scores.

Training a linear regression model using various student-related features to predict exam scores.

Visualizing the model’s performance and identifying the most influential factors affecting grades.

Dataset
The dataset contains student information such as:

Study habits (Hours Studied, Sleep Hours)

Parental involvement and education level

Participation in extracurricular activities

Socioeconomic factors (Family Income, Access to Resources)

School and peer influence metrics

Exam scores (target variable)

Methodology
Data Preprocessing:

Handling categorical variables with label encoding (e.g., ‘Low’, ‘Medium’, ‘High’ converted to numeric values).

Converting binary features like Extracurricular Activities ("Yes"/"No") to 1/0.

Exploratory Data Analysis:

Visualizing grade distributions for students participating vs not in extracurricular activities.

Statistical testing (t-test) to determine if differences in scores are significant.

Model Building:

Splitting data into training and test sets.

Training a linear regression model.

Evaluating model with RMSE (Root Mean Squared Error) and R² (coefficient of determination).

Results and Interpretation:

Visualizing actual vs predicted exam scores.

Feature importance analysis to identify key contributors to performance.

How to Use
Clone this repository.

Load the dataset CSV file into the notebook.

Run preprocessing steps to encode categorical variables.

Execute exploratory data analysis cells to understand data distributions.

Train the regression model.

Visualize results to interpret model accuracy and key features.

Evaluation Metrics
RMSE: Indicates average prediction error in exam scores. Lower values indicate more accurate predictions.

R² Score: Represents proportion of variance explained by the model. Closer to 1 indicates better fit.

Insights
Results allow educators and students to understand the trade-off between extracurricular involvement and academic achievement.

Feature importance highlights which factors, including hours studied, parental involvement, and extracurricular activities, strongly influence student success.

Technologies and Libraries Used
Python 3.11

Pandas, NumPy for data processing

Scikit-learn for regression modeling and evaluation

Matplotlib and Seaborn for visualization

Contributing
Contributions are welcome for enhancing the analysis, adding advanced models, or improving data visualizations.

License
This project is for educational and research purposes.
