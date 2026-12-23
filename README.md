# Thyroid Cancer Risk Prediction System

[Open the Streamlit demo](https://thyroid-cancer-risk-prediction-system-jj3njmfuanku37eekecrva.streamlit.app/) · [Explore the training notebook](thyroid_cancer_ML_v2.ipynb) · [Read the app code](app.py)

I built this classification project to explore how model selection and decision thresholds affect the balance between missed cases and false positives. The Streamlit app uses a logistic regression pipeline with 12 features and lets you change the threshold while keeping the inputs fixed.

**Educational use only.** Use fictional examples. The model has not been validated for clinical decisions.

[![Streamlit interface showing the classification threshold, model and input form](docs/streamlit-preview.png)](https://thyroid-cancer-risk-prediction-system-jj3njmfuanku37eekecrva.streamlit.app/)

## Try the demo

1. Open the app. If Streamlit has paused it, select the wake-up button and wait for the form.
2. Keep the example values and run the prediction at the default threshold of 0.50.
3. Change the threshold and run the prediction again. The model score stays the same for the same inputs. The predicted class changes when the threshold crosses that score.

## Model comparison and results

The [notebook](thyroid_cancer_ML_v2.ipynb) compares logistic regression, random forest, gradient boosting and LightGBM using a stratified 80/20 split. Logistic regression achieved the highest reported recall.

| Metric | Reported test result |
| --- | ---: |
| Recall | 71.14% |
| Precision | 30.04% |
| F1 score | 0.4224 |
| ROC AUC | 0.6261 |
| Accuracy | 54.73% |

The model identified about 71% of records labelled malignant, but only about 30% of its positive predictions matched that label. The false positives are a key limitation.

These figures come from the notebook’s saved evaluation. The notebook also uses the test split to compare models and explore thresholds. A separate validation set for those decisions and an untouched final test set would provide a stronger performance estimate. The threshold search requires at least 50% precision, so its fallback values should be read separately from the results above.

## Inputs and inference

The form collects demographic variables, family and radiation history, lifestyle and metabolic factors, thyroid laboratory values and nodule size. The application aligns those inputs with the saved feature order before calling the fitted pipeline.

| File | Purpose |
| --- | --- |
| [app.py](app.py) | Streamlit form, prediction and threshold controls |
| [thyroid_cancer_ML_v2.ipynb](thyroid_cancer_ML_v2.ipynb) | Data preparation, model comparison and evaluation |
| `thyroid_model.pkl` | Fitted pipeline |
| `feature_columns.pkl` and `best_model_name.pkl` | Input order and model label |
| [requirements.txt](requirements.txt) | App dependencies |

## Run locally

```bash
git clone https://github.com/Arijitcodes067/Thyroid-Cancer-Risk-Prediction-System.git
cd Thyroid-Cancer-Risk-Prediction-System
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open [localhost:8501](http://localhost:8501). On Windows PowerShell, activate the virtual environment with `.venv\Scripts\Activate.ps1` before installing dependencies.

The saved model files are included for running the app. Retraining requires the source CSV, which is separate from this repository. Set `DATA_PATH` in the notebook to your local copy and install the notebook’s additional dependencies before running it.

[Arijit Bhattacharjee](https://github.com/Arijitcodes067)
