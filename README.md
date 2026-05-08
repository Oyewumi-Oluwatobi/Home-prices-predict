# House Price Prediction Web Application
**Machine Learning | Python | Flask | AWS EC2**

---

## Overview
An end-to-end machine learning project that predicts house prices based on property features. The project covers the full ML pipeline — from data preprocessing and model training to deployment as a live web application on **AWS EC2** cloud infrastructure.

---

## Live Demo
> Deployed on AWS EC2 — users can input property features and receive instant price predictions through a web interface built with Flask.

---

## Project Pipeline

```
Data Collection → Preprocessing → EDA → Model Training → Evaluation → Flask API → AWS EC2 Deployment
```

---

## Features
- Predicts house prices based on key property attributes
- Interactive web interface built with **Flask**
- Real-time predictions via REST API
- Scalable cloud deployment on **AWS EC2**

---

## Machine Learning Approach

### Data Preprocessing
- Handled missing values and outliers
- Applied feature engineering and normalization
- Train/test split for model evaluation

### Model
- **Algorithm:** Regression (scikit-learn)
- Evaluated using RMSE, MAE, and R² metrics
- Hyperparameter tuning for optimal performance

---

## Tech Stack
| Layer | Technology |
|-------|-----------|
| Language | Python |
| ML Library | Scikit-learn, Pandas, NumPy |
| Web Framework | Flask |
| Visualization | Matplotlib, Seaborn |
| Cloud | AWS EC2 |
| Environment | Jupyter Notebook |

---

## Deployment
The trained model was serialized and integrated into a **Flask web application**, then deployed on an **AWS EC2** instance for real-time access. The deployment demonstrates:
- End-to-end ML pipeline from training to production
- Cloud infrastructure setup and configuration
- Model serving via REST API

---

## Key Takeaways
- Gained hands-on experience deploying ML models to cloud infrastructure
- Built a production-ready web application serving real-time predictions
- Demonstrated full-stack ML capability from data wrangling to live deployment
