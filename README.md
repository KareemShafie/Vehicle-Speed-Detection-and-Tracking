# Vehicle Speed Detection and Tracking Using YOLOv8

## Team Members
- Abd Alkareem Shafie
- Bushra Hurani

---

# Project Overview

This project presents a complete Vehicle Detection, Tracking, and Speed Estimation system using YOLOv8 and ByteTrack. The goal of the project is to automatically detect vehicles in traffic videos, track them across frames, estimate their speed, and analyze traffic activity.

The project was developed as part of the Advanced Machine Learning course and combines object detection, object tracking, and computer vision techniques.

---

# Project Objectives

- Detect vehicles in traffic videos.
- Track vehicles using unique IDs.
- Estimate vehicle speeds.
- Classify vehicles into multiple categories.
- Adapt a pretrained model to local Palestinian traffic scenes.
- Compare model performance before and after fine-tuning.

---

# Dataset

## Base Model

The project started from the pretrained YOLOv8n model provided by Ultralytics. This model was originally trained on the COCO dataset and already had the ability to detect common vehicle classes.

## Custom Palestine Dataset

To improve performance on local roads, a custom dataset was collected from traffic videos recorded in Palestine.

### Dataset Statistics

| Item | Value |
|--------|--------|
| Total Images | 49 |
| Training Images | 36 |
| Validation Images | 9 |
| Testing Images | 4 |
| Number of Classes | 4 |

### Classes

- Car
- Truck
- Motorcycle
- Bus

### Annotation Tool

Roboflow was used for manual annotation and dataset management.

---

# Fine-Tuning Process

## Step 1: Data Collection

A real traffic video was recorded in Palestine. The purpose was to capture local road conditions, vehicle appearances, camera angles, and traffic behavior.

## Step 2: Frame Extraction

Frames were extracted from the recorded video at different intervals to create a diverse dataset.

## Step 3: Manual Annotation

All selected images were manually annotated using Roboflow.

The following classes were labeled:

- Car
- Truck
- Motorcycle
- Bus

Bounding boxes were carefully drawn around each vehicle.

## Step 4: Dataset Preparation

The dataset was exported in YOLO format.

Dataset split:

- Training Set: 36 images
- Validation Set: 9 images
- Testing Set: 4 images

## Step 5: Model Fine-Tuning

The pretrained YOLOv8n model was fine-tuned using the custom Palestine dataset.

Training Configuration:

- Model: YOLOv8n
- Framework: Ultralytics YOLO
- Epochs: 30
- Image Size: 640 × 640
- Dataset Format: YOLO

During training the following metrics were monitored:

- Precision
- Recall
- mAP@50
- mAP@50-95
- Training Loss
- Validation Loss

## Step 6: Evaluation

The model was evaluated before and after fine-tuning.

Evaluation metrics included:

- Precision
- Recall
- F1 Score
- mAP@50
- mAP@50-95

Training curves, confusion matrices, and performance plots were generated automatically.

---

# Tracking System

Vehicle tracking was implemented using ByteTrack.

Benefits:

- Consistent vehicle IDs.
- Reduced duplicate detections.
- Better object association across frames.
- Improved speed estimation.

---

# Vehicle Speed Estimation

Vehicle speed was estimated by tracking vehicle movement between consecutive frames.

The system:

1. Detects vehicles.
2. Assigns tracking IDs.
3. Tracks movement over time.
4. Estimates speed.
5. Displays speed values directly on the output video.

---

# Vehicle Classification

The system classifies vehicles into:

- Car
- Truck
- Bus
- Motorcycle

Additional size-based categorization was also applied:

- Small
- Medium
- Large

---

# Results

The training process demonstrated:

- Decreasing training loss.
- Decreasing validation loss.
- Improved localization performance.
- Improved adaptation to Palestinian traffic scenes.
- Successful model convergence.

Generated outputs included:

- Detection videos.
- Tracking results.
- Speed estimation results.
- Confusion matrices.
- Precision-Recall curves.
- Training performance graphs.

---

# Project Structure

Vehicle_Speed/

├── data/

├── palestine_yolo_dataset/

├── kaggle_traffic.mp4

├── pal_finetune.mp4

├── pal_test.mp4

├── docs/

├── results/

├── runs/

├── src/

├── Vehicle_Speed_Detection_YOLOv8_Final.ipynb

├── yolov8n.pt

├── requirements.txt

└── README.md

---

# Requirements

Main Libraries:

- Python 3.11
- Ultralytics YOLOv8
- OpenCV
- NumPy
- Pandas
- Matplotlib

Installation:

pip install -r requirements.txt

---

# How to Run

1. Open Vehicle_Speed_Detection_YOLOv8_Final.ipynb
2. Run all notebook cells from top to bottom.
3. Load the trained model.
4. Perform detection.
5. Perform tracking using ByteTrack.
6. Estimate vehicle speeds.
7. Generate final videos and statistics.

---

# Conclusion

This project successfully demonstrates a complete vehicle detection, tracking, and speed estimation pipeline using YOLOv8 and ByteTrack.

Fine-tuning on a custom Palestine dataset improved the model's adaptation to local traffic scenes and provided more relevant results for real-world deployment.
