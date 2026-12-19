# PAWYNet
### Cataract Classification Through Pupil Localization, Test-Time Augmentation, and Weighted Ensemble Learning with YOLO26

PAWYNet is a deep learning framework for four-class cataract classification using pupil-localized ocular images. The framework combines YOLO26-based pupil localization, independent YOLO26 classification models, Test-Time Augmentation (TTA), and weighted probability-level ensemble learning.

## Project Overview

The framework consists of three main stages:

1. **Pupil Localization:** YOLO26s is trained to detect pupil regions and crop the corresponding regions of interest (ROIs) from ocular images.
2. **Cataract Classification:** YOLO26s and YOLO26m classification models are independently trained using pupil-cropped images.
3. **Prediction Enhancement:** Horizontal and vertical flip-based Test-Time Augmentation is applied, followed by weighted probability-level ensemble learning.

## Classification Categories

The system performs four-class classification:

- Early Cataract
- Mature Cataract
- Medium Cataract
- No Cataract

## Proposed Framework

### 1. Pupil Localization
A YOLO26s detection model identifies pupil regions in ocular images. The detected regions are cropped and used as inputs for subsequent classification.

### 2. YOLO26 Classification
Two classification architectures are independently fine-tuned:

- YOLO26s
- YOLO26m

### 3. Test-Time Augmentation
Four image views are evaluated:

- Original image
- Horizontal flip
- Vertical flip
- Horizontal and vertical flip

The corresponding prediction probabilities are averaged to obtain the H+V TTA predictions.

### 4. Weighted Ensemble Learning
The probability outputs of YOLO26s and YOLO26m are combined using weighted averaging.

The reported experimental configuration uses:

- YOLO26s H+V TTA weight: 0.907
- YOLO26m H+V TTA weight: 0.093

## Reported Experimental Results

| Metric | Result |
|---|---:|
| Test images | 216 |
| Correct predictions | 184 |
| Accuracy | 85.19% |
| Macro-F1 score | 0.8560 |

**Important evaluation note:** The ensemble weights were selected through a fine-grained search on the same test set used for final evaluation. Therefore, these results are exploratory and may contain test-set selection bias. Independent evaluation using weights selected on validation data is required for an unbiased performance estimate.

## Repository Structure

| Directory | Description |
|---|---|
| `01_Pupil_Localization` | Pupil localization methodology |
| `02_Cataract_Classification` | Cataract classification models |
| `03_Test_Time_Augmentation` | TTA implementation and experiments |
| `04_Weighted_Ensemble` | Weighted ensemble methodology |
| `05_Additional_Experiments` | Additional classification customization experiments |
| `06_Project_Report` | Project report |
| `07_Results` | Experimental results and evaluation outputs |
| `08_Original_Notebooks` | Original Jupyter notebooks |

## Technologies Used

- Python
- PyTorch
- Ultralytics YOLO26
- OpenCV
- NumPy
- Pandas
- Jupyter Notebook

## Research Manuscript

**An Effective Framework for Cataract Classification through Pupil Localization, Test-Time Augmentation, and Weighted Ensemble Learning with YOLO26.**

## Disclaimer

PAWYNet is an academic research project developed for cataract image classification. Its experimental results are not a substitute for professional ophthalmological diagnosis.
