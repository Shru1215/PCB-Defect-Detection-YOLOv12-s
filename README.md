# PCB Defect Detection Using YOLOv12-s


## Project Overview
This project focuses on automated defect detection in
Printed Circuit Boards (PCBs) using deep learning.
The DeepPCB dataset is used to train and evaluate
a YOLO-based object detection model.

## Objectives
- Detect and classify PCB defects.
- Identify defect locations using bounding boxes.
- Improve automated PCB inspection.
- Evaluate model performance.

## Dataset
DeepPCB dataset contains six defect categories:

- Open Circuit
- Short Circuit
- Mousebite
- Spur
- Spurious Copper
- Missing Hole

Dataset: https://github.com/tangsanli5201/DeepPCB

## Technologies Used
- Python
- YOLO
- PyTorch
- Ultralytics
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Methodology
1. Dataset collection
2. Image preprocessing
3. Annotation conversion and label synchronization
4. Training and validation data preparation
5. Model training
6. Performance evaluation
7. Result visualization

## Experimental Results

| Metric | Value |
|---|---|
| Precision | 97.95% |
| Recall | 95.66% |
| mAP@50 | 98.61% |
| mAP@50-95 | 68.80% |

These are recorded preliminary validation results.
The model configuration and class mapping require
further verification.

## Result Visualization

### Class-wise mAP@50
![Class-wise mAP50](Results/classwise_map50.png)

### Defect Distribution
![Defect Distribution](Results/validation_defect_distribution.png)

### Training Performance
![Training Performance](Results/training_performance.png)

### Training Loss
![Training Loss](Results/training_loss.png)

## Applications
- PCB quality inspection
- Electronics manufacturing
- Industrial defect detection

## Acknowledgement
This project was developed as a team academic project
at KLE Technological University, Hubballi.
