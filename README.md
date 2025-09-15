# 📘 Project Documentation  
## LSTM-Based Mediation for Marketing Mix Modeling (MMM)

---

## 🏢 Project Submission
- **Company**: Lifesight (Market Intelligence AI Startup)  
- **Assignment**: Marketing Mix Modeling with Deep Learning  
- **Project**: LSTM-Based Mediation Analysis in MMM  

---

## 📖 1. Introduction

Marketing Mix Modeling (MMM) is a widely used statistical approach to measure the impact of marketing activities (advertising, promotions, digital spend, etc.) on business outcomes (sales, conversions, etc.).  

Traditional MMM methods rely on regression-based models, but they struggle with **non-linearity**, **carryover effects**, and **interaction terms**.  

This project implements a **Long Short-Term Memory (LSTM) based deep learning model** for MMM, enhanced with **mediation analysis** to quantify **direct** and **indirect (mediated)** effects of marketing channels.  

---

## 🎯 2. Objectives

1. Build a **time-series model** using LSTM for marketing data.  
2. Capture **lagged effects** (carryover) in marketing spend.  
3. Perform **mediation analysis** to distinguish direct and indirect contributions.  
4. Provide **visualizations** and **metrics** to evaluate model performance.  

---

## 🏗️ 3. Methodology

### 3.1 Data Preprocessing
- Ensured chronological order of dataset.  
- Scaled features using **MinMaxScaler / StandardScaler**.  
- Generated **sliding window sequences** for LSTM training (`lookback`).  

### 3.2 Model Architecture
- Input: Time-series marketing spend features.  
- Layers:  
  - LSTM layer(s) (hidden units configurable).  
  - Dense layer for prediction output.  
- Loss function: Mean Squared Error (MSE).  
- Optimizer: Adam (configurable learning rate).  

### 3.3 Mediation Analysis
- Direct effect: Immediate impact of a marketing channel on outcome.  
- Indirect effect: Mediated impact through carryover effects & other variables.  
- Decomposition performed via analyzing LSTM hidden states & residuals.  

### 3.4 Training & Validation
- Training/validation split **chronologically** to avoid leakage.  
- Early stopping used to prevent overfitting.  
- Metrics tracked:  
  - Loss (MSE/MAE).  
  - R² score (model explanatory power).  

---

## 📊 4. Workflow

1. **Load Dataset**  
   - Marketing spends (channels: TV, Online Ads, Print, etc.).  
   - Business outcome (e.g., Sales).  

2. **Preprocessing**  
   - Scale data  
   - Generate sequences (`lookback = n timesteps`)  

3. **Model Training**  
   - Define LSTM architecture  
   - Train with optimizer & loss function  
   - Monitor validation performance  

4. **Evaluation**  
   - Compare predictions vs. actuals  
   - Plot training vs. validation loss  
   - Compute R²  

5. **Interpretation**  
   - Contribution analysis for each channel  
   - Mediation decomposition  

---

## 📈 5. Results & Outputs

### Model Outputs:
- **Training vs. Validation Loss**: Helps evaluate overfitting.  
- **Predicted vs. Actual Curves**: Shows time-series accuracy.  
- **Channel Contribution Plots**: Breaks down direct vs. mediated effects.  

### Example Results (placeholder — replace with your plots):
- Training Loss Curve  
- Actual vs. Predicted Sales Plot  
- Marketing Channel Attribution  

---

## ⚙️ 6. Configuration & Parameters

| Parameter      | Description                                   | Default |
|----------------|-----------------------------------------------|---------|
| `lookback`     | Time window (lag) for LSTM input sequences    | 30      |
| `batch_size`   | Training batch size                           | 32      |
| `epochs`       | Number of training epochs                     | 50      |
| `learning_rate`| Adam optimizer learning rate                  | 0.001   |
| `hidden_units` | LSTM hidden units                             | 64      |

---

## 🛠️ 7. Tech Stack

- **Python** (3.8+)  
- **Jupyter Notebook**  
- **Libraries**:  
  - `numpy`, `pandas` → Data handling  
  - `scikit-learn` → Scaling & metrics  
  - `tensorflow/keras` → Deep learning (LSTM)  
  - `matplotlib`, `seaborn` → Visualization  

---

## 📂 8. Repository Structure

