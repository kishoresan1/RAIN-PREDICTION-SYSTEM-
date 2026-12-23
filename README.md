# Rain Prediction System

A machine learning web application that predicts whether it will **Rain** or **Not Rain** based on weather dataset features. Built using **Pandas** for data handling, **scikit-learn's Decision Tree Classifier** for binary classification, and **Gradio** for an interactive, user-friendly web interface.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Dataset](#dataset)
- [How It Works](#how-it-works)
- [Installation](#installation)
- [Usage](#usage)
- [Model Evaluation](#model-evaluation)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## Overview

Accurate rainfall prediction helps in planning daily activities, agriculture, and transportation. This project implements a complete supervised machine learning workflow—from loading and splitting historical weather data to training a **Decision Tree Classifier** and deploying it as an interactive **Gradio** web app where users can input weather parameters and get instant predictions.

---

## Features

- **Automated Data Preparation:** Loads weather records from CSV using `pandas` and cleanly separates input features (`x`) from the target label (`y = df["Rain"]`).
- **Decision Tree Classification:** Trains a `DecisionTreeClassifier` from `scikit-learn` to learn interpretable decision rules from weather conditions.
- **Train-Test Evaluation:** Splits the dataset via `train_test_split` and evaluates model performance using `accuracy_score`.
- **Interactive Web UI:** Powered by **Gradio**, allowing users to enter weather values and receive real-time rainfall predictions directly in the browser.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Data Manipulation** | `pandas` |
| **Machine Learning** | `scikit-learn` (`train_test_split`, `DecisionTreeClassifier`, `accuracy_score`) |
| **Web Interface** | `gradio` |
| **Environment** | Python / Google Colab |

---

## Dataset

The model is trained on `rain_prediction_dataset (1).csv`.

- **Features (`x`):** All weather-related columns obtained by dropping the target column (`df.drop("Rain", axis=1)`).
- **Target (`y`):** `Rain` column indicating whether rainfall occurred.

> **Note:** If you are running this project locally instead of Google Colab, update the file path in `pd.read_csv(...)` to match where the CSV file is saved on your machine.

---

## How It Works

1. **Load Dataset:** Reads the weather CSV file into a `pandas` DataFrame.
2. **Feature Selection:** Separates independent weather features (`x`) from the target variable (`y = df["Rain"]`).
3. **Train-Test Split:** Splits the data into training and testing subsets using `train_test_split`.
4. **Model Training:** Fits a `DecisionTreeClassifier` on the training data to capture non-linear weather patterns.
5. **Evaluation:** Predicts outcomes on the test set and computes accuracy using `accuracy_score`.
6. **Gradio Deployment:** Wraps the trained model in a **Gradio** interface for real-time user predictions.

---

## Installation

Install the required Python libraries:

```bash
pip install pandas scikit-learn gradio
