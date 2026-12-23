
# URL Phishing Detection

## Objective

Build a machine learning classification model to identify whether a URL is legitimate or phishing based on its numerical characteristics.

Phishing websites often use deceptive URLs to trick users into sharing sensitive information. This project explores how machine learning can help distinguish between legitimate and malicious URLs.

## Dataset

**URL-Phish Version 2**

The dataset contains approximately 116,600 URLs:
- 100,000 legitimate URLs
- 16,600 phishing URLs
- 22 numerical features describing URL characteristics

Dataset format: CSV

## Project Workflow

### 1. Data Exploration
- Examined the dataset structure and feature distributions.
- Analysed the distribution of legitimate and phishing URLs.
- Investigated class imbalance.
- Checked for missing values and duplicate records.

### 2. Data Preprocessing
- Handled missing values where applicable.
- Prepared numerical features for model training.
- Explored feature standardisation for algorithms sensitive to feature scales.
- Considered stratified data splitting to preserve class distribution.

### 3. Model Development

Machine learning algorithms explored for this classification problem include:

- Logistic Regression
- Decision Tree
- Random Forest
- Linear Support Vector Machine (LinearSVC)
- Gradient Boosting

### 4. Model Evaluation

The following metrics are relevant for evaluating phishing detection:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Recall is particularly important because failing to identify a phishing URL can expose users to security risks.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Key Learning Areas

- Binary classification
- Exploratory Data Analysis
- Data preprocessing
- Feature scaling
- Handling imbalanced datasets
- Comparing machine learning algorithms
- Classification model evaluation

## Future Improvements

- Experiment with advanced ensemble models.
- Perform feature importance analysis.
- Explore methods to improve phishing detection recall.
- Evaluate model performance on previously unseen URLs.
