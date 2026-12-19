# Final Pupil Cropping Results

This directory contains the pupil localization and cropping results for the final cataract classification pipeline.

## Pipeline
1. Start with the raw cataract dataset.
2. Detect pupils using the trained YOLO26s detector.
3. Crop the detected pupil regions.
4. Augment the cropped training images.
5. Use the resulting dataset for cataract classification.

## Cropping Report
- pupil_cropping_report.csv

## Note
This is the raw-data cropping experiment used before augmentation in the final classification pipeline.
