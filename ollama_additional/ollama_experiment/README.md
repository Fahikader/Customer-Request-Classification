# Laya Decision-Model Pilot (81 Requests)

## Overview
This folder contains the pilot experiment with the decision model Laya for customer request classification on the Bitext Customer Support dataset (27 intents). It is an additional experiment that compares newer decision models with the traditional machine learning models of the main thesis.

The notebook that runs the pilot is `../Laya_Tev1_Improved_Pilot.ipynb`.

## Pilot sample
- 81 requests: 3 randomly selected requests for each of the 27 intents (`random_state = 42`).
- Taken from the 21,466 training records. The 5,406-record testing set was not used, so it stays independent for a possible final evaluation.
- Sample file: `pilot_sample_81.csv`. Settings: `pilot_experiment_config.json`.

## Model and setup
- Laya (421M parameters, 844 MB), run locally with Ollama (version 0.40.22) through the `/v1/systemone` endpoint.
- No training or fine-tuning. The model only receives one-sentence descriptions of the 27 intents and 11 categories.
- Computer: AMD Ryzen 3 5300U, 6 GB RAM, integrated graphics (no dedicated GPU), Windows 11.

## Configurations
1. **Direct noul:** one true/false (noul) question for each of the 27 intents. The highest score is the prediction.
2. **Hierarchical noul:** noul questions for the 11 categories, then for the intents of the predicted category.
3. **Hierarchical choice:** one choice question for the 11 categories, then one choice question for the intents of the predicted category.

## Results

| Configuration | Category accuracy | Final intent accuracy | Mean time per request |
|---|---|---|---|
| Direct noul | 23.46% | 17.28% | 22.82 s |
| Hierarchical noul | 69.14% | 45.68% | 15.87 s |
| Hierarchical choice | 86.42% | 72.84% | 7.44 s |

All 243 runs (81 requests x 3 configurations) finished without errors.

## Files
- `pilot_sample_81.csv` – the 81 requests used.
- `pilot_experiment_config.json` – experiment settings.
- `results/laya/` – prediction and summary files for the three configurations.
- `results/tev1_0.8b/` – Tev1 0.8B was not evaluated in the 81-request pilot (see `../preliminary_10_samples/`).

## Limitations
- Small pilot (one request is about 1.2 percentage points). The results are not final performance measurements.
- The requests come from the training data and the class descriptions were written by the author, so results may be slightly optimistic.
- Not directly comparable with the traditional models' test-set results.
- Times depend on the hardware used.
- Running the notebook requires Python, the required packages, Ollama and the Laya model.

## Status
Pilot completed. Pilot completed. Final evaluation is in results/laya_final/ and results/tev1_sample_540/.
