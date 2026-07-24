# Customer Churn Prediction

## 📌 Project Overview

This project focuses on predicting customer churn using machine learning techniques. Customer churn refers to customers who stop using a company's services. By analyzing customer information, we build predictive models that help businesses identify customers who are likely to leave.

The dataset used is `Churn_Modelling.csv`.

---

## 📂 Dataset

The dataset contains customer information such as:

- Customer ID
- Credit Score
- Geography
- Gender
- Age
- Tenure
- Balance
- Number of Products
- Has Credit Card
- Is Active Member
- Estimated Salary
- Exited (Target Variable)

**Target Variable**
- `Exited`
  - 0 → Customer stays
  - 1 → Customer leaves

---

## 📁 Project Structure

```
Customer-Churn-Prediction/
│
├── Churn_Modelling.csv
├── churn_prediction.ipynb
├── README.md
├── requirements.txt
└── models/
```

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Workflow

1. Load Dataset
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Prediction

---

## 🤖 Machine Learning Models

Some commonly used models include:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine
- K-Nearest Neighbors
- XGBoost (Optional)

---

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/customer-churn-prediction.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook

```bash
jupyter notebook
```

---

## ▶️ Usage

1. Place `Churn_Modelling.csv` inside the project folder.
2. Open the notebook.
3. Run all cells.
4. View model performance.
5. Predict customer churn for new data.

---

## 📌 Sample Output

```
Accuracy: 86%

Confusion Matrix

[[1530   65]
 [ 210  195]]
```

---

## 📚 Libraries Required

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
```

Install them using

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 📌 Future Improvements

- Hyperparameter tuning
- Feature selection
- Deep Learning models
- Model deployment using Flask/Streamlit
- Real-time prediction API

---

## 👨‍💻 Author

Your Name

---

## 📜 License

This project is licensed under the MIT License.# Customer_Churn_Prediction
This repository presents an end-to-end solution for customer churn prediction, helping businesses detect at-risk customers early. Models are trained and assessed to deliver reliable churn risk scoring and support targeted retention strategies.
