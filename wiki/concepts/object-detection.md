---
title: "Object Detection"
aliases: ["Object Detection"]
type: concept
tags: [computer-vision, detection, foundational-cv]
sources: [yolov1.pdf]
updated: 2026-05-10
---

# Object Detection

The computer vision task of localizing and classifying all instances of objects of interest in an image. The output is a set of **bounding boxes**, each annotated with a class label and confidence score.

---

## Task Definition

Given an image I, produce a set of predictions:

$$\{(b_k, c_k, s_k)\}_{k=1}^{N}$$

where:
- **b<sub>k</sub>** = bounding box (x, y, w, h) — center coordinates and dimensions
- **c<sub>k</sub>** ∈ {1, …, C} — class label
- **s<sub>k</sub>** ∈ [0, 1] — confidence score

The number of predictions N is not fixed — it is determined by the model at inference time (typically via post-processing such as [[non-maximum-suppression|Non-Maximum Suppression]]).

---

## Detection Paradigms

### Two-Stage (Region Proposal + Classification)

1. Generate region proposals (Selective Search, RPN)
2. Classify each proposed region

Examples: R-CNN, Fast R-CNN, Faster R-CNN.  
**Characteristic:** High accuracy, slow inference, dynamic computation graph (number of proposals varies). Not suitable for FHE inference.

### Single-Stage (Direct Regression)

Predict all boxes and classes in one forward pass on a fixed grid.

Examples: [[yolo|YOLO]], SSD, RetinaNet.  
**Characteristic:** Faster inference, fixed-size computation graph. The FHE-preferred paradigm. See [[single-stage-detection|Single-Stage Detection]].

---

## Evaluation Metric: Mean Average Precision (mAP)

**Intersection over Union (IOU):**
$$\text{IOU}(b, \hat{b}) = \frac{\text{area}(b \cap \hat{b})}{\text{area}(b \cup \hat{b})}$$

A prediction is **correct** if IOU ≥ threshold (typically 0.5) and class matches.

**Average Precision (AP):** Area under the precision-recall curve for a single class.

**mAP:** Mean of AP across all classes.

Standard benchmarks: PASCAL VOC 2007/2012, COCO (harder — uses multiple IOU thresholds).

---

## Relevance to Zero-Trust FHE Face Detection

Face detection is a special case of object detection with C=1 (face class). This simplification:
- Reduces output tensor size (no class probability distribution)
- Simplifies the loss function
- Potentially improves FHE performance (fewer operations)

The key constraint for FHE: the detection pipeline must be a **fixed, non-branching computation graph**. Two-stage detectors are ruled out. [[single-stage-detection|Single-Stage Detection]] and specifically [[yolo|YOLO]] are the primary candidates.

---

## See Also

[[single-stage-detection|Single-Stage Detection]] · [[bounding-box-regression|Bounding Box Regression]] · [[yolo|YOLO]]
