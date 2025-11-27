# Titanic Data Cleaning, Outlier Detection, and Correlation Analysis

## 📁 Project Overview

This project involves data preprocessing and exploratory analysis using a Titanic dataset. The main goals of the project include:

- Handling missing values  
- Detecting and treating outliers  
- Encoding categorical variables  
- Performing correlation analysis  
- Visualizing important trends and relationships  

The project is implemented using Python in a Google Colab notebook.

---

## 📊 Dataset

This project uses a Titanic dataset file:  
**Filename**: `titanic.csv` (or your custom file)

If you are using your own version, make sure the dataset includes standard Titanic attributes such as:

- `Survived`  
- `Pclass`  
- `Sex`  
- `Age`  
- `SibSp`  
- `Parch`  
- `Fare`  
- `Embarked`

---

## 🔧 Key Steps in the Notebook

### 1. Data Cleaning
- Handled missing values for columns like `Age`, `Embarked`, and dropped `Cabin` if too sparse.
- Converted categorical variables (`Sex`, `Embarked`, etc.) using Label Encoding.

### 2. Outlier Detection
- Applied the **Interquartile Range (IQR)** method to identify outliers in numeric columns:
  - `Age`, `Fare`, `SibSp`, `Parch`

### 3. Outlier Handling
- Outliers were **capped** (not removed) using IQR bounds to retain dataset integrity.

### 4. Correlation Analysis
- Encoded necessary columns and computed pairwise correlation between numeric variables.
- Plotted a heatmap to visualize relationships between features and `Survived`.

### 5. Visualizations
- Histograms for Age and Fare  
- Box plots for outlier analysis  
- Correlation heatmap  
- Bar plots for survival comparison  

---

## 🖼️ Sample Visuals

- Age distribution histogram  
- Boxplot of Fare by Passenger Class  
- Correlation heatmap with numeric features  
- Survival rate comparison by Gender and Class  

---

## 📌 How to Use

1. Clone this repository or upload the notebook to your Google Drive.
2. Open the notebook in Google Colab.
3. Upload your own dataset file if it's different from `titanic.csv`.
4. Run the notebook to view cleaned data, outliers, and correlations.

---

## 📁 Files in This Repository

| File | Description |
|------|-------------|
| `titanic_analysis.ipynb` | Colab notebook with full workflow |
| `titanic.csv` | Titanic dataset (or your own CSV file) |
| `README.md` | Project description |

---

## 📈 Possible Extensions

- Add machine learning models (e.g., logistic regression for survival prediction)
- Use Seaborn or Plotly for interactive visualizations
- Deploy as a dashboard using Streamlit

---

## 🧠 Author

This project was created as part of Titanic data analysis practice for feature engineering and preprocessing.

Feel free to contribute, suggest improvements, or fork the project!

