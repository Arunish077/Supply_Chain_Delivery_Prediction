# 📦 E-Commerce Shipment Delivery Prediction

## 📌 Project Overview

This project predicts whether an e-commerce shipment will be delivered on time using Machine Learning. The model is trained on historical shipment data containing customer information, shipment details, product information, discounts, and package weight.

A **Random Forest Classifier** is used to classify shipments into:

* **0** → Delivered on Time
* **1** → Delayed Delivery

---

## 🚀 Features

* Data preprocessing and cleaning
* Missing value analysis
* Categorical feature encoding using One-Hot Encoding
* Feature selection
* Train-Test Split
* Random Forest Classification
* Model evaluation using:

  * Accuracy Score
  * Confusion Matrix
  * Classification Report

---

## 📂 Dataset

The project uses the **Train.csv** dataset.

### Features

| Feature             | Description                        |
| ------------------- | ---------------------------------- |
| Warehouse_block     | Warehouse location                 |
| Mode_of_Shipment    | Shipment mode (Flight, Ship, Road) |
| Customer_care_calls | Number of customer care calls      |
| Customer_rating     | Customer rating                    |
| Cost_of_the_Product | Product cost                       |
| Prior_purchases     | Previous purchases by customer     |
| Product_importance  | Importance level of product        |
| Gender              | Customer gender                    |
| Discount_offered    | Discount provided                  |
| Weight_in_gms       | Weight of package                  |
| Reached.on.Time_Y.N | Target Variable                    |

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 📁 Project Structure

```
├── Train.csv
├── Shipment_Delivery_Prediction.ipynb
├── README.md
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/shipment-delivery-prediction.git
```

Move into the project folder:

```bash
cd shipment-delivery-prediction
```

Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## ▶️ Run the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Shipment_Delivery_Prediction.ipynb
```

Run all cells sequentially.

---

## 🧹 Data Preprocessing

The following preprocessing steps are performed:

* Removed unnecessary `ID` column
* Checked for missing values
* Converted categorical variables using One-Hot Encoding
* Split data into features (`X`) and target (`y`)
* Prepared the dataset for model training

---

## 🤖 Model

The project uses the **Random Forest Classifier**, an ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

---

## 📊 Model Evaluation

Performance is evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report

These metrics help assess the classification performance on unseen data.

---

## 📈 Future Improvements

* Hyperparameter tuning using GridSearchCV
* Cross-validation
* Feature importance analysis
* Compare with Logistic Regression, XGBoost, Decision Tree, and Support Vector Machine
* Build a web application using Flask or FastAPI
* Deploy the trained model on the cloud

---

## 📚 Libraries Used

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score
from sklearn.metrics import confusion_matrix
from sklearn.metrics import classification_report
```

---

## 👨‍💻 Author

**Arunish Shivam**

Computer Science Engineer | AI & Machine Learning Enthusiast

---

## ⭐ If you found this project useful, consider giving it a star on GitHub!
