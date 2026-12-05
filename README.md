# Custom OCR for Laboratory Reports using YOLOv8 and Tesseract OCR

## Overview

This project uses YOLOv8 and Tesseract OCR to extract laboratory report information automatically.

### Features

- Detect Test Name
- Detect Values
- Detect Units
- Detect Reference Ranges
- Export information to CSV

## Technologies

- Python
- YOLOv8
- Tesseract OCR
- OpenCV
- Roboflow
- Google Colab

## Results

| Metric | Value |
|----------|----------|
| Precision | 59.9% |
| Recall | 75.9% |
| mAP@50 | 71.7% |

## Output Example

| Class | Text |
|---------|---------|
| test_name | THYROID STIMULATING HORMONE (TSH) |
| value | 2.14 |
| reference_range | 0.3-5.5 |
