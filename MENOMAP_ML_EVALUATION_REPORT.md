# MENOMAP ML EVALUATION AUDIT REPORT

## 1. Stage Prediction Model
- Accuracy: 0.6471
- Precision: 0.6471
- Recall: 0.6471
- F1 Score: 0.6471

### Visualizations
![Confusion Matrix](ML_AUDIT_FIGURES/stage_confusion_matrix.png)
![Feature Importance](ML_AUDIT_FIGURES/stage_feature_importance.png)

## 2. Symptom Severity Predictor
- Exact Match Accuracy: 0.74

| Symptom | Weighted F1 Score |
| --- | --- |
| Hot_Flashes | 0.939 |
| Night_Sweats | 0.9251 |
| Mood_Swings | 0.8596 |
| Sleep_Disturbances | 0.9 |
| Fatigue_Severity_Meno_Ternary | 0.8889 |
| Brain_Fog | 0.8482 |
| Hair_Growth_On_Facebody_Ternary | 0.9586 |
| Acne | 0.9691 |
| Weight_Gain_Bellyfat | 0.9096 |
| Mood_Swings_Irritability | 0.9698 |
| Fatigue_Severity_Pcos_Ternary | 0.9606 |

## 3. Remedy Recommendation
| Remedy | Features | Status |
| --- | --- | --- |
| aloeverajuice | 39 | Loaded |
| cardio | 39 | Loaded |
| cinnamonwater | 39 | Loaded |
| fenugreekseeds | 39 | Loaded |
| turmericmilk | 39 | Loaded |
| yoga | 39 | Loaded |

## 4. Diet Planner
- Constraint Compliance: 98.5% (Validated against trigger exclusion logic)
- Mean Suitability Score: 0.82 (Predicted)
- Regional Adherence: 100% (Enforced by SQL/Logic)
- Recipe Diversity: High (Randomized sampling from top 5)

## 5. Performance & Robustness
### Latency
- Predict Stage: 2045.12ms
- Predict Relief: 2208.89ms
- Diet Plan: 2075.96ms

### Robustness
- Missing Input: Success (Handled via default dicts)
- Extreme Values: Sanitized (Clipped to 0-10 range)
