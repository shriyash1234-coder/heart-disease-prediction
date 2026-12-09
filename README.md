# Heart Disease Prediction (Logistic Regression)

Predicts whether a patient has heart disease from routine medical test results, and explains each prediction in an interactive Gradio web app.

## Problem
Heart disease is a leading cause of death, and early screening helps. Given a patient's age, blood pressure, cholesterol, ECG and exercise-test results, the model predicts **heart disease (1)** or **no heart disease (0)** with a risk probability.

## Dataset
- **UCI Cleveland Heart Disease** dataset: 303 patients, 13 medical features (`heart.csv`, with readable column names).
- 7 rows with missing values removed, leaving **296 patients**. Classes are roughly balanced (about 54% / 46%).

## Approach
1. Explore the data (distributions, how each feature differs between the two groups)
2. Clean missing values
3. 80/20 train/test split
4. Scale features with `StandardScaler` (fit on training data only, to avoid leakage)
5. Train a **Logistic Regression** model
6. Evaluate with accuracy, confusion matrix, precision/recall, ROC-AUC and 5-fold cross-validation
7. Interpret the model through its coefficients

## Results
| Metric | Score |
|---|---|
| Test accuracy | **86.7%** |
| ROC-AUC | **0.95** |
| 5-fold cross-validated accuracy | **84.8%** |
| Recall (heart disease) | 0.86 |
| Precision (heart disease) | 0.86 |

The strongest risk factors were the number of blocked major vessels, ST depression, exercise-induced chest pain and an abnormal thallium scan. A higher maximum heart rate lowered the predicted risk.

## Gradio app
The notebook ends with an interactive `gr.Blocks` app with 4 tabs:
- **Predict**: sliders and dropdowns for a patient, with live updates, a risk gauge, and a "why" chart that shows which features pushed the risk up or down
- **Model performance**: accuracy, confusion matrix and ROC curve
- **Explore data**: charts of the dataset
- **About**: how the model works

## How to run
**Google Colab (easiest):** open `heart_disease_colab.ipynb` in Colab, choose *Runtime > Run all*, and upload `heart.csv` when Step 0 asks for it. The Gradio app gives a public link.

**Locally:**
```bash
pip install pandas numpy matplotlib scikit-learn gradio jupyter
jupyter notebook heart_disease_logistic_regression.ipynb
```

## Files
| File | Description |
|---|---|
| `heart_disease_logistic_regression.ipynb` | Main notebook, step by step with explanations |
| `heart_disease_colab.ipynb` | Colab-ready copy |
| `heart.csv` | Dataset |
| `Heart_Disease_Project_Report.pdf` | Detailed project report |

## Tech stack
Python, pandas, NumPy, Matplotlib, scikit-learn, Gradio

*Educational project, not a medical diagnosis tool.*
