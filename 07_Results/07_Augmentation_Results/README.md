# Augmentation Results

This directory documents the augmentation stage of the final PAWYNet pipeline.

## Input
Pupil-cropped images generated from the raw cataract dataset using the YOLO26s pupil detector.

## Augmentation
The training images were augmented after pupil cropping to obtain 400 images per class.

## Dataset Splits
- Training: 1,600 images (400 per class)
- Validation: 101 images
- Testing: 216 images

## Role in the Final Pipeline
The augmented training dataset, together with the validation and test sets, was used for YOLO26s and YOLO26m cataract classification.
