# Four-View Test-Time Augmentation

This module implements four-view Horizontal and Vertical Test-Time Augmentation (H+V TTA) for the YOLO26s and YOLO26m cataract classification models.

## Image Transformations

For each pupil-cropped input image, four views are generated:

1. Original image
2. Horizontal flip
3. Vertical flip
4. Combined horizontal and vertical flip

## Probability Averaging

Each of the four views is independently processed by the classifier. The resulting class-probability distributions are averaged to obtain the final TTA probability distribution.

For YOLO26s:

P_TTA,s(c|x) = (1/4) × Σ P_s(c|T_k(x)), for k = 1 to 4.

For YOLO26m:

P_TTA,m(c|x) = (1/4) × Σ P_m(c|T_k(x)), for k = 1 to 4.

## Models
- YOLO26s Classification
- YOLO26m Classification

## Evaluation Results

| Model | Correct Predictions | Accuracy | Macro-F1 |
|---|---:|---:|---:|
| YOLO26s + H+V TTA | 183/216 | 84.72% | 0.8522 |
| YOLO26m + H+V TTA | 173/216 | 80.09% | 0.8068 |

## Purpose

The averaged probability distributions from both classifiers are used as inputs to the subsequent weighted probability-level ensemble.

## Implementation

The original implementation is available in the notebook:

`Restart_1.ipynb`

The TTA implementation and evaluation are documented in Chapter V and Chapter VI of the project report.
