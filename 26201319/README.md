# Machine Learning Laboratory Examination 2026 — Roll Number: 26201319

**M.Tech Artificial Intelligence (2026 Batch)**  
**Centre for Artificial Intelligence, NIT Jalandhar**

## Repository Structure

- **easy.ipynb** — Q1 (DS08: Iris Species): Multinomial-capable Logistic Regression using all four flower measurements. Evaluation using Macro-F1 score and classwise recall.

- **moderate.ipynb** — Q2 (DS01: Medical Cost Personal): OLS regression on log1p(charges) compared with OLS on untransformed charges. Both models are evaluated on the original scale. Includes an engineered age-squared feature.

- **hard.ipynb** — Q3 (DS04: Housing Prices): Implementation of Batch Gradient Descent using scaled area, bedrooms, bathrooms, and parking. Comparison of different learning rates and convergence with OLS.

- **requirements.txt** — Python package dependencies.
- **README.md** — Project information, dataset sources, setup, and execution instructions.

## Dataset Sources

The datasets are obtained from Kaggle:

**Q1 — DS08: Iris Species**

Dataset: Iris Dataset  
Link: https://www.kaggle.com/datasets/uciml/iris

**Q2 — DS01: Medical Cost Personal**

Dataset: Medical Cost Personal Dataset  
CSV file: insurance.csv  
Link: https://www.kaggle.com/datasets/mirichoi0218/insurance

**Q3 — DS04: Housing Prices**

Dataset: Housing Prices Dataset  
CSV file: Housing.csv  
Link: https://www.kaggle.com/datasets/yasserh/housing-prices-dataset

## Experiments and Objectives

### Q1: Iris Species Classification — Easy (20 Marks)

- Load and explore the Iris dataset.
- Use all four flower measurements as input features.
- Preprocess and standardize the measurements.
- Fit a multinomial-capable Logistic Regression model.
- Predict the three Iris species.
- Report Macro-F1 score and classwise recall.
- Visualize species distribution and classwise recall.

### Q2: Medical Cost Prediction — Moderate (35 Marks)

- Load and explore the Medical Cost Personal dataset.
- Preprocess numerical and categorical features.
- Engineer an age-squared feature.
- Fit OLS using the original charges.
- Fit another OLS model using log1p(charges).
- Convert log-transformed predictions back to the original scale.
- Compare both models using evaluation metrics on the original scale.
- Visualize and interpret prediction performance.

### Q3: Housing Price Prediction — Hard (45 Marks)

- Load and explore the Housing Prices dataset.
- Select area, bedrooms, bathrooms, and parking as input features.
- Scale the input features and training target if required.
- Implement Batch Gradient Descent.
- Compare different learning rates and their convergence.
- Fit OLS as a comparison model.
- Evaluate predictions on the original house-price scale.
- Visualize the loss and compare model performance.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## Execution Instructions

All three experiments are implemented and executed using Google Colab.

1. Open Google Colab: https://colab.research.google.com/
2. Open the required notebook (`easy.ipynb`, `moderate.ipynb`, or `hard.ipynb`).
3. Download the required dataset from its respective Kaggle link if needed.
4. Follow the dataset-loading instructions provided in the notebook.
5. Install the required libraries using:

   `!pip install -r requirements.txt`

6. Execute all notebook cells in order.
7. View the visualizations, evaluation metrics, and predictions.

## Submission Checklist

- Three executed Jupyter notebooks.
- README.md file.
- requirements.txt file.
- Dataset links included in the notebooks.
- EDA, preprocessing, model implementation, visualizations, evaluation metrics, and brief interpretation included in each notebook.

## Conclusion

This laboratory examination covers classification and regression techniques using three different datasets. It provides practical experience in data exploration, preprocessing, feature engineering, model implementation, performance evaluation, and visualization using Python.
