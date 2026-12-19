# Weighted Ensemble Learning

Probability-level weighted ensemble of YOLO26s and YOLO26m classification models.

## Ensemble Configuration
- YOLO26s with H+V TTA: 90.7%
- YOLO26m with H+V TTA: 9.3%

## Previously Recorded Result
- Correct predictions: 184/216
- Accuracy: 85.1852%
- Macro-F1: 0.8560

Note: Ensemble weights must be selected using validation data and frozen before final test evaluation to avoid test-set selection bias.
