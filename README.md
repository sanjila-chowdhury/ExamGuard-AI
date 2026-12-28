# ExamGuard AI: Automated Exam Hall Monitoring System

A computer vision system that watches exam-hall video and flags suspicious behaviour for an invigilator to review.

**CSE437 Computer Vision group project**, Daffodil International University

**Live demo:** https://examguard-ai.streamlit.app

![ExamGuard AI home screen](home.png)

> Every alert needs human review. It is not proof of cheating, and the model can miss behaviour or raise false alarms.

## Overview

A fine-tuned YOLOv8n model detects four behaviours: **mobile phone use, passing answers, turning head and looking down**. Detections are grouped into timed events, and the web app produces an annotated video, a CSV timeline and a snapshot of each event.

## Screenshots

![Annotated video results](video_results.png)
![Event timeline and snapshots](events.png)
![Photo detection](photo_results.png)

## How It Works

```mermaid
flowchart LR
    A[Exam video] --> B[Frame sampling]
    B --> C[YOLOv8n detector]
    C --> D[Event grouping]
    D --> E[Annotated video, CSV and snapshots]
```

## Dataset

Roboflow *exam cheating detector* dataset (Assyakur, 2023, CC BY 4.0). After removing 100 exact duplicates, 213 images remained: 170 train, 22 validation and 21 test.

## Results

HOG + Linear SVM, Faster R-CNN, YOLOv8n and RT-DETR-L were compared. YOLOv8n was deployed because it is small and fast on CPU.

| Metric | Validation | Test |
|---|---|---|
| mAP@0.5 | 0.576 | 0.551 |
| Precision | 0.774 | 0.821 |
| Recall | 0.453 | 0.511 |
| F1 | 0.571 | 0.630 |

The test set is small and contains some near-duplicates of training frames, so test scores are likely a little optimistic.

## Technologies

Python, PyTorch, Ultralytics YOLOv8, OpenCV and Streamlit

## Team


- Sanjila Shahan Chowdhury
- Mubas Sera Noon
- Md. Shawon Ahmed
- Ahsanur Rahman Nakib
- Mst. Tabassum Binte Zia Prova

**Course instructor:** Md. Shahriar Shakil

**Team repository:** https://github.com/Noon131/ExamGuard-AI

## My Contribution
I was responsible for the **dataset, exploratory data analysis (EDA) and preprocessing**.


