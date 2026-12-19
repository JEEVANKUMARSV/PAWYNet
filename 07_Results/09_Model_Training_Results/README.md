# YOLO26 Model Training Results

This directory documents the independent training experiments performed for cataract classification using pupil-cropped ocular images.

## Models
- YOLO26s Classification
- YOLO26m Classification

## Training Configuration
- Pretrained classification weights
- Image size: 640 × 640
- Number of classes: 4
- Maximum epochs: 100
- Batch size: 8
- Early stopping patience: 20
- Random seed: 42
- Data-loading workers: 0
- Device: Apple Silicon MPS

## Dataset
- Training: 1,600 images
- Validation: 101 images
- Testing: 216 images

## YOLO26s Training
- Model: `yolo26s-cls.pt`
- Epochs completed: 49
- Best epoch: 29
- Training duration: 1.310 hours
- Model parameters: 5,439,252
- Best checkpoint validation Top-1 accuracy: 88.1%

## YOLO26m Training
- Model: `yolo26m-cls.pt`
- Epochs completed: 41
- Best epoch: 21
- Training duration: 8.239 hours
- Model parameters: 10,346,756
- Best checkpoint validation Top-1 accuracy: 83.2%

## Purpose
The trained YOLO26s and YOLO26m checkpoints are used in subsequent Test-Time Augmentation and weighted ensemble experiments.

**Note:** The Top-1 accuracy values above are the validation results reported when Ultralytics validated each best checkpoint. They are not the final test-set results.
