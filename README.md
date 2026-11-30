# Employee Churn Predictor

A Streamlit dashboard that uses logistic regression to predict employee attrition from workforce data.

A beginner-friendly machine learning project with a Jupyter notebook for data analysis and model training, plus a Streamlit dashboard for making predictions.

## Features

- Exploratory data analysis and model training in `analysis.ipynb`
- Logistic regression churn prediction model
- Interactive Streamlit dashboard
- Attrition probability and downloadable prediction results

## Project files

- `app.py` — Streamlit application
- `analysis.ipynb` — Data analysis and model training
- `churn_model.pkl` — Saved machine learning model
- `employee_data.csv` — Employee dataset
- `requirements.txt` — Python dependencies

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Open the local URL shown by Streamlit, usually http://localhost:8501.

## Dataset
The project uses IBM-style employee attrition data, including demographic, compensation, job satisfaction, and employment history fields.

## Note
This project is for learning and demonstration purposes. Predictions should not be used as the sole basis for employment decisions.
