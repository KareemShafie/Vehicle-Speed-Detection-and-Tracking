# Vehicle Speed Detection and Tracking Using YOLOv8

## Team Members

* Abd Alkareem Shafie
* Bushra Hurani

---

# Project Overview

This project presents a complete Vehicle Detection, Tracking, and Speed Estimation system using YOLOv8 and ByteTrack. The goal is to automatically detect vehicles in traffic videos, track them across frames, estimate their speed, and analyze traffic activity.

The project was developed as part of the Advanced Machine Learning course and combines object detection, object tracking, computer vision, and model fine-tuning techniques.

---

# Demo Video

A short demonstration of the final system can be viewed here:

🎥 Demo Video:

https://drive.google.com/file/d/1l7KsPPeS0DQkWVxq5OiVc52cLtqWEltj/view?usp=sharing

The demo showcases:

* Vehicle Detection using YOLOv8
* Vehicle Tracking using ByteTrack
* Speed Estimation
* Vehicle Classification
* Real-Time Traffic Analysis

---

# Project Objectives

* Detect vehicles in traffic videos.
* Track vehicles using unique IDs.
* Estimate vehicle speeds.
* Classify vehicles into multiple categories.
* Adapt a pretrained model to local Palestinian traffic scenes.
* Compare model performance before and after fine-tuning.

---

# Dataset

## Base Model

The project started from the pretrained YOLOv8n model provided by Ultralytics. This model was originally trained on the COCO dataset and already had the ability to detect common vehicle classes.

## Custom Palestine Dataset

To improve performance on local roads, a custom dataset was collected from traffic videos recorded in Palestine.

### Dataset Statistics

| Item              | Value |
| ----------------- | ----- |
| Total Images      | 49    |
| Training Images   | 36    |
| Validation Images | 9     |
| Testing Images    | 4     |
| Number of Classes | 4     |

### Classes

* Car
* Truck
* Motorcycle
* Bus

### Annotation Tool

Roboflow was used for manual annotation and dataset management.

---

# Fine-Tuning Process

## Step 1: Data Collection

A real traffic video was recorded in Palestine to capture local road conditions, vehicle appearances, camera angles, and traffic behavior.

## Step 2: Frame Extraction

Approximately 49 representative frames were extracted from the recorded traffic video.

## Step 3: Manual Annotation

All selected images were manually annotated using Roboflow.

The following classes were labeled:

* Car
* Truck
* Motorcycle
* Bus

Bounding boxes were carefully drawn around each vehicle.

## Step 4: Dataset Preparation

The dataset was exported in YOLO format.

Dataset split:

* Training Set: 36 images
* Validation Set: 9 images
* Testing Set: 4 images

## Step 5: Model Fine-Tuning

The pretrained YOLOv8n model was fine-tuned using the custom Palestine dataset.

Training Configuration:

* Model: YOLOv8n
* Framework: Ultralytics YOLO
* Epochs: 30
* Image Size: 640 × 640
* Dataset Format: YOLO

During training the following metrics were monitored:

* Precision
* Recall
* mAP@50
* mAP@50-95
* Training Loss
* Validation Loss

## Step 6: Evaluation

The model was evaluated before and after fine-tuning.

Evaluation metrics included:

* Precision
* Recall
* F1 Score
* mAP@50
* mAP@50-95

Training curves, confusion matrices, and performance plots were generated automatically.

---

# Tracking System

Vehicle tracking was implemented using ByteTrack.

Benefits:

* Consistent vehicle IDs
* Reduced duplicate detections
* Better object association across frames
* Improved speed estimation

---

# Vehicle Speed Estimation

Vehicle speed was estimated by tracking vehicle movement between consecutive frames.

Pipeline:

1. Vehicle Detection
2. Vehicle Tracking
3. Position Update Across Frames
4. Distance Estimation
5. Speed Calculation
6. Real-Time Visualization

---

# Vehicle Classification

The system classifies vehicles into:

* Car
* Truck
* Bus
* Motorcycle

Additional size-based categorization was applied:

* Small
* Medium
* Large

---

# Results

The project successfully achieved:

* Vehicle Detection
* Vehicle Tracking
* Vehicle Speed Estimation
* Vehicle Classification
* Traffic Analysis

Generated outputs include:

* Detection Videos
* Tracking Results
* Speed Estimation Results
* Confusion Matrices
* Precision-Recall Curves
* Training Performance Graphs

---

# Repository Structure

Vehicle_Speed_Detection/

├── results/

├── best.pt

├── Vehicle_Speed_Detection.ipynb

├── Vehicle_Detection_Report.pdf

├── requirements.txt

├── README.md

---

# Requirements

Main Libraries:

* Python 3.11
* Ultralytics YOLOv8
* OpenCV
* NumPy
* Pandas
* Matplotlib

Installation:

pip install -r requirements.txt

---

# How to Run

1. Open Vehicle_Speed_Detection.ipynb
2. Run notebook cells from top to bottom.
3. Load the trained model.
4. Perform vehicle detection.
5. Perform ByteTrack tracking.
6. Estimate vehicle speeds.
7. Generate output videos and statistics.

---

# Conclusion

This project demonstrates a complete vehicle detection, tracking, and speed estimation pipeline using YOLOv8 and ByteTrack.

Fine-tuning on a custom Palestine dataset improved adaptation to local traffic scenes and provided more relevant results for real-world deployment.
