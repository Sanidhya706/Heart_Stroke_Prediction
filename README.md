# ❤️ Heart Stroke Prediction

A Machine Learning project that predicts the likelihood of a heart stroke/disease based on patient health metrics. This project covers the complete end-to-end ML pipeline—from Exploratory Data Analysis (EDA) and model comparison to deploying an interactive web application using **Streamlit**.

## 📌 Project Overview

Cardiovascular diseases are among the leading causes of mortality worldwide. Early detection can significantly improve patient outcomes. In this project, we analyze the `heart.csv` dataset, build and evaluate five different machine learning models, select the best-performing model (**Logistic Regression**), and deploy it as a user-friendly web interface.

## 🛠️ Tech Stack & Libraries

* **Data Manipulation & Analysis:** `NumPy`, `Pandas`
* **Data Visualization:** `Matplotlib`, `Seaborn`
* **Machine Learning & Preprocessing:** `Scikit-learn`
* **Model Serialization:** `Joblib`
* **Web Interface / Deployment:** `Streamlit`

## 🔄 Project Workflow

1. **Data Collection & Cleaning**

   * Loaded the `heart.csv` dataset.
   * Handled missing values, duplicates, and checked data types to ensure a clean dataset for analysis.
2. **Exploratory Data Analysis (EDA) & Visualization**

   * Explored feature distributions and relationships between health indicators and heart stroke risk using a variety of visualizations:

     * Bar Charts & Count Plots
     * Histograms & Distribution Plots
     * Box Plots & Violin Plots (for outlier detection and distribution comparison)
     * Correlation Heatmaps
3. **Feature Engineering & Preprocessing**

   * **Encoding:** Converted categorical variables into numerical format.
   * **Feature Scaling:** Standardized numerical features to ensure optimal model performance.
4. **Model Building & Evaluation**

   * Trained and tested **5 different machine learning models**:

     * **Logistic Regression**
     * **K-Nearest Neighbors (KNN)**
     * **Decision Tree**
     * **Support Vector Machine (SVM)**
     * **Naive Bayes**
   * Evaluated each model using comprehensive classification metrics:

     * Accuracy Score
     * Classification Report (Precision, Recall, F1-Score)
     * Confusion Matrix
   * **Best Model:** After comparing all five models, **Logistic Regression** achieved the best overall performance.
5. **Model Serialization**

   * Saved the trained Logistic Regression model and preprocessing objects (e.g., scaler/encoder) as `.pkl` files using `Joblib` from the Jupyter Notebook (`.ipynb`).
6. **Web Application Deployment**

   * Built an interactive web interface in `app.py` using **Streamlit**.
   * Connected the exported `.pkl` files to `app.py` to allow users to input patient details and receive real-time heart stroke predictions.

## 📂 Project Structure

```
├── heart.csv                  # Dataset
├── heart.ipynb                # Jupyter Notebook (EDA, Preprocessing, Training, Evaluation)
├── LogisticRegression.pkl     # Serialized Logistic Regression model (generated via Joblib)
├── scaler.pkl                 # Serialized Scaler/Preprocessor (generated via Joblib)
├── app.py                     # Streamlit web application
├── requirements.txt           # Project dependencies
└── README.md                  # Project documentation
```

*(Note: Update the `.pkl` and `.ipynb` filenames above if they differ in your repository.)*

## 🚀 Getting Started

### 1. Clone the Repository

```
git clone https://github.com/your-username/heart-stroke-prediction.git
cd heart-stroke-prediction
```

### 2. Install Dependencies

Make sure you have Python installed, then install the required libraries:

```
pip install numpy pandas matplotlib seaborn scikit-learn streamlit joblib
```

*(Or if you have a `requirements.txt` file: `pip install -r requirements.txt`)*

### 3. Run the Streamlit Web App

Launch the web interface by running:

```
streamlit run app.py
```

The application will open automatically in your default web browser.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit a pull request.

                           ```OR```

# Access the live app here (https://heartstrokeprediction-gjrcrpjwxvp4e3satrtlnx.streamlit.app/)
