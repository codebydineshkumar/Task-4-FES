Feature Encoding & Scaling - Task 4

📌 Objective

The objective of this task is to learn how to convert categorical data into numerical form and apply feature scaling techniques for improving Machine Learning model performance.

---

🛠️ Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

📂 Dataset Used

Adult Census Income Dataset

---

🚀 Steps Performed

1. Data Loading

Loaded the dataset using Pandas.

2. Data Exploration

Checked dataset structure, column types, and categorical features.

3. Label Encoding

Applied Label Encoding on ordinal categorical features.

4. One-Hot Encoding

Converted nominal categorical columns into numerical format using "pd.get_dummies()".

5. Dummy Variable Trap Handling

Used "drop_first=True" to avoid multicollinearity.

6. Feature Scaling

Applied:

- Standardization using "StandardScaler"
- Normalization using "MinMaxScaler"

7. Data Visualization

Compared data distribution before and after scaling using histograms.

---

📊 Concepts Learned

- Difference between Label Encoding and One-Hot Encoding
- Importance of Feature Scaling
- Standardization vs Normalization
- Dummy Variable Trap
- Preparing categorical data for Machine Learning models

---

📷 Screenshots

Screenshots of outputs and plots are included in the "screenshots" folder.

---

✅ Final Outcome

Successfully performed feature encoding and scaling techniques on the dataset and understood their importance in Machine Learning preprocessing.
