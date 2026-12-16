---
title: 'SignWise: Singapore Road Sign Recognition'
subtitle: 'YOLOv8, MobileNetV3, PyTorch, Python, Roboflow'
date: 2026-08-31 12:00:00 +0000
description: A two-stage system that finds and names 19 types of Singapore road sign in dashcam video. A single-class YOLOv8 finds the signs and MobileNetV3 names them. F1 0.91 on held-out test, 0.73 to 0.78 on drives it never saw.
featured_image: '/images/Projects/AI_ML/SignWise_compare.gif'
---

<div class="tag-container">
  <span>YOLOv8</span>
  <span>MobileNetV3</span>
  <span>PyTorch</span>
  <span>Python</span>
  <span>Roboflow</span>
</div>

## Project Overview

**Team project, 5 members** (RSE4207 AI & ML, SIT). **My part:** recorded the dashcam drives, led the technical work and ran experiment.

Public sign datasets mostly hold close, centred crops. On a real dashcam a sign is often far away and under 25 px wide. We recorded and labelled our own Singapore drives, then built a system that finds and names 19 sign types in full 1920 px frames.

---

## Watch It In Action

<video width="100%" controls>
    <source src="/images/Projects/AI_ML/SignWise_demo.mp4" type="video/mp4">
</video>

*18 s on a drive the model never saw in training or tuning. "System D" in the corner is the final system. Number plates blurred.*

---

## What I Built

### Two-Stage Pipeline

![SignWise pipeline](/images/Projects/AI_ML/pipeline.png)

- **Stage 1, find:** YOLOv8n trained with one class, "sign", on the full 1920 px frame
- **Stage 2, name:** MobileNetV3-Large names each crop as one of 19 classes or "Other sign"
- **Score:** detector confidence x name probability, box kept at 0.30 or above

### Dataset
- **824 daytime frames** and **454 night frames** from our own dashcam, labelled with polygons in Roboflow
- **285-frame fresh drive** sampled every 6 s and labelled before any model saw it
- **2,895 public sign crops** added to the namer, shrunk to 12 to 48 px so they look like distant signs

### Evaluation Setup
- Splits keep **whole video clips** together, so one physical sign never appears in both train and test
- Every choice made on validation. Test scored once
- Three extra sets the system never trained or tuned on: another day, night, and the fresh drive

---

## Technical Implementation

### Core Technologies
- **YOLOv8n (Ultralytics):** single-class sign finder, COCO weights
- **MobileNetV3-Large (PyTorch):** crop namer, ImageNet weights, 224 px input
- **HOG + SVM (scikit-learn):** classical baseline on the same crops
- **Roboflow:** labelling and dataset versions
- **Hardware:** one laptop, RTX 4050 6 GB

### Programming Approach
- **One training script for every detector run**, so runs differ only in the flags passed
- **Win rule written before each experiment**, usually more than 0.03 F1
- **Unreadable signs marked as ignored**, PASCAL VOC style, so they count as neither a find nor a miss

---

## Key Challenges Solved

### Data Leakage in the Random Split
**Challenge:** Neighbouring video frames are almost identical. Roboflow's random frame split put the same sign in train and validation.  
**Solution:** Split by whole clip. On the first 500 frames, mAP50 fell from **0.575 to 0.27**. Every result after that uses clip splits.

### Small, Distant Signs
**Challenge:** The median sign is 31 px wide in a 1920 px frame. A third are under 25 px.  
**Solution:** Raised the input size. With labels held fixed, mAP50 went from **0.27 to 0.41** between 640 and 960 px, and from **0.57 to 0.64** between 1280 and 1920 px. At 1920 px the 6 GB GPU fits 2 images, so gradients are accumulated to an effective batch of 64.

### One Detector Mixed Up Similar Signs
**Challenge:** A single YOLO had to find and name 19 classes from thin data. Some classes had 2 to 14 examples. It read round Height limit signs as Speed limit.  
**Solution:** Split finding from naming. The finder learns from every sign at once, and the namer can also learn from public crops. On the same data, F1 rose from **0.61 to 0.87** and wrong names on validation dropped from **23 to 0**.

![YOLO alone vs two-stage confusion matrices](/images/Projects/AI_ML/confusion_matrices.png)

*Left: YOLO alone gives confident wrong names. Right: the two-stage system only misses.*

---

## Code Highlights

#### Two-stage inference: YOLO finds, MobileNet names
```python
r = det.predict(str(img), imgsz=1920, conf=tse.CONF_AP, max_det=100, verbose=False)[0]
boxes = r.boxes.xyxy.cpu().tolist()
if boxes:
    with torch.no_grad():
        q = torch.softmax(comb(s3.crops_of(im, boxes).to(dev)), 1).cpu()
    for b, s, c, pr in zip(boxes, r.boxes.conf.tolist(), q.argmax(1).tolist(), q.max(1).values.tolist()):
        if c < len(names):                     # drop "Other sign"
            dd.append((img.name, c, s * pr, b))  # score = detector conf x name prob
```

---

## Results & Performance

![F1 per test set](/images/Projects/AI_ML/results_by_set.png)

| Set | Signs | Precision | Recall | F1 |
|-----|-------|-----------|--------|----|
| Test (held out, same day as training) | 95 | 0.91 | 0.91 | **0.91** |
| Another day | 124 | 0.78 | 0.76 | 0.77 |
| Night | 485 | 0.85 | 0.73 | 0.78 |
| Fresh drive, labelled blind | 231 | 0.64 | 0.85 | 0.73 |

The system meets the 0.80 target on test but not on new drives. That gap is the main result.

### What Generalises and What Doesn't
- **Naming holds up.** At night the namer names 95% of the signs it is given. On a different dashcam (public SG-Road-Signs set) it names 92%.
- **Finding drops.** The detector boxes 77% of signs at night against 91% by day, and 74% on the other camera.
- **More data helps. A bigger model did not.** YOLOv8s is 3.7x larger and did not beat YOLOv8n. Longer training tied. 151 targeted crops took a never-seen class from 0 to 10 of 17.

### Technical Specifications

| Component | Technology |
|-----------|-----------|
| Finder | YOLOv8n, single class, 1920 px, 3.0 M params |
| Namer | MobileNetV3-Large, 224 px, 19 classes + Other sign |
| Baseline | HOG + SVM, 0.89 test crop accuracy (MobileNet 1.00) |
| Speed | 49.7 ms per frame, about 20 fps, RTX 4050 laptop |
| Data | Own dashcam footage, day and night, plates blurred |
| Language | Python 3 |

---

## Additional Tests

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 30px; margin: 40px 0;">
    <div style="text-align: center;">
        <img src="/images/Projects/AI_ML/SignWise_night.gif" style="width: 100%; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);">
        <p style="margin-top: 15px; font-weight: bold;">Night Drive</p>
        <p style="margin-top: 5px; color: #666; font-size: 0.9em;">Stop and Turn left only, two rare classes, named right</p>
    </div>
    <div style="text-align: center;">
        <img src="/images/Projects/AI_ML/failures.jpg" style="width: 100%; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);">
        <p style="margin-top: 15px; font-weight: bold;">Where It Fails</p>
        <p style="margin-top: 5px; color: #666; font-size: 0.9em;">(a) car badge read as Give way (b) real sign we forgot to label (c) class never seen in training (d) night miss on a large sign</p>
    </div>
</div>

---
