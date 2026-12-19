# Additional Customization Experiments

This directory documents the additional deep learning customization experiments conducted during Phase 1 of the cataract classification project.

The experiments investigated architectural modifications, feature refinement strategies, loss functions, and attention mechanisms to improve four-class cataract classification.

## 1. Customized Model Experiments (V1–V9)

| Experiment | Customization | Reported Test Accuracy |
|---|---|---:|
| V1 | Custom Classification Head | 43.84% |
| V2 | Ordinal Classification | 65.02% |
| V3 | Feature Refinement | 71.43% |
| V4 | Multitask + Ordinal Learning | 73.40% |
| V5 | Focal Loss | 75.37% |
| V6 | Severity-Aware Focal Loss | 68.15%* |
| V7 | Multi-Scale Feature Refinement + Channel Attention | 57.64% |
| V8 | Residual Feature Refinement | 69.46% |
| V9 | Dual-Branch Severity Features | 71.43% |

*V6 was evaluated on only 135 of 203 test images because 68 images were inaccessible due to a macOS permission issue. Its result is not directly comparable with full-test-set results.

## 2. Additional Customization Experiments (V10–V12)

| Experiment | Customization | Reported Test Accuracy |
|---|---|---:|
| V10 | Custom Dual-Branch Model | 45.32% |
| V11 | Residual Severity Refinement | 50.74% |
| V12-A | Classifier-Only Customization (Earlier Dataset) | 78.82% |
| V12-B | C2PSA + Classifier Fine-Tuning | 71.43% |
| V12-A | 768 × 768 Input Resolution | 70.94% |
| Targeted 1200 v3 | Targeted Dataset Experiment | 66.50% |

## 3. Attention Module Experiments

Attention mechanisms were investigated to study whether channel and feature recalibration could improve cataract classification.

| Experiment | Reported Validation Result |
|---|---:|
| SE Attention | 53.61% |
| CBAM Attention | Lower diagnostic validation performance |
| CBAM + SE | 60.82% |

Additional observations:
- SE added approximately 32,768 parameters.
- CBAM added approximately 32,866 parameters.
- CBAM + SE added approximately 66,659 parameters.
- The combined model had approximately 5.51 million parameters.

These attention-based experiments did not provide sufficient improvement over the pretrained baseline.

## 4. Overall Observations

- Several architectural modifications were investigated to improve feature representation and severity discrimination.
- Customized classification heads and feature refinement approaches did not consistently outperform the pretrained baseline.
- Attention mechanisms increased model complexity without providing sufficient performance improvement.
- The experiments motivated further investigation of probability-based ensemble learning.

## 5. Scope

This directory covers Phase 1 classification customization experiments only.

Pupil detection, localization-method comparisons, and other Phase 2 detection research are documented separately.

## Reference

The experiment names and reported results are documented in the M.Tech. Review 1 and Review 2 presentations.
