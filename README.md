# Predictive-Modeling-for-Power-Plant-Energy-Output
Built and compared machine learning models in Python to predict power plant energy output from sensor data. The final Random Forest model achieved a Root Mean Squared Error of 3.25 MW on the test set, outperforming a Linear Regression baseline. Tech stack: Python, Scikit-learn, Pandas, Matplotlib.

# Predictive Modeling for Power Plant Energy Output

## Project Overview

This project demonstrates a complete machine learning workflow to predict the net hourly electrical energy output (PE) of a Combined Cycle Power Plant. Utilizing a dataset of hourly average ambient environmental readings from sensors at the plant, this repository showcases data preparation, model training, comparative evaluation, and interpretation. The final model accurately predicts energy output, providing valuable insights into the key factors driving power generation.

---

## Key Features

- **Data Exploration & Preparation:** Loading and inspecting the dataset using Pandas.
- **Model Training & Comparison:** Building and training two distinct regression models (Linear Regression and Random Forest) using Scikit-learn to establish a baseline and identify a higher-performing algorithm.
- **Performance Evaluation:** Quantifying model accuracy on an unseen test set using the Root Mean Squared Error (RMSE) metric.
- **Model Interpretation:** Extracting and visualizing feature importances from the final model to understand the key drivers of energy output.
- **Data Visualization:** Generating clear, publication-quality plots with Matplotlib and Seaborn to communicate results effectively.

---

## Dataset

The dataset contains 9,568 hourly average data points collected over a 6-year period (2006-2011). The features consist of hourly average ambient variables:
- **Ambient Temperature (AT)** in the range 1.81°C to 37.11°C
- **Ambient Pressure (AP)** in the range 992.89-1033.30 milibar
- **Relative Humidity (RH)** in the range 25.56% to 100.16%
- **Exhaust Vacuum (V)** in the range 25.36-81.56 cm Hg
- **Net hourly electrical energy output (PE)** in the range 420.26-495.76 MW **(Target Variable)**

**Source:** The dataset is provided by UCI Machine Learning Repository and has been used in several research papers.
* Pınar Tüfekci, Prediction of full load electrical power output of a base load operated combined cycle power plant using machine learning methods, International Journal of Electrical Power & Energy Systems, Volume 60, September 2014, Pages 126-140.
* Heysem Kaya, Pınar Tüfekci, Sadık Fikret Gürgen: Local and Global Learning Methods for Predicting Power of a Combined Gas & Steam Turbine, ICETCEE 2012.

---

## Results & Key Visuals

The Random Forest Regressor significantly outperformed the Linear Regression baseline, achieving a final **RMSE of 3.25 MW** on the test set, compared to the baseline's 4.50 MW.

### Model Performance Comparison
This chart clearly shows the superior performance (lower RMSE) of the Random Forest model.
![Model Performance Comparison](model_comparison.png)

### Final Model Accuracy
The scatter plot below demonstrates the high correlation between the actual energy output and the values predicted by the final Random Forest model on the unseen test data.
![Actual vs. Predicted Values](actual_vs_predicted.png)

### Feature Importance
The model identified Ambient Temperature (AT) and Exhaust Vacuum (V) as the most significant predictors of energy output.
![Feature Importance Chart](feature_importance.png)

---

## Technologies Used

- **Python 3.x**
- **Pandas:** For data manipulation and analysis.
- **Scikit-learn:** For data splitting, modeling, and evaluation.
- **Matplotlib & Seaborn:** For data visualization.

---

## How to Run This Project

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    cd your-repository-name
    ```
2.  **Create a `requirements.txt` file** and install dependencies. (A best practice is to run `pip freeze > requirements.txt` in your terminal to generate this file from your environment).
    ```bash
    pip install -r requirements.txt
    ```
3.  **Place the dataset** (`power_plant_data.csv`) in the root directory of the project.
4.  **Execute the script:**
    ```bash
    python predict_energy.py
    ```
    The script will print the evaluation results to the console and save all three visualizations as `.png` files in the project directory.

---

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.
