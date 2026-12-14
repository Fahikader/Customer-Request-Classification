# Laya and Tev1 – Preliminary Experiments

## Overview
This folder contains preliminary experiments using Laya and Tev1 decision models for customer request classification. The experiments extend the original research, which compares traditional machine learning methods on the Bitext Customer Support dataset.

## Dataset
- Source: Bitext Customer Support dataset (Hugging Face).
- Total records: 26,872.
- Number of intents: 27.
- Input: `instruction`.
- Target: `intent`.

The original train-test split was reproduced:
- Training records: 21,466.
- Testing records: 5,406.
- No overlapping instructions between the sets.

## Models
- Laya (421M parameters).
- Tev1 0.8B (approximately 0.8B parameters).

Both models were tested using Ollama's decision API.

## Experiments
Two approaches were explored:

1. **Direct classification:** The models evaluated the customer request against all 27 intents.
2. **Two-stage classification:** The models first predicted one of 11 broader categories and then selected an intent within that category.

The preliminary evaluation used 10 examples selected from the test set.

## Files
- `Laya_Tev1_Comparison.ipynb` – experiment code and analysis.
- `Laya_Two_Stage_10_Sample_Results.csv` – Laya predictions.
- `Laya_Two_Stage_10_Sample_Summary.csv` – Laya summary.
- `Tev1_Two_Stage_10_Sample_Results.csv` – Tev1 predictions.
- `Tev1_Two_Stage_10_Sample_Summary.csv` – Tev1 summary.

## Limitations
These are exploratory pilot experiments based on a small sample of 10 records. The results are not final performance measurements and should not be directly compared with the traditional models' full test-set results.

The models were used without additional training or fine-tuning. Running the notebook requires Python, the required Python packages, Ollama, and the corresponding models.

**Status:** Preliminary experiments completed; further evaluation and integration into the thesis are subject to supervisor feedback.
