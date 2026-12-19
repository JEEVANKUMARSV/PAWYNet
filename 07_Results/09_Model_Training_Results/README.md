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

## Dataset
- Training: 1,600 images
- Validation: 101 images
- Testing: 216 images

## Purpose
The trained YOLO26s and YOLO26m checkpoints are used in subsequent Test-Time Augmentation and weighted ensemble experiments.
