# 🏠 House Price Prediction – Machine Learning Project

## M606A – Machine Learning

This project develops a supervised machine learning solution to predict house prices based on property characteristics using Python and Scikit-learn.

The project implements an end-to-end machine learning workflow, including data exploration, preprocessing, feature engineering, model training, hyperparameter tuning, and model evaluation.

## 📌 Project Overview

House prices depend on several factors, including property size, number of bedrooms, bathrooms, location, building age, and overall condition.

The objective of this project is to build regression models that learn relationships between these property characteristics and house prices to support better property valuation and decision-making.

**Machine Learning Type:** Supervised Learning  
**Problem Type:** Regression  
**Primary Model:** Random Forest Regressor  
**Comparison Model:** Decision Tree Regressor  
**Programming Language:** Python

## 📂 Dataset Information

The project uses the House Price Prediction Dataset.

- Total records: 2,000
- Total columns: 10
- Target variable: `Price`
- Input features: 8
- Identifier column: `Id`

### Dataset Features

| Feature | Description |
|---|---|
| Area | Total house area |
| Bathrooms | Number of bathrooms |
| Bedrooms | Number of bedrooms |
| Floors | Number of floors |
| YearBuilt | Year the house was constructed |
| Condition | Overall property condition |
| Garage | Garage availability |
| Location | Property location |
| Price | House selling price (target) |

**Dataset Source:** [Kaggle – House Price Prediction Dataset](https://www.kaggle.com/datasets/zafarali27/house-price-prediction-dataset)

## 🛠️ Technologies and Libraries

The following technologies and Python libraries are used:

- Python
- Jupyter Notebook
- Pandas – Data manipulation and analysis
- NumPy – Numerical computations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Scikit-learn – Machine learning and model evaluation

## ⚙️ Project Workflow

The project follows these machine learning stages:

1. **Problem Definition:** Define house price prediction as a supervised regression problem.
2. **Data Collection:** Load the house price dataset.
3. **Exploratory Data Analysis:** Examine dataset structure, data types, missing values, and statistical distributions.
4. **Data Preprocessing:** Handle missing values and prepare numerical and categorical features.
5. **Feature Engineering:** Apply One-Hot Encoding to categorical variables.
6. **Data Splitting:** Divide the dataset into 80% training data and 20% testing data.
7. **Model Training:** Train Random Forest and Decision Tree regression models.
8. **Hyperparameter Tuning:** Use GridSearchCV with 5-fold cross-validation.
9. **Model Evaluation:** Compare model performance using regression evaluation metrics.
10. **Conclusion:** Identify the better-performing model based on test results.

## 🧹 Data Preprocessing

The following preprocessing techniques are implemented:

- Remove rows with missing target values (`Price`).
- Remove the unnecessary `Id` column.
- Apply median imputation to missing numerical values.
- Apply most-frequent imputation to missing categorical values.
- Apply One-Hot Encoding to categorical variables.
- Use Scikit-learn Pipeline and ColumnTransformer to organize preprocessing and model training.

An 80:20 train-test split is used with `random_state=42` to ensure reproducibility.

## 🤖 Machine Learning Models

### 1. Random Forest Regressor

Random Forest Regression combines predictions from multiple decision trees to improve prediction stability and reduce overfitting.

The initial model uses 200 decision trees.

### 2. Decision Tree Regressor

Decision Tree Regression uses a tree-based structure to identify relationships between house characteristics and selling prices.

It is included as a comparison model.

## 📊 Model Evaluation

Both models are evaluated using four regression metrics:

| Metric | Purpose |
|---|---|
| MAE | Measures average absolute prediction error |
| MSE | Measures average squared prediction error |
| RMSE | Measures prediction error while penalizing larger errors |
| R² Score | Measures how well the model explains price variation |

The model with the lowest test RMSE is selected as the preferred model, while MAE and R² provide additional performance information.

GridSearchCV with 5-fold cross-validation is used for hyperparameter tuning.

## 📈 Results and Findings

The initial baseline comparison showed that Random Forest performed better than Decision Tree.

However, both baseline models produced negative R² scores, indicating that their predictions did not outperform a simple mean-price prediction baseline on the test dataset.

Hyperparameter tuning is therefore included to investigate potential performance improvements.

The final model selection should be based on the actual tuned-model test results.

## 🚀 How to Run the Project

## Step 1: Clone the Repository

git clone https://github.com/manojkumar-techdev/M606A-Machine-Learning.git

## Step 2: Open the Project Folder

cd M606A-Machine-Learning

## Step 3: Install Required Libraries

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

## Step 4: Prepare the Dataset

Download the dataset from Kaggle and place the CSV file in the project directory.

The expected filename is:

House Price Prediction Dataset.csv

## Step 5: Open Jupyter Notebook

jupyter notebook

Open the project notebook:

House_Price_Prediction_project_report.ipynb

Run the notebook cells sequentially to reproduce the analysis and model evaluation.

## 📁 Project Files

The repository includes the following project deliverables:

House_Price_Prediction_project_report.ipynb – Jupyter Notebook containing the machine learning implementation and analysis.

House_Price_Prediction_Project_Report_WebConvertedToHTML.html – HTML version of the project report.

The dataset and supporting files should also be included in the repository if permitted by their licensing terms.

## ⚠️ Limitations

The dataset contains missing values.

The original dataset collection methodology and provenance are not independently verified.

Some potentially important property and neighbourhood characteristics are unavailable.

Initial baseline models achieved negative R² scores.

Further validation using additional housing datasets is recommended.

## 🔮 Future Improvements

Explore additional regression algorithms, including XGBoost.

Collect a larger and more representative housing dataset.

Investigate feature importance and feature selection.

Explore alternative preprocessing techniques.

Improve model performance through further hyperparameter optimization.

Validate predictions using independent housing datasets.

## 📚 References

Scikit-learn Documentation

Random Forest Regressor

Decision Tree Regressor

GridSearchCV Documentation

Pandas Documentation

NumPy Documentation

## 👨‍🎓 Author

### Manoj Kumar

Module: M606A – Machine Learning

Project: House Price Prediction

GitHub Repository: M606A Machine Learning
