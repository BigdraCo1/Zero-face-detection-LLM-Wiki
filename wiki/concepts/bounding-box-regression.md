---
title: "Bounding Box Regression"
aliases: ["Bounding Box Regression"]
type: concept
tags: [object-detection, regression, localization, fhe-relevant]
sources: [yolov1.pdf]
updated: 2026-05-10
---

# Bounding Box Regression

The formulation of object localization as a regression problem: given an image (or feature map), predict the real-valued parameters that define a bounding box. This is in contrast to sliding-window classification approaches, where localization emerges from dense discrete evaluation rather than direct prediction.

---

## Box Parameterization

A bounding box is typically represented as a 4-tuple. YOLO v1 uses:

$$b = (x, y, w, h)$$

where:
- **(x, y)**: center of the box, expressed as offset from the top-left corner of the responsible grid cell, normalized to [0, 1]
- **(w, h)**: width and height of the box, normalized by the full image dimensions, ∈ [0, 1]

This parameterization has specific properties:
- All values bounded in [0, 1] → numerically stable
- (x, y) are cell-relative → different cells predict different regions without coordinate overlap
- (w, h) are image-relative → a single predictor can describe boxes of any absolute size

---

## Confidence Score

Each predicted box includes a **confidence score**:

$$\text{conf} = \Pr(\text{Object}) \times \text{IOU}^{\text{truth}}_{\text{pred}}$$

- If no object is present in the cell: target = 0
- If object is present: target = actual IOU between predicted box and ground truth

This scalar encodes both the *presence* of an object and the *quality* of the localization in a single learnable quantity.

---

## Loss Function Design for Regression

YOLO's localization loss uses sum-squared error with two design choices to handle scale:

**√(w), √(h) instead of w, h:**

$$\mathcal{L}_{\text{size}} = \left(\sqrt{w} - \sqrt{\hat{w}}\right)^2 + \left(\sqrt{h} - \sqrt{\hat{h}}\right)^2$$

**Why:** A 2-pixel error on a 10-pixel box is severe (IOU impact large). The same error on a 200-pixel box is negligible. Using √ compresses the scale and makes the gradient more proportional to the relative error.

**λ<sub>coord</sub> = 5:**  
Coordinate loss is upweighted because most grid cells contain no object. Without upweighting, gradient from object-containing cells is overwhelmed by the many empty cells.

---

## Responsible Predictor Assignment

YOLO predicts B=2 boxes per cell. At training time, only one predictor is updated per ground truth box — the one with the **highest current IOU** with the ground truth.

This "responsibility" assignment leads to predictor specialization: over training, different predictors converge to handle different aspect ratios and sizes. This is an implicit form of anchor diversity achieved without explicit anchor box design.

**FHE note:** Responsibility assignment is a conditional operation (argmax over IOU). This occurs only at *training time*, not inference. At inference, all B boxes per cell are returned as candidates. The argmax/selection happens in NMS post-processing — which in the zero-trust architecture runs client-side.

---

## From Regression to Detections: Inference Pipeline

```
Encrypted image
    ↓ [FHE forward pass — server]
Encrypted 7×7×30 tensor
    ↓ [decrypt — client]
Raw (x,y,w,h,conf,class_probs) for all 7×7×2 = 98 boxes
    ↓ [threshold on confidence — client]
Filtered candidates
    ↓ [NMS — client]
Final detections
```

The regression output (the tensor) is continuous and structured — ideal for FHE. The discrete selection (NMS, thresholding) is post-processing that requires comparisons, which is expensive in FHE and architecturally appropriate to delegate to the client.

---

## Regression vs Classification for Localization

| Approach | Mechanism | FHE Suitability |
|----------|-----------|-----------------|
| Sliding window | Dense classifier evaluation | Poor (N forward passes) |
| Region proposal | Classifier on proposals | Poor (dynamic N) |
| Direct regression (YOLO) | Single-pass, fixed output | ✅ Good |
| Anchor-based regression (YOLOv2+) | Regression relative to anchors | ✅ Good (same graph structure) |

---

## See Also

[[object-detection|Object Detection]] · [[single-stage-detection|Single-Stage Detection]] · [[yolo|YOLO]]
