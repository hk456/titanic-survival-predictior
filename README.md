# Titanic Survival Prediction

![Python Version](https://img.shields.io/badge/Python-3.x-blue?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?style=flat-square)
![Numpy](https://img.shields.io/badge/Numpy-Numerical%20Computing-orange?style=flat-square)
![Scikit Learn](https://img.shields.io/badge/Scikit%20Learn-ML-red?style=flat-square)
![Project Status](https://img.shields.io/badge/Project-In%20Progress-yellow?style=flat-square)


> Predict whether a passenger survived the Titanic disaster using machine learning

---

## Table of Contents  
- [Titanic Survival Prediction](#titanic-survival-prediction)
  - [Table of Contents](#table-of-contents)
  - [Project Overview](#project-overview)
  - [Dataset](#dataset)
    - [Features](#features)
  - [Approach](#approach)

## Project Overview

The sinking of Titanic is one of the most infamous shipwrecks in history. In this project, I built a machine learning model to predict which passengers survived based on features like age, sex, passenger class, fare, and family size etc.

**Key Highlights:**
- [x] End-to-end ML pipeline (EDA -> Cleaning -> Modelling -> Evaluation)
- [ ] Achieved **[XX.X]%** accuracy on test set
- [ ] Feature engineering improved model performance by **X**
- [ ] [Optional: Deployed as a Streamlit web app]

---

## Dataset

The dataset is sourced from the [Seaborn library](https://seaborn.pydata.org/generated/seaborn.load_dataset.html), which is a cleaned version of the original Titanic dataset from Kaggle.

- **Total samples:** 891
- **Features:** 12 (including target)
- **Target variable:** `survived` (0 = Did Not Survive, 1 = Survived)

### Features
| Feature | Description |
| :--- | :--- |
| `pclass` | Passenger class (1st, 2nd, 3rd) |
| `sex` | Male / Female |
| `age` | Age in years |
| `sibsp` | # of siblings/spouses aboard |
| `parch` | # of parents/children aboard |
| `fare` | Passenger fare |
| `embarked` | Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton) |
| `family_size` | `sibsp + parch + 1` (engineered) |
| `title` | Extracted from name (engineered) |

---

## Approach 

The project follows a standard end-to-end machine learning pipline:

