# Exam Cheating Detection System

An AI-powered exam monitoring system that automatically detects cheating behaviors in examination rooms using Computer Vision, Pose Estimation, and Deep Learning.

> Scientific research project (4/2024) — [VietAIMEM/Detect_Cheating_Room](https://github.com/VietAIMEM/Detect_Cheating_Room)
> **The data I’ve pushed to Hugging Face:** [vietkemmai/data_detect_cheating_room](https://huggingface.co/datasets/vietkemmai/data_detect_cheating_room)

## Overview

Academic dishonesty remains a significant challenge in educational environments. This project aims to develop an intelligent surveillance system capable of detecting suspicious behaviors during examinations through real-time camera monitoring.

The system utilizes the YOLOv8-Pose model to estimate human poses and classify student behaviors based on upper-body keypoints.

---

## Repository Structure

```text
Detect_Cheating_Room/
├── Make_labels_real13_04.ipynb   # Automatic data annotation notebook (YOLOv8x-Pose-P6)
├── train4/                       # Training run output (YOLOv8n-Pose, 100 epochs)
│   ├── args.yaml                 # Training configuration
│   ├── results.csv               # Per-epoch training metrics
│   ├── results.png               # Training curves
│   ├── weights/
│   │   ├── best.pt               # Best checkpoint
│   │   └── last.pt               # Final checkpoint
│   ├── confusion_matrix*.png     # Confusion matrices (raw / normalized)
│   ├── PoseF1_curve.png / PosePR_curve.png / PoseP_curve.png / PoseR_curve.png
│   ├── BoxF1_curve.png  / BoxPR_curve.png  / BoxP_curve.png  / BoxR_curve.png
│   ├── labels.jpg / labels_correlogram.jpg
│   ├── train_batch*.jpg          # Training batch samples
│   ├── val_batch*_labels.jpg     # Validation ground-truth samples
│   ├── val_batch*_pred.jpg       # Validation prediction samples
│   └── events.out.tfevents.*     # TensorBoard logs
├── Cheat_room_doc.pdf            # Project report document
└── README.md
```

---

## Objectives

* Automatically detect cheating behaviors during examinations.
* Monitor students in real time.
* Store evidence images for reporting and analysis.
* Build a dataset for future model improvement and retraining.
* Reduce manual labeling efforts through automatic annotation tools.

---

## Key Features

### 1. Cheating Behavior Detection

The system currently supports three behavior classes:

| Class        | Description                                          |
| ------------ | ---------------------------------------------------- |
| Normal       | Student behaves normally during the exam             |
| Looking Side | Looking left or right to copy answers or communicate |
| Looking Down | Looking down at hidden notes or mobile devices       |

### 2. Human Pose Estimation

* Based on YOLOv8n-Pose
* Tracks 13 upper-body keypoints
* Real-time video processing

### 3. Evidence Collection

When suspicious behavior is detected, the system can:

* Capture evidence images
* Record timestamps
* Store information in a database

### 4. Automatic Data Annotation

* Uses a pre-trained YOLOv8x-Pose-P6 model
* Automatically generates pose labels
* Significantly reduces dataset preparation time

See [Make_labels_real13_04.ipynb](Make_labels_real13_04.ipynb) for the annotation pipeline.

---

## System Architecture

```text
Camera
   │
   ▼
YOLOv8 Pose Estimation
   │
   ▼
Feature Extraction
   │
   ▼
Behavior Classification
   │
   ├── Normal
   ├── Looking Side
   └── Looking Down
   │
   ▼
Alert & Evidence Storage
   │
   ▼
MongoDB Database
```

---

## Dataset

The dataset was collected manually from multiple participants performing different exam-related behaviors under various viewing angles.

**Available on Hugging Face:** [vietkemmai/data_detect_cheating_room](https://huggingface.co/datasets/vietkemmai/data_detect_cheating_room)

### Classes

```text
0 - Normal
1 - Looking_Side
2 - Looking_Down
```

### Dataset Size

| Dataset        | Samples                 |
| -------------- | ----------------------- |
| Training Set   | ~4,000 images per class |
| Validation Set | ~1,000 images per class |

### Annotation Format

Each sample contains:

```text
image.jpg
label.txt
```

The label file includes:

* Bounding box coordinates
* 13 body keypoints
* Class label

---

## Model Training

### Installation

```bash
pip install ultralytics
pip install opencv-python
pip install pymongo
```

### Train Model

```bash
yolo pose train \
  data=data.yaml \
  model=yolov8n-pose.pt \
  epochs=100 \
  batch=16 \
  imgsz=640
```

The configuration used for the published checkpoint ([train4/args.yaml](train4/args.yaml)):

| Parameter      | Value                  |
| -------------- | ---------------------- |
| Model          | YOLOv8n-Pose (pretrained) |
| Epochs         | 100                    |
| Batch size     | 16                     |
| Image size     | 640                    |
| Optimizer      | auto (lr0=0.01)        |
| Augmentation   | mosaic, fliplr=0.5, HSV, scale=0.5, translate=0.1 |

### Validation

```bash
yolo pose val \
  model=train4/weights/best.pt \
  data=data.yaml
```

---

## Results

Final metrics after 100 epochs ([train4/results.csv](train4/results.csv)):

| Metric            | Box    | Pose   |
| ----------------- | ------ | ------ |
| Precision         | 0.919  | 0.865  |
| Recall            | 0.925  | 0.867  |
| mAP@0.50          | 0.949  | 0.872  |
| mAP@0.50:0.95     | 0.926  | 0.694  |

Training curves and visual outputs are available in the [train4/](train4) folder:

* [results.png](train4/results.png) — loss and metric curves
* [confusion_matrix.png](train4/confusion_matrix.png) — per-class confusion matrix
* [val_batch0_pred.jpg](train4/val_batch0_pred.jpg) — validation predictions

The model detects cheating-related behaviors in real time. Experimental results demonstrate promising performance for research purposes; additional real-world exam room data is required to improve robustness and deployment readiness.

---

## Running the System

```bash
python main.py
```

Using a webcam:

```bash
python detect.py --source 0
```

Using an IP camera:

```bash
python detect.py --source rtsp://...
```

---

## Database Design

### ExamCheatingEvent

```json
{
  "id": "",
  "action_type": "",
  "evidence_image": "",
  "timestamp": "",
  "exam_id": "",
  "subject_id": "",
  "confirmed": false
}
```

### ActionType

```json
{
  "id": "",
  "name": ""
}
```

### TrainingImage

```json
{
  "id": "",
  "image": "",
  "action_type": ""
}
```

---

## Future Improvements

* Mobile phone detection.
* Multi-student interaction analysis.
* Multi-camera support.
* Real-time monitoring dashboard.
* Continuous model retraining from newly collected data.
* Deployment on Edge AI devices such as Jetson Nano and Raspberry Pi.

---

## References

* [Ultralytics YOLOv8 Documentation](https://docs.ultralytics.com/)
* LearnOpenCV
* [MongoDB Documentation](https://www.mongodb.com/docs/)
* Computer Vision: Algorithms and Applications (Richard Szeliski)
* Machine Learning Basics
* Deep Learning Fundamentals

---

## License

This project is developed for academic and research purposes only.

Scientific research 2024
