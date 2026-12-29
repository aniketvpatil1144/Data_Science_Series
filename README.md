# 🤖 Data Science Series

**29 hand-drawn style PDF study notes · 252 pages** – a learning path from probability and experiments through machine learning, deep learning and LLMs to causal inference, MLOps and interviews.

The code in these notes was actually run (scikit-learn, statsmodels, XGBoost, LightGBM, SHAP, MLflow, Optuna, lifelines, fairlearn, PuLP) and the outputs shown are real. Business datasets are simulated with known true effects and labelled as simulated; classic datasets come bundled with scikit-learn. PyTorch, Hugging Face and hosted-LLM code is shown as you'd write it, not run.

## How to use

- Go stage by stage: each stage builds on the previous one.
- Click a note to read it in the browser, or use **Download raw file** to save the PDF.

## Learning path

### 1. Foundations

| # | Note | Pages | What it covers |
|---|---|---|---|
| 1 | [Data Science Foundations](./Data_Science_Foundations_Notes_Aniket_Patil.pdf) | 10 | What data scientists do, roles, the lifecycle, framing problems, baselines, train/validation/test splits, data leakage, pipelines, turning scores into business value, the skills map and interview questions |
| 2 | [Maths for Machine Learning](./Maths_for_Machine_Learning_Notes_Aniket_Patil.pdf) | 9 | Vectors, norms and similarity, matrices and linear models, the normal equation, eigenvectors, SVD and PCA, derivatives and gradients, gradient descent and learning rates, convexity and regularisation – all computed with NumPy |
| 3 | [Probability & Statistics for Data Science](./Probability_and_Statistics_for_Data_Science_Notes_Aniket_Patil.pdf) | 9 | Distributions, Bayes' rule and base rates, the central limit theorem, confidence intervals and the bootstrap, hypothesis tests and power, maximum likelihood and Bayesian updating, and interview questions |

### 2. Data

| # | Note | Pages | What it covers |
|---|---|---|---|
| 4 | [EDA & Visualisation for Data Science](./EDA_and_Visualisation_Notes_Aniket_Patil.pdf) | 8 | An EDA checklist, profiling, missing data types and outliers, distributions and skew, correlation and non-linear relationships, segments and Simpson's paradox, and explanatory charts – on a simulated orders dataset |
| 5 | [Feature Engineering](./Feature_Engineering_Notes_Aniket_Patil.pdf) | 8 | As-of dates and leakage, RFM and window aggregates, one-hot, ordinal and target encoding, log, binning and cyclical transforms, ColumnTransformer pipelines, feature selection with mutual information and permutation importance |
| 6 | [Experimentation & A/B Testing](./Experimentation_and_AB_Testing_Notes_Aniket_Patil.pdf) | 9 | Test design, primary and guardrail metrics, power and sample size, analysing a test with SRM checks, CUPED variance reduction, peeking and multiple testing, heterogeneous and long-term effects, and interview questions |

### 3. Core ML

| # | Note | Pages | What it covers |
|---|---|---|---|
| 7 | [Machine Learning Fundamentals](./Machine_Learning_Fundamentals_Notes_Aniket_Patil.pdf) | 8 | Types of ML and model families, overfitting and underfitting, the bias–variance trade-off measured, cross-validation and learning curves, regularisation, the scikit-learn workflow with grid search, and interview questions |
| 8 | [Regression Models](./Regression_Models_Notes_Aniket_Patil.pdf) | 8 | OLS and interpreting coefficients, interactions, residual diagnostics, robust standard errors and VIF, ridge, lasso and elastic net, log targets and Poisson regression, quantile regression and regression metrics |
| 9 | [Classification Models](./Classification_Models_Notes_Aniket_Patil.pdf) | 9 | Logistic regression and odds ratios, confusion matrices, precision, recall and F1, ROC and PR curves, cost-based thresholds, class imbalance, calibration, comparing classifiers and multiclass metrics – on a simulated fraud dataset |
| 10 | [Trees, Random Forests & Boosting](./Trees_Random_Forests_and_Boosting_Notes_Aniket_Patil.pdf) | 7 | Decision trees and splits, random forests and out-of-bag scores, gradient boosting with early stopping, XGBoost, LightGBM and CatBoost, feature importance and its traps, and interview questions |

### 4. Beyond the basics

| # | Note | Pages | What it covers |
|---|---|---|---|
| 11 | [Unsupervised Learning](./Unsupervised_Learning_Notes_Aniket_Patil.pdf) | 8 | Clustering with k-means and choosing k, profiling and naming segments, DBSCAN, Gaussian mixtures and hierarchical clustering, PCA vs t-SNE, market basket analysis with support, confidence and lift |
| 12 | [Model Evaluation & Tuning](./Model_Evaluation_and_Tuning_Notes_Aniket_Patil.pdf) | 8 | Deployment-like splits, random vs time-based validation and backtests, business-aligned metrics like precision@k, paired bootstrap model comparison, Optuna tuning, sliced evaluation and error analysis |
| 13 | [Model Interpretability](./Model_Interpretability_Notes_Aniket_Patil.pdf) | 7 | Why explanations matter, SHAP values and their additivity, local reason codes and waterfalls, partial dependence and interactions, interpretable-by-design scorecards and monotonic constraints |

### 5. Specialised models

| # | Note | Pages | What it covers |
|---|---|---|---|
| 14 | [Time Series Forecasting](./Time_Series_Forecasting_Notes_Aniket_Patil.pdf) | 8 | Decomposition and stationarity, naive and seasonal-naive baselines, rolling-origin backtests and WAPE, ETS and SARIMAX with promotions, LightGBM with lag features, prediction intervals and practical demand forecasting issues |
| 15 | [Recommender Systems](./Recommender_Systems_Notes_Aniket_Patil.pdf) | 7 | Popularity, content-based and collaborative filtering, implicit feedback, leave-last-out evaluation with precision@k and NDCG, item-item similarity, matrix factorisation, cold start and production recommender architecture |
| 16 | [Anomaly Detection](./Anomaly_Detection_Notes_Aniket_Patil.pdf) | 7 | Point, contextual and metric anomalies, robust MAD rules, isolation forest and LOF, seasonal-baseline alerts for business metrics, evaluating with scarce labels and designing alerts people trust |

### 6. Deep learning & AI

| # | Note | Pages | What it covers |
|---|---|---|---|
| 17 | [Deep Learning Foundations](./Deep_Learning_Foundations_Notes_Aniket_Patil.pdf) | 8 | Architectures and when to use them, neurons and activations, a neural network with backpropagation written from scratch in NumPy, regularisation and early stopping, attention computed by hand, transfer learning and PyTorch patterns |
| 18 | [NLP for Data Science](./NLP_for_Data_Science_Notes_Aniket_Patil.pdf) | 7 | Text tasks, bag of words, TF-IDF and n-grams, text classification with interpretable coefficients, NMF topic modelling, LSA embeddings and semantic similarity, transformers and Hugging Face patterns |
| 19 | [LLMs for Data Scientists](./LLMs_for_Data_Scientists_Notes_Aniket_Patil.pdf) | 8 | How LLMs generate text, temperature and tokens, prompting for classification and extraction, Pydantic validation, evaluation harnesses, RAG retrieval, cost estimates, fine-tuning choices and risks |

### 7. Business science

| # | Note | Pages | What it covers |
|---|---|---|---|
| 20 | [Causal Inference](./Causal_Inference_Notes_Aniket_Patil.pdf) | 8 | Confounding and selection, potential outcomes and causal graphs, colliders, regression adjustment, propensity weighting and matching, difference-in-differences, regression discontinuity, instrumental variables and choosing a design |
| 21 | [Customer Models: Churn, CLV & Uplift](./Customer_Models_Churn_CLV_Uplift_Notes_Aniket_Patil.pdf) | 8 | Defining churn, survival analysis with Kaplan–Meier and Cox models, customer lifetime value and CLV/CAC, uplift modelling with a T-learner, uplift curves and campaign value |
| 22 | [Optimisation & Simulation](./Optimisation_and_Simulation_Notes_Aniket_Patil.pdf) | 8 | Linear programming for rider staffing, integer programming for dark-store location, price optimisation from elasticity, newsvendor inventory simulation and queueing simulation of capacity |

### 8. Production

| # | Note | Pages | What it covers |
|---|---|---|---|
| 23 | [MLOps for Data Scientists](./MLOps_for_Data_Scientists_Notes_Aniket_Patil.pdf) | 8 | The production ML lifecycle, experiment tracking and the model registry with MLflow, batch and real-time serving, testing ML systems, deployment strategies and reproducibility |
| 24 | [Model Monitoring & Drift](./Model_Monitoring_and_Drift_Notes_Aniket_Patil.pdf) | 7 | Kinds of drift, PSI and KS tests, a simulated year of production monitoring with gradual drift, a concept change and a pipeline bug, reading the signals, calibration gaps and retraining strategies |
| 25 | [Responsible AI](./Responsible_AI_Notes_Aniket_Patil.pdf) | 7 | Principles and regulations, fairness metrics with fairlearn, proxy effects, threshold-based mitigation, re-identification risk and differential privacy, model cards and pre-launch reviews |

### 9. Get hired

| # | Note | Pages | What it covers |
|---|---|---|---|
| 26 | [Data Science Case Studies](./Data_Science_Case_Studies_Notes_Aniket_Patil.pdf) | 8 | A case framework and five worked cases: a metric drop investigation, an experiment readout with guardrails, a churn programme business case, subscription sizing and dynamic delivery fees |
| 27 | [ML System Design](./ML_System_Design_Notes_Aniket_Patil.pdf) | 8 | A design framework, back-of-the-envelope sizing, and four worked designs – delivery ETA prediction, real-time fraud detection, quick-commerce recommendations and dark-store demand forecasting – plus trade-offs and a checklist |
| 28 | [Data Science Interview Guide](./Data_Science_Interview_Guide_Notes_Aniket_Patil.pdf) | 8 | Interview rounds and a 6-week plan, probability puzzles solved and simulated, statistics and experiment answers, ML rapid-fire with a from-scratch model, take-homes, STAR stories, resume bullets and portfolio projects |

### Bonus: Python toolkit

| # | Note | Pages | What it covers |
|---|---|---|---|
| 29 | [Python Data Libraries](./Python_Data_Libraries_Notes_Aniket_Patil.pdf) | 29 | NumPy, pandas, Matplotlib and Seaborn: arrays, tables, cleaning, groupby, joins, dates and charts, with real outputs – from the earlier quick-notes collection |

---

**Author:** Aniket Patil · Senior Data Analyst, Pune  
[Portfolio](https://aniketvpatil1144.github.io) · [LinkedIn](https://www.linkedin.com/in/aniket-v-patil) · [GitHub](https://github.com/aniketvpatil1144)

Other series: [📊 Data Analyst Series](https://github.com/aniketvpatil1144/Data_Analyst_Series) · [🛠️ Data Engineering Series](https://github.com/aniketvpatil1144/Data_Engineering_Series)

If these notes help you, a ⭐ on the repo is appreciated. Free to read and share for learning; please credit the author.
