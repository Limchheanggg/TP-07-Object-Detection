# TP-07: Object Detection

This repository contains practical work for the Artificial Intelligence course at ITC.

## Exercises

| Exercise | Description |
|---|---|
| Exercise 1 | Introduction to Object Detection |
| Exercise 2 | Bounding Boxes and IoU |
| Exercise 3 | Non-Maximum Suppression (NMS) |
| Exercise 4 | Object Detection Using YOLO |
| Exercise 5 | Custom YOLO Model Training |

## Exercise 5: Vehicle Detection

A custom YOLO11n model was trained using a vehicle detection dataset from Roboflow.

**Dataset classes:**
- Bus
- Car
- Motorcycle
- Truck

**Training configuration:**
- Model: YOLO11n
- Epochs: 10
- Image size: 416
- Batch size: 8

**Test results:**

| Metric | Result |
|---|---:|
| Precision | 81.28% |
| Recall | 60.35% |
| mAP@50 | 69.68% |
| mAP@50-95 | 46.31% |

## Dataset

The dataset is available on [Roboflow Universe](https://universe.roboflow.com/vehicle-qmmot/vehicle-detection-my1sk).

The dataset is not included in this repository and must be downloaded separately.

## Requirements

- Python
- Jupyter Notebook
- Ultralytics
- PyTorch
- OpenCV
- Matplotlib
