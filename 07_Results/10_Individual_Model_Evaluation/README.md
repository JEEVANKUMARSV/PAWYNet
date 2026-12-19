# Individual YOLO26 Classification Evaluation

This directory documents the individual classification performance of YOLO26s and YOLO26m using pupil-cropped ocular images.

## Evaluation Setup
- Dataset: Pupil-cropped cataract images
- Test images: 216
- Number of classes: 4
- Input image size: 640 × 640
- Evaluation method: Four-view Test-Time Augmentation (H+V TTA)

## YOLO26s Classification
- Correct predictions: 183/216
- Accuracy: 84.72%
- Macro-F1 score: 0.8522

## YOLO26m Classification
- Correct predictions: 173/216
- Accuracy: 80.09%
- Macro-F1 score: 0.8068

## Comparison

| Model | Correct Predictions | Accuracy | Macro-F1 |
|---|---:|---:|---:|
| YOLO26s + H+V TTA | 183/216 | 84.72% | 0.8522 |
| YOLO26m + H+V TTA | 173/216 | 80.09% | 0.8068 |

## Observation
YOLO26s achieved higher accuracy and macro-F1 than YOLO26m under the same four-view TTA evaluation. Both models were retained for the subsequent weighted ensemble experiment.

## Note
These are individual model results with four-view H+V TTA, not predictions from a single unaugmented image.
