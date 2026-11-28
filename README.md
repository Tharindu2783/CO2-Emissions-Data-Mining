<div align="center">

# 🌍 CO2 Emissions Data Mining & Prediction

### Machine Learning Framework for Global Carbon Emission Analysis & Classification

A Python-based data mining and machine learning project for analyzing historical global $CO_2$ emissions, exploring socioeconomic and energy-mix correlations, and classifying emission intensity levels using supervised learning.

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

</div>

---

## 📖 Table of Contents

1. [Overview](#-overview)
2. [Features](#-features)
3. [Built With](#-built-with)
4. [Dataset & Variables](#-dataset--variables)
5. [Getting Started](#-getting-started)
6. [Running the Notebook](#-running-the-notebook)
7. [Project Structure](#-project-structure)
8. [Model Evaluation & Findings](#-model-evaluation--findings)
9. [Future Enhancements](#-future-enhancements)
10. [Notes](#-notes)

---

## 📖 Overview

**CO2 Emissions Data Mining & Prediction** is a data science project (developed under *CMIS 3253 - Data Mining*) designed to investigate the primary macroeconomic, demographic, and energy-sector drivers behind global carbon dioxide emissions.

The project processes historical emission and electricity datasets, handles missing values, engineers custom categorical emission tiers (`Low CO2`, `Medium CO2`, `High CO2`), performs multi-variable correlation analysis, and trains a Random Forest Classifier to predict emission categories based on key energy and socioeconomic features.

---

## ✨ Features

### 🧹 Data Preprocessing & Engineering
- Clean raw emissions and electricity datasets (`real_electricity_dataset_with_nuclear.csv`) into structured formats (`cleaned_co2_dataset.csv`).
- Handle missing values using statistical imputation strategies.
- Perform custom discretization/binning on continuous $CO_2$ values to create multi-class target labels (`custom_binned_dataset.csv`).

### 📊 Exploratory Data Analysis (EDA)
- Generate comprehensive correlation matrices across 18 socioeconomic, fuel-type, and nuclear energy variables.
- Identify high-impact linear drivers of $CO_2$ emissions (e.g., GDP, primary energy consumption, population, and fossil fuel emissions).

### 🤖 Machine Learning Classification
- Train supervised classification models (Random Forest Classifier) using a selected 7-feature subset.
- Evaluate model performance using confusion matrices, precision, recall, and F1-scores across emission tiers.

### 📈 Data Visualization
- Visualize multi-variable correlation heatmaps and classification confusion matrices using Matplotlib and Seaborn.

---

## 🛠 Built With

| Technology / Library | Purpose |
|---|---|
| **Python 3.11+** | Core programming language |
| **Jupyter Notebook** | Interactive development and data exploration |
| **Pandas** | Data loading, cleaning, preprocessing, and binning |
| **NumPy** | Numerical operations and array processing |
| **Scikit-Learn** | Supervised machine learning modeling and evaluation |
| **Matplotlib** | Base plotting and figure customization |
| **Seaborn** | Statistical heatmaps (Correlation & Confusion Matrices) |

---

## 📡 Dataset & Variables

The datasets used and generated in this project include the following key attributes:

| Variable | Description |
|---|---|
| `co2` | Total annual carbon dioxide emissions (target variable for binning) |
| `co2_per_capita` / `co2_growth_prct` | Per-capita emissions and annual emission growth percentage |
| `gdp` | Gross Domestic Product representing national economic output |
| `population` | Total national population |
| `primary_energy_consumption` | Total primary energy demand across sectors |
| `coal_co2` / `oil_co2` / `gas_co2` / `cement_co2` | Source-specific $CO_2$ emissions by fuel/industrial type |
| `methane` / `nitrous_oxide` | Non-$CO_2$ greenhouse gas emission indicators |
| `nuclear_plants_operational` | Count of operational nuclear power plants |

---

## ⚙️ Getting Started

### Prerequisites

Ensure the following tools are installed on your system before running the project:

- Python 3.11 or higher
- Visual Studio Code (with **Python** and **Jupyter** extensions) or JupyterLab
- Git

### 1. Clone the Repository

```bash
git clone [https://github.com/Tharindu2783/CO2-Emissions-Data-Mining.git](https://github.com/Tharindu2783/CO2-Emissions-Data-Mining.git)
cd CO2-Emissions-Data-Mining
