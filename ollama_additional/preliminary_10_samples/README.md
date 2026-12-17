# Laya and Tev1 – Preliminary Experiments (10 Samples)

## Overview
This folder contains the first, exploratory experiments with the decision models Laya and Tev1 for customer request classification. They extend the main thesis research, which compares traditional machine learning methods on the Bitext Customer Support dataset.

The 81-request pilot that followed these experiments is in `../ollama_experiment/`.

## Dataset
- Source: Bitext Customer Support dataset (Hugging Face).
- Total records: 26,872.
- Number of intents: 27.
- Input: `instruction`. Target: `intent`.
- The original train-test split was reproduced: 21,466 training records and 5,406 testing records, with no overlapping instructions.

## Models
- Laya (421M parameters).
- Tev1 0.8B.

Both models were run locally with Ollama (decision API). No training or fine-tuning was done.

## Experiments
10 requests were randomly selected from the testing set. The same 10 requests were used for both models.

1. **Direct classification (noul):** each request is scored against all 27 intents.
2. **Two-stage classification (noul):** the model first predicts one of 11 categories, then one of the intents in that category.

## Results (10 requests)

| Model | Configuration | Correct | Accuracy | Mean time per request |
|---|---|---|---|---|
| Laya | Direct | 2 / 10 | 20% | 22.02 s |
| Laya | Two-stage | 5 / 10 | 50% | 15.14 s |
| Tev1 0.8B | Direct | 1 / 10 | 10% | 44.14 s |
| Tev1 0.8B | Two-stage | 4 / 10 | 40% | 27.72 s |

## Files
- `Laya_Tev1_Comparison.ipynb` – experiment code and analysis.
- `Laya_10_sample_results.csv`, `Laya_10_sample_summary.csv` – Laya, direct classification.
- `Laya_Two_Stage_10_Sample_Results.csv`, `Laya_Two_Stage_10_Sample_Summary.csv` – Laya, two-stage classification.
- `Tev1_10_sample_results.csv`, `Tev1_10_sample_summary.csv` – Tev1, direct classification.
- `Tev1_Two_Stage_10_Sample_Results.csv`, `Tev1_Two_Stage_10_Sample_Summary.csv` – Tev1, two-stage classification.

## Limitations
- Only 10 requests were used, so one request equals 10 percentage points. The results are exploratory and are not final performance measurements.
- They should not be compared directly with the traditional models' full test-set results.
- Class descriptions were reviewed and refined after this test.
- Running the notebook requires Python, the required packages, Ollama and the models.

## Status
Completed. These results were used to decide to focus the 81-request pilot on Laya.
