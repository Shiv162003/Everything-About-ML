<p align="center">
  <img src="docs/images/banner.png" alt="Everything about ML" width="100%">
</p>

<p align="center">
  <b>A practical, plain-English guide to the machine learning life cycle.</b><br>
  One notebook per topic. Short explanations first, then code you can copy into your own project.
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/Shiv162003/Everything_about_ml-?style=flat&color=yellow" alt="GitHub stars">
  <img src="https://img.shields.io/badge/notebooks-14-blue" alt="14 notebooks">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/scikit--learn-models-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

<p align="center">
  <a href="#the-life-cycle">The life cycle</a> ·
  <a href="#which-model-should-i-use">Which model?</a> ·
  <a href="#all-notebooks">All notebooks</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#whats-next">What's next</a>
</p>

---

## Why this repo

Most tutorials teach one algorithm at a time. Real projects start long before the model and go on long after it. This repo follows a project from the first conversation with a stakeholder to choosing and evaluating a model, and answers the two questions you keep asking along the way:

- **What do I do next?**
- **Which code do I use for it?**

## The life cycle

<p align="center">
  <img src="docs/images/lifecycle.png" alt="The 11 stages of the machine learning life cycle" width="560">
</p>

| # | Stage | What it means | Guide |
|:-:|---|---|:-:|
| 1 | Understand business requirements | Define the problem and what success looks like | [Read](1st-Understand%20Business%20Requirements/readme.md) |
| 2 | Data acquisition | Pull data from files, SQL databases, Spark or the web | [6 notebooks](#2-data-acquisition) |
| 3 | Data preparation | Clean the data and understand its shape | [1 notebook](#3-data-preparation) |
| 4 | Exploratory data analysis | Plot the data, test ideas, slice and dice | [First steps](SML-models/1st-step.ipynb) |
| 5 | Modelling and evaluation | Build models and check how well they work | [6 notebooks](#5-modelling-and-evaluation) |
| 6 | Communicate results | Explain the findings and how to use the model | Coming next |
| 7 | Deployment | Put the model into production | Coming next |
| 8 | Real-world testing | A/B test the model with real users | Coming next |
| 9 | Business buy-in | Make sure stakeholders understand and support it | Coming next |
| 10 | Operations | Monitor, retrain and handle failures | Coming next |
| 11 | Optimisation | Add data and features, improve the code | Coming next |

## Which model should I use?

<p align="center">
  <img src="docs/images/model_gallery.png" alt="How each model fits data: linear, polynomial and logistic regression, Naive Bayes, decision tree and SVM" width="100%">
</p>

| If your problem looks like this | Start with | Notebook |
|---|---|---|
| Predict a number, and the relationship is roughly a straight line | **Linear regression** | [Open](SML-models/basic%20regression/Model-1--linear-polynomial-logistic_regression%20_.ipynb) |
| Predict a number, but the data curves | **Polynomial regression** | [Open](SML-models/basic%20regression/Model-1--linear-polynomial-logistic_regression%20_.ipynb) |
| Yes or no answer (spam or not, pass or fail) | **Logistic regression** | [Open](SML-models/basic%20regression/Model-1--linear-polynomial-logistic_regression%20_.ipynb) |
| Text classification, large data, mostly independent features | **Naive Bayes** | [Open](SML-models/NaiveBayes/Model-2-Naive%20Bayes.ipynb) |
| Non-linear data, mixed data types, and you need to explain the model | **Decision tree** | [Open](SML-models/Decision-Trees/Model-3-Decision%20-Trees.ipynb) |
| Complex boundaries, or many features compared with samples | **Support vector machine** | [Open](SML-models/Support-vector-Machine/SMS(classifier%20and%20SVR).ipynb) |

Then measure it with the right metric: [evaluation metrics for regression and classification](Model-Evaluation_Matrix_for_both_regression_and_classification.ipynb).

<sub>The charts above are illustrations made with small sample datasets, to show how each model draws its line or boundary.</sub>

## All notebooks

### Start here
| Notebook | Covers |
|---|---|
| [ML libraries](Stepup%20Instructions/Ml-libraries.ipynb) | What to install and which imports to use for each model |

### 1. Understand business requirements
| Guide | Covers |
|---|---|
| [Business requirements](1st-Understand%20Business%20Requirements/readme.md) | Talking to stakeholders, turning a business problem into a data science problem, constraints, how success is measured |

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
<p align="center">
  <img src="docs/images/distributions.png" alt="Normal, right-skewed, uniform and bimodal distributions" width="100%">
</p>

| Notebook | Covers |
|---|---|
| [Data distributions](Data%20Preparation/About%20data-distributions.ipynb) | Normal, skewed, uniform and bimodal data, how to spot each and where they show up |

### 5. Modelling and evaluation
| Notebook | Covers |
|---|---|
| [First steps](SML-models/1st-step.ipynb) | Classification or regression, encoding categorical data, EDA, removing correlated features, dimensionality reduction |
| [Linear, polynomial and logistic regression](SML-models/basic%20regression/Model-1--linear-polynomial-logistic_regression%20_.ipynb) | When to use each, the data they need, worked examples with plots |
| [Naive Bayes](SML-models/NaiveBayes/Model-2-Naive%20Bayes.ipynb) | Gaussian, multinomial and Bernoulli variants, with text examples |
| [Decision trees](SML-models/Decision-Trees/Model-3-Decision%20-Trees.ipynb) | Classification and regression trees, how data shape affects them, tree plots |
| [Support vector machines](SML-models/Support-vector-Machine/SMS(classifier%20and%20SVR).ipynb) | SVC and SVR, kernels, preprocessing, grid search for tuning |
| [Evaluation metrics](Model-Evaluation_Matrix_for_both_regression_and_classification.ipynb) | Accuracy, precision, recall, F1, ROC-AUC, confusion matrix, MAE, MSE, RMSE, R² |

## Get started

```bash
git clone https://github.com/Shiv162003/Everything_about_ml-.git
cd Everything_about_ml-
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open the notebook for the stage you are on and copy the snippet you need. The Spark, SQL, PDF and Selenium notebooks also need `pyspark`, `sqlalchemy`, `pymupdf` and `selenium`.

## What's next

- [ ] Stage 6: communicating results to non-technical people
- [ ] Stage 7: deploying a model as an API or a Streamlit app
- [ ] Stages 8 to 11: A/B testing, monitoring, retraining and optimisation
- [ ] More models: random forests, gradient boosting, k-means clustering

## Contributing

Found a mistake, or want to add a topic? Open an issue or a pull request. If this guide helped you, a star helps other learners find it.
