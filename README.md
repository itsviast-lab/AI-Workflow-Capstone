Project Overview
This service ingests raw transactional invoice data, engineers time-series features, compares multiple forecasting models against a baseline, and exposes the trained models through a containerized Flask REST API. It includes automated performance monitoring, drift detection, and isolated unit testing.

Peer Review Compliance Summary
All 12 peer review requirements are met:

API Unit Tests: Covered by 8 tests in unittests/ApiTests.py checking /health, /predict, /train, /logs, and /monitoring.

Model Unit Tests: Covered by 6 tests in unittests/ModelTests.py validating training, loading, prediction, feature engineering, and cross-validation.

Logging Unit Tests: Covered by 3 tests in unittests/LoggerTests.py checking audit logs and schema integrity.

Single-Script Test Runner: Running run-tests.py (python run-tests.py) executes all 17 tests with a 100% pass rate.

Performance Monitoring: monitoring.py and the GET /monitoring endpoint track RMSE degradation and detect feature drift using Kolmogorov-Smirnov tests and Wasserstein distance.

Test Isolation: Passing test=True directs test runs to write solely to logs/ (logs/*-test.log) and models/ (models/test-model-*.joblib), keeping production files untouched.

API Functionality: POST /predict in app.py supports both combined forecasts ("country": "all") and specific markets (such as "united_kingdom" or "germany").

Automated Data Ingestion: data_ingestion.py provides both callable functions (fetch_data(), convert_to_ts(), ingest_data()) and a standalone CLI script.

Multiple Model Comparison: Four models were evaluated using TimeSeriesSplit cross-validation in notebooks/model_comparison.ipynb: Historical Mean (Baseline), Ridge Regression, Random Forest Regressor, and Gradient Boosting Regressor.

EDA Visualizations: Revenue distributions, daily trends, and day-of-week seasonality plots are saved in reports/figures/ and notebooks/eda.ipynb.

Docker Containerization: Dockerfile packages and serves the API on port 8080, with all unit tests verified inside the container.

Baseline Comparison Visuals: Comparison charts reports/figures/model_comparison_metrics.png and reports/figures/model_actual_vs_predicted_baseline_comparison.png contrast the candidate models' metrics and predictions directly against the baseline.

Key Results
Exploratory analysis identified the United Kingdom, Germany, EIRE, France, and Spain as the top revenue drivers, with clear weekend purchasing spikes. During cross-validation, the Random Forest and Gradient Boosting models reduced Root Mean Squared Error (RMSE) by over 35% compared to the historical mean baseline.

Project Structure
The repository is organized into core scripts (app.py, model.py, data_ingestion.py, logger.py, monitoring.py), configuration files (Dockerfile, requirements.txt, run-tests.py), Jupyter notebooks (notebooks/), unit tests (unittests/), data folders (data/cs-train/, data/cs-production/, data/processed/), saved models (models/), audit logs (logs/), and generated plots (reports/figures/).

How to Run
Run all unit tests:
Execute run-tests.py via python run-tests.py to run all 17 tests across logging, modeling, and API layers in about 3 seconds.

Run the API locally:
Start the server with python app.py (app.py). You can then send POST requests to /predict with a country and target_date, POST to /train to retrain models, or send GET requests to /monitoring?country=all and /health to inspect drift and service status.

Run with Docker:
Build the image from Dockerfile using docker build -t ai-workflow-capstone:latest . and start the container with docker run -d -p 8080:8080 --name ai-workflow-service ai-workflow-capstone:latest. To run the test suite inside the container, use docker run --rm ai-workflow-capstone:latest python run-tests.py.

Run automated data ingestion:
Execute data_ingestion.py via python data_ingestion.py --data-dir data/cs-train --output-dir data/processed to validate raw JSON invoices and generate lag and rolling-window features.
