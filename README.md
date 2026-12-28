# Customer Request Classification

## 1. Project Overview

This project investigates and compares traditional machine learning methods and modern decision models for customer request classification using the Bitext Customer Support dataset.

The main objective is to classify customer messages into predefined support intents and compare the models in terms of classification performance, computational efficiency, and practical applicability.

## 2. Dataset

- **Dataset:** Bitext Customer Support LLM Chatbot Training Dataset
- **Source:** [Hugging Face – Bitext](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset)
- **Original dataset size:** 26,872 records
- **Categories:** 11
- **Intents:** 27
- **Main text column:** `instruction`
- **Target column:** `intent`

The dataset was divided using a grouped train-test split to prevent identical customer instructions from appearing in both training and testing data.

The final held-out test set contains 5,386 requests. The 10 initial decision-model pilot requests and their identical duplicates were excluded before the final evaluation.

**Dataset license:** The original Bitext Customer Support dataset is distributed under the Community Data License Agreement – Sharing, Version 1.0 (CDLA-Sharing-1.0). See the [official license](https://cdla.dev/sharing-1-0/). Published dataset samples in this repository are derived from the original Bitext dataset.

## 3. Models

### Traditional machine learning models

Four classifiers were evaluated:

- Multinomial Naive Bayes
- Logistic Regression
- Linear Support Vector Machine (SVM)
- Random Forest

TF-IDF was used to convert customer instructions into numerical features.

### Modern decision models

Two modern models were evaluated using Ollama:

- Laya
- Tev1 0.8B

These models used hierarchical classification: first predicting the customer-request category and then predicting the intent within that category.

## 4. Evaluation

The traditional classifiers were evaluated on the full final held-out test set of 5,386 requests.

Laya was evaluated on all 5,386 requests. Tev1 0.8B was evaluated on a smaller sample of 540 requests because of computational limitations.

A common 540-request sample, containing 20 requests per intent, was used to compare all six models.

Evaluation metrics included:

- Accuracy
- Macro precision
- Macro recall
- Macro F1-score
- Inference time

Confusion matrices and misclassified requests were also examined to support error analysis.

## 5. Repository Structure

```text
Customer-Request-Classification/
│
├── Bitext_dataset_analysis_updated.ipynb
├── README.md
├── images/
├── images.zip
│
├── traditional_results_5386/
│   ├── traditional_metrics_5386.csv
│   └── traditional_predictions_5386.csv
│
└── ollama_additional/
    ├── Laya_Tev1_Improved_Pilot.ipynb
    ├── balanced_test_sample_540.csv
    ├── laya_predictions_sample_540.csv
    ├── laya_metrics_sample_540.csv
    │
    ├── ollama_experiment/
    │   └── results/
    │       ├── laya_final/
    │       └── tev1_sample_540/
    │
    └── traditional_results_540/
        ├── traditional_metrics_540.csv
        ├── traditional_predictions_540.csv
        └── saved_models/
```

## 6. Software and Libraries

The project uses Python and the following main libraries:

- pandas
- NumPy
- scikit-learn
- Matplotlib
- joblib
- requests
- Ollama

The modern decision-model experiments were conducted locally using Ollama.

Exact software and model versions should be taken from the experiment environment and recorded in the notebooks.

## 7. Running the Notebooks

1. Clone or download this repository.
2. Install the required Python libraries.
3. Download the original Bitext dataset from the source above.
4. Update dataset and results paths if necessary.
5. Run `Bitext_dataset_analysis_updated.ipynb` for dataset analysis and traditional machine learning experiments.
6. Run `ollama_additional/Laya_Tev1_Improved_Pilot.ipynb` for the modern decision-model experiments and comparative analysis.

The modern model experiments require Ollama and the corresponding model installations. Previously generated prediction CSV files are included so that the results can be inspected without repeating the experiments.

## 8. Main Findings

The traditional machine learning models achieved strong intent classification performance on the final held-out test set.

Among the four traditional classifiers, Linear SVM achieved the highest accuracy and macro F1-score in the full 5,386-request evaluation.

The traditional machine learning models achieved strong intent classification performance on the final held-out test set of 5,386 requests. Among the four traditional classifiers, Linear SVM achieved the highest accuracy and macro F1-score.

On the common 540-request sample, Linear SVM achieved the strongest classification performance among the evaluated models. However, the traditional classifiers used direct intent classification, whereas Laya and Tev1 0.8B used hierarchical classification. Therefore, the results should be interpreted in the context of these methodological and computational differences rather than as evidence that one approach is universally superior.

## 9. Limitations

- Tev1 0.8B was evaluated on 540 requests rather than the full 5,386-request test set because of computational limitations.
- Traditional classifiers performed direct intent classification, while Laya and Tev1 0.8B used hierarchical classification.
- Inference times depend on the hardware and software environment.
- Results are based on the selected Bitext dataset and may not generalise to every customer-support system.

## 10. Dataset Attribution

Bitext. *Bitext Customer Support LLM Chatbot Training Dataset*. Hugging Face.

https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset

The original dataset is distributed under the Community Data License Agreement – Sharing, Version 1.0 (CDLA-Sharing-1.0).

License: https://cdla.dev/sharing-1-0/

The published data samples in this repository are derived from the original Bitext dataset. Please refer to the original dataset card and license for the applicable usage conditions.
