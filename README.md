# Customer Churn Prediction

## Overview

This repository contains a complete telecom customer churn prediction project. It demonstrates how to analyze customer data, prepare it for modeling, and build a classification model to predict which customers are likely to leave the service.

The goal is to provide a practical solution for telecom operators to understand churn drivers, identify high-risk customers, and support retention decisions with explainable machine learning.

## Project Highlights

- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Churn classification modeling
- Feature importance and explainability
- Professional project documentation and GitHub setup

## Dataset

The project uses the following dataset:

- `telco_churn.csv`

This dataset includes customer and account information, such as:

- Customer demographics
- Service subscriptions and contract details
- Billing and payment information
- Churn status (`Churn`)

## Installation

### Requirements

- Python 3.8 or later
- pip

### Setup

```bash
cd f:\customer-churn-prediction
python -m venv .venv
.venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

## Usage

### Run the analysis notebook

Open the notebook and execute it step by step to reproduce the analysis:

```bash
jupyter notebook Ahmed_Magdy_Customer_Churn_Prediction.ipynb.ipynb
```

### Optional: Run a web app

If you add a Streamlit app file, you can run it with:

```bash
streamlit run streamlit_app.py
```

## Project Structure

```
customer-churn-prediction/
│
├── Ahmed_Magdy_Customer_Churn_Prediction.ipynb.ipynb  # Main analysis notebook
├── telco_churn.csv                                    # Dataset file
├── requirements.txt                                   # Python dependencies
├── README.md                                          # Project documentation
├── CONTRIBUTING.md                                    # Contribution guidelines
├── LICENSE                                            # Project license
├── .gitignore                                         # Git ignore rules
└── .github/                                           # GitHub configuration and workflows
```

## Key Insights

- Month-to-month contracts are the highest risk for churn
- Fiber optic internet customers show higher churn rates
- New customers with lower tenure are more likely to churn
- Higher monthly charges are associated with greater churn risk
- Add-on services like tech support and online security help reduce churn

## Notes

- Avoid committing large dataset copies or trained model files to keep the repository clean.
- Consider adding a `streamlit_app.py` file or a `src/` package for production-ready code.

## Contributing

To contribute:

1. Fork the repository
2. Create a new branch
3. Make your changes and commit them
4. Push your branch and open a pull request

## Author

**Ahmed Magdy**

- GitHub: [@Ahme281](https://github.com/Ahme281)

---

*This README has been updated for clarity, professionalism, and readability.*
