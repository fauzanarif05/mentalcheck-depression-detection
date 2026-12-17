# MentalCheck

An early screening tool for depression risk.

> [!IMPORTANT]
> MentalCheck is an informational screening tool built on statistics, not a clinical diagnosis. It does not replace consultation, diagnosis, or treatment from a medical professional. If your result shows elevated risk, or you are in emotional distress, please reach out to a psychologist, a psychiatrist, or a crisis hotline. In Indonesia, you can call 119 ext. 8.

**Live demo:** [mentalcheck.streamlit.app](https://mentalcheck.streamlit.app)

![MentalCheck screening form](docs/preview.webp)

## Why

Most people notice a mental health problem long after it started. MentalCheck asks about things a person can answer honestly about their own week: how much they sleep, how they eat, academic or work pressure, financial stress, and family history. From those answers it estimates whether the risk of depression is elevated.

## Choosing the model

I compared four models on the same train and test split:

| Model | Train accuracy | Test accuracy |
|---|---|---|
| Logistic Regression | 84.83% | 84.61% |
| SVM | 85.88% | 84.25% |
| XGBoost | 90.84% | 84.21% |
| K-Nearest Neighbors | 86.93% | 81.15% |

XGBoost scored about the same on the test set but much higher on the training set, which means it was memorizing more. Logistic Regression had the smallest gap and is easy to explain, so I went with it and tuned it with GridSearchCV over 80 candidates and 5 folds.

## Results

Tuned Logistic Regression on a test set of 5,580 responses:

| Metric | Value |
|---|---|
| Accuracy | 84.6% |
| Recall, depression class | 88.5% |
| Precision, depression class | 85.7% |
| F1, depression class | 87.1% |

Out of 3,267 people in the test set who reported depression, the model caught 2,892 and missed 375. For a screening tool, a miss is the more costly mistake, so recall is the number I watch most.

<p>
  <img src="confusion_matrix.png" alt="Confusion matrix of the tuned model" width="49%">
  <img src="feature_importance.png" alt="Logistic Regression coefficients" width="49%">
</p>

## Limitations

- The data comes from a survey of university students in India. Results for working adults, or for students in Indonesia, should be read with care.
- The strongest single signal is the question about suicidal thoughts. That makes sense clinically, but it also means the model leans on a question that already points toward the answer.

## Run it locally

```bash
git clone https://github.com/fauzanarif05/mentalcheck-depression-detection.git
cd mentalcheck-depression-detection
pip install -r requirements.txt
streamlit run MentalCheck.py
```

| Path | Contents |
|---|---|
| `MentalCheck.py` | The Streamlit app |
| `best_depression_model.pkl`, `preprocessor.pkl` | Trained model and scaler |
| `model_metadata.json` | Feature order and preprocessing steps the app has to follow |
| `modeling-ml/` | Training notebook and dataset |

## Dataset

The training data is a public survey of university students in India on depression and its risk factors, 28,008 responses with 18 columns. I downloaded it from Kaggle while working on this project but no longer have the original link, so I cannot credit the author properly yet. If you know the source, or you are the author, please open an issue and I will add the citation and license here.
