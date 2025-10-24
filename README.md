# SONAR Rock vs. Mine Prediction

This is a machine learning project that builds a logistic regression model to classify SONAR returns as either a **Rock (R)** or a **Mine (M)**.

## Project Overview

The goal is to distinguish between sonar signals bounced off a metal cylinder (a mine) and those bounced off a rock. The model is trained on a dataset of SONAR returns and uses logistic regression for classification.

### Dataset
The project uses the `sonar data.csv` dataset.
* It contains 208 rows (instances) and 61 columns.
* The first 60 columns represent the energy within specific frequency bands over time (values from 0 to 1).
* The 61st column is the label: 'R' for Rock or 'M' for Mine.
    * **Mines (M):** 111 instances
    * **Rocks (R):** 97 instances

### Model & Results

A **Logistic Regression** model from `scikit-learn` was used.
* The data was split into a 90% training set and a 10% test set.
* **Training Accuracy:** 83.4%
* **Test Accuracy:** 76.2%

### How to Use

1.  **Clone the repository:**
    ```sh
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    cd your-repository-name
    ```

2.  **Create a virtual environment (recommended):**
    ```sh
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required libraries:**
    ```sh
    pip install -r requirements.txt
    ```

4.  **Run the Jupyter Notebook:**
    ```sh
    jupyter notebook "SONAR Rock vs Mine Prediction with Python.ipynb"
    ```