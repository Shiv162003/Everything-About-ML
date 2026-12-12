<h1 align="center">Everything about ML</h1>

<p align="center">
  A practical, step-by-step guide to the machine learning life cycle, from the business question to choosing and evaluating a model.<br>
  Short explanations, ready-to-copy Python snippets, and one notebook per topic.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/scikit--learn-models-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

---

## Who this is for

Anyone starting out in data science who wants one place that answers "what do I do next, and which code do I use?" Each notebook explains a topic in plain words, then gives code you can copy into your own project.

## The life cycle

```mermaid
flowchart LR
    A[1. Business<br/>requirements] --> B[2. Data<br/>acquisition]
    B --> C[3. Data<br/>preparation]
    C --> D[4. EDA]
    D --> E[5. Modelling and<br/>evaluation]
    E --> F[6. Communicate<br/>results]
    F --> G[7. Deploy]
    G --> H[8. Real-world<br/>testing]
    H --> I[9. Business<br/>buy-in]
    I --> J[10. Operations]
    J --> K[11. Optimisation]
    K -.-> E
```

| Stage | What it means |
|---|---|
| 1. Understand business requirements | Define the problem and what success looks like |
| 2. Data acquisition | Pull data from files, SQL databases, Spark, Hadoop or the web |
| 3. Data preparation | Clean and preprocess the data |
| 4. Exploratory data analysis | Plot the data, test hypotheses, slice and dice |
| 5. Modelling, evaluation and interpretation | Build models and check how well they work |
| 6. Communicate results | A short summary of findings and how to use the model |
| 7. Deployment | Put the model into production |
| 8. Real-world testing | A/B test the model with real users |
| 9. Customer and business buy-in | Make sure stakeholders understand and support it |
| 10. Operations | Monitor, retrain and handle failures |
| 11. Optimisation | Add data, add features, improve the code |

## What's inside

### Start here
| Notebook | Covers |
|---|---|
| [ML libraries](Stepup%20Instructions/Ml-libraries.ipynb) | What to install and which imports to use for each model |

### 1. Understand business requirements
| Guide | Covers |
|---|---|
| [Business requirements](1st-Understand%20Business%20Requirements/readme.md) | Talking to stakeholders, framing a business problem as a data science problem, constraints, success measures |

### 2. Data acquisition
| Notebook | Covers |
|---|---|
| [CSV and XLSM files](2nd-Data%20Acquisition/csv%20xlsm%20.ipynb) | Delimiters, missing values, reading in chunks, Excel files with macros |
| [JSON files](2nd-Data%20Acquisition/json-handling.ipynb) | Flat and nested JSON, normalising with pandas |
| [SQL databases](2nd-Data%20Acquisition/SQL%20data%20retreval.ipynb) | SQLite, MySQL and PostgreSQL into a pandas DataFrame |
| [Apache Spark](2nd-Data%20Acquisition/Spark.ipynb) | What Spark is, starting a session, loading and transforming data with PySpark |
| [PDFs as input](2nd-Data%20Acquisition/Pdfs_As_input.ipynb) | How a PDF is built, reading it with PyMuPDF, turning pages into images |
| [Web scraping with Selenium](2nd-Data%20Acquisition/selenium_basics.ipynb) | Opening pages, finding elements, reading table rows |

### 3. Data preparation
| Notebook | Covers |
|---|---|
| [Data distributions](Data%20Preparation/About%20data-distributions.ipynb) | Normal, skewed, uniform and bimodal data, with plots and where each shows up |

### 5. Modelling and evaluation
| Notebook | Covers |
|---|---|
| [First steps](SML-models/1st-step.ipynb) | Classification or regression, encoding categorical data, EDA, removing correlated features, dimensionality reduction |
| [Linear, polynomial and logistic regression](SML-models/basic%20regression/Model-1--linear-polynomial-logistic_regression%20_.ipynb) | When to use each, the data they need, worked examples with plots |
| [Naive Bayes](SML-models/NaiveBayes/Model-2-Naive%20Bayes.ipynb) | Gaussian, multinomial and Bernoulli variants, with text examples |
| [Decision trees](SML-models/Decision-Trees/Model-3-Decision%20-Trees.ipynb) | Classification and regression trees, how data shape affects them, tree plots |
| [Support vector machines](SML-models/Support-vector-Machine/SMS(classifier%20and%20SVR).ipynb) | SVC and SVR, kernels, preprocessing, grid search for tuning |
| [Evaluation metrics](Model-Evaluation_Matrix_for_both_regression_and_classification.ipynb) | Accuracy, precision, recall, F1, ROC-AUC, confusion matrix, MAE, MSE, RMSE, R² |

## How to use it

```bash
git clone https://github.com/Shiv162003/Everything_about_ml-.git
cd Everything_about_ml-
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open the notebook for the step you are on and copy the snippet you need. The Spark, SQL and Selenium notebooks need `pyspark`, `sqlalchemy` and `selenium` as well.

## Contributing

Found a mistake or want to add a topic? Open an issue or a pull request.
