---
title: "Single-Stage Detection"
aliases: ["Single-Stage Detection"]
type: concept
tags: [object-detection, architecture, real-time, fhe-relevant]
sources: [yolov1.pdf]
updated: 2026-05-10
---

# Single-Stage Detection

An object detection paradigm that produces bounding box predictions and class probabilities in a **single forward pass** through a neural network, without a separate region proposal stage. The computation graph is **fixed and non-branching**, making single-stage detectors the preferred architecture for FHE inference.

---

## Contrast with Two-Stage Detection

| Property | Two-Stage (R-CNN family) | Single-Stage (YOLO, SSD) |
|----------|--------------------------|--------------------------|
| Forward passes | 2 (proposals + classification) | 1 |
| Proposals | Dynamic (N varies per image) | Fixed grid |
| Control flow | Branching (conditional on proposals) | None |
| FHE compatibility | ❌ Infeasible | ✅ Viable |
| Accuracy (typical) | Higher | Lower but improving |
| Speed (typical) | 0.5–18 fps | 45–155+ fps |

The branching problem in two-stage detectors: the number of region proposals varies per image. Under FHE, conditional branching requires either (a) TFHE gate evaluation (very slow) or (b) evaluating all branches and selecting — which defeats the purpose. Single-stage detectors eliminate this entirely.

---

## How Single-Stage Detection Works (YOLO formulation)

1. Divide the image into an S × S grid
2. For each cell, predict B bounding boxes and C class probabilities in one pass
3. Apply Non-Maximum Suppression (NMS) to eliminate duplicates

The output is a **deterministic, fixed-size tensor**: S×S×(B·5+C). No dynamic allocation. Every image produces the same-shaped output regardless of content.

This fixed-size property is the key to FHE compatibility: the entire inference can be expressed as a fixed arithmetic circuit over the input ciphertext.

---

## Speed-Accuracy Tradeoff

The tradeoff is governed by:

1. **Grid resolution (S):** Higher S → better localization of small objects, more computation (S² cells)
2. **Network depth:** More layers → higher representational capacity, more sequential operations (latency)
3. **Boxes per cell (B):** More boxes → better recall, larger output tensor
4. **Classes (C):** For face detection, C=1 — minimal class overhead

For FHE, a secondary tradeoff emerges: **multiplicative depth** (number of sequential non-linear operations) determines bootstrapping frequency, which dominates latency. The primary optimization target in FHE-adapted YOLO is reducing multiplicative depth while preserving detection accuracy.

---

## FHE-Specific Considerations

**What works well:**
- Conv layers: FHE-native (CKKS matrix multiplication)
- Fixed-grid output: no dynamic routing
- Single forward pass: latency is bounded and predictable

**What requires adaptation:**
- Activation functions (Leaky ReLU, ReLU): must be replaced with polynomial approximations
- Max pooling: replace with average pooling or smooth-max polynomial
- NMS: move to client-side post-processing

**The key insight:** Moving NMS to the client is architecturally sound in a zero-trust model. The server returns an encrypted tensor of all S²·B candidate boxes with scores. The client decrypts and runs NMS locally. The server never learns which boxes were selected.

---

## Examples of Single-Stage Detectors

| Detector | Year | Innovation |
|----------|------|-----------|
| [[yolo|YOLO]] v1 | 2016 | First single-stage real-time detector; grid-based regression |
| SSD | 2016 | Multi-scale feature maps; anchor boxes at multiple layers |
| YOLOv2 | 2017 | Anchor boxes; batch norm; higher resolution |
| YOLOv3 | 2018 | Multi-scale predictions; Darknet-53 backbone |
| RetinaNet | 2017 | Focal loss to address class imbalance |
| YOLO-Face | 2021 | YOLO adapted specifically for face detection |

---

## See Also

[[object-detection|Object Detection]] · [[bounding-box-regression|Bounding Box Regression]] · [[yolo|YOLO]]
