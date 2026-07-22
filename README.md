# 🛍️ Shoppers Intent Prediction - End-to-End MLOps Pipeline

An end-to-end MLOps project that predicts whether an online shopper will purchase a product based on their browsing behavior. This project demonstrates a complete Machine Learning lifecycle, including ETL, Data Warehouse, Feature Engineering, Model Training, Experiment Tracking, Model Registry, API Development, Docker, Deployment, and Data Drift Monitoring.

---

# 📌 Project Overview

The objective of this project is to build a production-ready Machine Learning system that predicts customer purchase intent using the Online Shoppers Purchasing Intention dataset .

The project follows industry-standard MLOps practices by automating the complete ML workflow from data ingestion to deployment and monitoring.

---

# ✨ Key Features

- End-to-End MLOps Pipeline
- ETL Pipeline
- PostgreSQL Data Warehouse
- Feature Engineering
- StandardScaler
- SelectKBest Feature Selection
- SMOTE for Class Balancing
- Hyperparameter Tuning (GridSearchCV)
- Random Forest
- XGBoost
- LightGBM
- MLflow Experiment Tracking
- MLflow Model Registry
- FastAPI REST API
- Docker Containerization
- Render Cloud Deployment
- Evidently AI Data Drift Monitoring
- GitHub Version Control
- CI/CD Ready Project Structure

---

# 🛠️ Tech Stack

| Category | Technologies |
|-----------|-------------|
| Programming | Python |
| Database | PostgreSQL |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost, LightGBM |
| Experiment Tracking | MLflow |
| Monitoring | Evidently AI |
| Backend | FastAPI |
| API Documentation | Swagger UI |
| Containerization | Docker |
| Deployment | Render |
| Version Control |  Git & GitHub |

---

# 🏗️ Project Architecture

```text
Dataset
   │
   ▼
ETL Pipeline
   │
   ▼
PostgreSQL Data Warehouse
   │
   ▼
Data Preprocessing
(StandardScaler + SelectKBest + SMOTE)
   │
   ▼
Model Training
(Random Forest / XGBoost / LightGBM)
   │
   ▼
Hyperparameter Tuning
   │
   ▼
MLflow Tracking & Model Registry
   │
   ▼
Best Model
   │
   ▼
FastAPI
   │
   ▼
Docker
   │
   ▼
Render Deployment
   │
   ▼
Evidently AI Drift Monitoring
```

---

# 📂 Project Structure

```text
shoppers-intent-mlops/
│
├── api/
├── data/
├── etl/
├── ml/
├── monitoring/
├── scheduler/
├── tests/
├── utils/
├── .github/
├── Dockerfile
├── requirements.txt
├── render.yaml
└── README.md
```
---

# ⚙️ Installation

## Clone the Repository

```bash
git clone https://github.com/YashJawlikar/shoppers-intent-mlops.git
```

```bash
cd shoppers-intent-mlops
```

---

## Create Virtual Environment

### Windows

```bash
python -m venv venv
```

Activate the virtual environment:

```bash
venv\Scripts\activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔐 Environment Variables

Create a `.env` file in the project root and configure the following variables:

```env
PG_USER=your_postgres_username
PG_PASSWORD=your_postgres_password
PG_HOST=localhost
PG_PORT=5432
PG_NAME=shoppers_dw

MODEL_PATH=./ml/model.pkl

MLFLOW_TRACKING_URI=sqlite:///mlflow.db
```

---

# 🚀 Running the Project

## Step 1 — Run ETL Pipeline

```bash
python etl/extract.py
python etl/transform.py
python etl/load.py
```

---

## Step 2 — Data Preprocessing

```bash
python ml/preprocess.py
```

---

## Step 3 — Train Models

```bash
python ml/train.py
```

This trains:

- Random Forest
- XGBoost
- LightGBM

The best model is selected automatically using **ROC-AUC Score**.

---

## Step 4 — Evaluate Model

```bash
python ml/evaluate.py
```

---

## Step 5 — Generate Predictions

```bash
python ml/predict.py
```

---

# 🌐 Run FastAPI

Start the API server:

```bash
uvicorn api.main:app --reload
```

API:

```
http://127.0.0.1:8000
```

Swagger Documentation:

```
http://127.0.0.1:8000/docs
```

ReDoc:

```
http://127.0.0.1:8000/redoc
```
---

# 🐳 Docker

Build the Docker image:

```bash
docker build -t shoppers-api .
```

Run the Docker container:

```bash
docker run -p 8000:8000 shoppers-api
```

The application will be available at:

```
http://localhost:8000
```

---

# 📊 Machine Learning Pipeline

The project follows a complete Machine Learning workflow:

1. Data Extraction
2. Data Transformation
3. Data Loading into PostgreSQL
4. Feature Scaling using StandardScaler
5. Feature Selection using SelectKBest
6. Handling Class Imbalance using SMOTE
7. Model Training
8. Hyperparameter Tuning using GridSearchCV
9. Best Model Selection
10. Model Evaluation
11. Model Serialization
12. Prediction Pipeline
13. FastAPI Deployment
14. Data Drift Monitoring

---

# 🤖 Models Used

The following Machine Learning models were trained and compared:

| Model | Purpose |
|--------|----------|
| Random Forest | Baseline Ensemble Model |
| XGBoost | Gradient Boosting |
| LightGBM | High Performance Gradient Boosting |

The best model is selected automatically based on the highest **ROC-AUC Score**.

---

# 📈 MLflow Experiment Tracking

MLflow is used for:

- Experiment Tracking
- Hyperparameter Logging
- Metric Logging
- Model Artifact Storage
- Best Model Registration

Tracked Metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

---

# 📉 Data Drift Monitoring

Data Drift is monitored using **Evidently AI**.

The monitoring pipeline generates an HTML report to compare:

- Reference Dataset
- Current Dataset

Generated Report:

```
monitoring/drift_report.html
```

---

# 🌐 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | / | Home Page |
| POST | /predict | Predict Purchase Intent |
| GET | /docs | Swagger UI |
| GET | /redoc | ReDoc Documentation |

---

# ☁️ Deployment

The application is deployed using:

- Render
- Docker
- GitHub

Deployment includes:

- FastAPI API
- Docker Container
- Production-ready configuration
---

# 📸 Project Screenshots

> Add screenshots of the following sections after completing the project.

### FastAPI Swagger UI

![Swagger UI](screenshots/swagger.png)

### MLflow Experiments

![MLflow](screenshots/mlflow.png)

### Data Drift Report

![Drift Report](screenshots/drift.png)

### Render Deployment

![Render](screenshots/render.png)

---

# 🚀 Future Improvements

Some enhancements that can be added in future versions:

- Airflow for Workflow Orchestration
- DVC for Dataset Versioning
- Kubernetes Deployment
- Prometheus & Grafana Monitoring
- Automated Retraining Pipeline
- Cloud Storage Integration (AWS S3)
- Feature Store Integration
- CI/CD Pipeline Improvements

---

# 🤝 Contributing

Contributions, issues, and feature requests are welcome.

If you'd like to improve this project:

1. Fork the repository
2. Create a new feature branch
3. Commit your changes
4. Open a Pull Request

---

# 📄 License

This project is licensed under the MIT License  .

---

# 👨‍💻 Author

**Yash Jawlikar**

- GitHub: https://github.com/YashJawlikar

---

⭐ If you found this project useful, consider giving it a Star on GitHub.
