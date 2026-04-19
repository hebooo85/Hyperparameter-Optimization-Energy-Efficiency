# ⚡ Hyperparameter Optimization — Energy Efficiency Prediction

> 📚 INFO-6154: Machine Learning Optimization Strategies | Fanshawe College

## Overview
Deep learning regression for predicting building heating load using the UCI 
Energy Efficiency Dataset. Compares Random Search vs Bayesian Optimization 
(Optuna) with SHAP explainability.

## 📊 Results

| Method | MAE | RMSE | R² | Time (s) |
|--------|-----|------|----|----------|
| Baseline (No Tuning) | 0.6759 | 0.9517 | 0.9908 | 46.3 |
| Random Search | 0.5052 | 0.7169 | 0.9948 | 311.6 |
| **Bayesian Optimization** | **0.4093** | **0.5738** | **0.9966** | 401.2 |

✅ Bayesian Optimization achieved **39.4% MAE improvement** over baseline

## 🔬 Key Findings
- **Best method:** Bayesian Optimization (Optuna TPE sampler)
- **Most important feature:** Overall Height (via SHAP analysis)
- **Best config:** lr=0.000549, units=256, dropout=0.00075, batch=16, layers=3

## 🛠️ Tech Stack
Python • TensorFlow/Keras • Optuna • SHAP • Scikit-learn • NumPy • Matplotlib

## 📦 Dataset
UCI Energy Efficiency — 768 samples, 8 architectural features

## 🚀 Getting Started
Open in Google Colab and switch to T4 GPU:
`Runtime → Change runtime type → T4 GPU`
