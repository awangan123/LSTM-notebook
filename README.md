# 📊 LSTM Mediation Marketing Mix Modeling (MMM)

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)  
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://www.tensorflow.org/)  
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)  
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)]()  

---

## 📖 Overview

This repository provides an implementation of a **Long Short-Term Memory (LSTM)-based Mediation Model** for **Marketing Mix Modeling (MMM)**.  
It is designed to help businesses and data scientists evaluate the effectiveness of different marketing channels, quantify **direct and mediated effects**, and capture **carryover (lagged) effects** in marketing campaigns.

Unlike traditional linear MMM models, this approach leverages **deep learning (LSTMs)** to handle time-series dependencies and complex interactions across features.

---

## 🎯 Objectives

- 📌 Build an **LSTM model** to predict marketing outcomes.  
- 📌 Incorporate **mediation analysis** to separate direct and indirect effects.  
- 📌 Provide a **scalable pipeline** for preprocessing, training, and evaluation.  
- 📌 Visualize results (loss curves, actual vs. predicted, channel contribution).  

---

## ✨ Key Features

- ✅ **Deep Learning based** MMM using LSTMs.  
- ✅ Handles **time-series sequences** with customizable lookback windows.  
- ✅ **Mediation modeling** to analyze direct/indirect contributions.  
- ✅ **Scalable preprocessing** with feature scaling & sequence generation.  
- ✅ **Model evaluation & visualization** with plots for insights.  
- ✅ Works with **real-world marketing data**.  

---

## 🛠️ Tech Stack

- **Language**: Python (3.8+)  
- **Core Libraries**:
  - [NumPy](https://numpy.org/)  
  - [Pandas](https://pandas.pydata.org/)  
  - [Scikit-learn](https://scikit-learn.org/)  
  - [TensorFlow / Keras](https://www.tensorflow.org/)  
  - [Matplotlib](https://matplotlib.org/)  
  - [Seaborn](https://seaborn.pydata.org/)  

---

## 📦 Installation

Clone this repository:

```bash
git clone https://github.com/your-username/lstm-mediation-mmm.git
cd lstm-mediation-mmm
