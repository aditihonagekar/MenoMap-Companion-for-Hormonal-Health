# ML Model Evaluation Report - MENOMAP

## 1. Introduction
Evaluation of the MENOMAP predictive pipeline.

## 2. Dataset Summary
- **Primary Source**: `cleaned_onboarding_data.csv`
- **Total Samples**: 146

## 3. Evaluation Metrics

| Model                  |   Accuracy |   F1 Score |
|:-----------------------|-----------:|-----------:|
| Stage Predictor        |     0.8824 |     0.881  |
| Relief: Aloeverajuice  |     0.68   |     0.5505 |
| Relief: Cardio         |     0.6667 |     0.5333 |
| Relief: Cinnamonwater  |     0.5938 |     0.4424 |
| Relief: Fenugreekseeds |     0.6098 |     0.4619 |
| Relief: Turmericmilk   |     0.6667 |     0.5333 |
| Relief: Yoga           |     0.7091 |     0.5884 |

## 4. Visualizations

### Stage Predictor: Confusion Matrix
![CM](ML_REPORT_FIGURES/cm_stage_predictor.png)

## 5. API Performance
- **Average Latency**: 0.0000 seconds
- **Success Rate**: 0%

## 6. System Consistency Check
- Scikit-Learn version mismatch flagged (Inference: 1.5.1, Training: 1.7.x).
- Metadata consistency: feature labels aligned after robust matching.

## 7. Recommendations
1. Re-train models to align sklearn versions.
2. Expand dataset to improve recall for 'Postmenopause' stage.