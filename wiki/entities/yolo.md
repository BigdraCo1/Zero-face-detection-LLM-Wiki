---
title: "YOLO"
aliases: ["YOLO", "You Only Look Once"]
type: entity
tags: [detector, single-stage, real-time, foundational-cv, fhe-candidate]
sources: [yolov1.pdf]
updated: 2026-05-10
---

# YOLO (You Only Look Once)

A family of single-stage, real-time object detectors that reformulate detection as a regression problem. The primary FHE adaptation candidate for zero-trust face detection due to its fixed-graph, single-pass architecture.

**Original paper:** Redmon et al., 2016 (arXiv:1506.02640)  
**Lead author:** [[joseph-redmon|Joseph Redmon]]  
**Framework:** [[darknet|Darknet]]  
**Project page:** http://pjreddie.com/yolo/

---

## Architecture Summary (v1)

- **Input:** 448×448×3 image
- **Backbone:** 24 convolutional layers (GoogLeNet-inspired, 1×1 reduction + 3×3 conv pattern)
- **Head:** 2 fully connected layers → 7×7×30 output tensor
- **Activation:** Leaky ReLU (slope 0.1) throughout; linear on final layer
- **Output:** S×S×(B·5+C) tensor; for VOC: **7×7×30**

## Performance (PASCAL VOC 2007)

| Variant | mAP | FPS | Notes |
|---------|-----|-----|-------|
| Fast YOLO | 52.7% | 155 | 9 conv layers; fastest on record |
| YOLO | 63.4% | 45 | Base model; real-time |
| YOLO VGG-16 | 66.4% | 21 | VGG backbone; not real-time |

## Version History

| Version | Year | Key Innovation |
|---------|------|----------------|
| v1 | 2016 | Single-stage regression; grid detection |
| v2 / YOLO9000 | 2017 | Anchor boxes; batch normalization; multi-scale training |
| v3 | 2018 | Darknet-53 backbone; multi-scale predictions at 3 resolutions |
| v4 | 2020 | CSPNet backbone; PANet; mosaic augmentation |
| v5–v10 | 2020–2024 | Community forks; architectural refinements (Ultralytics lineage) |
| YOLO-Face | 2021 | YOLO adapted specifically for face detection |

---

## FHE Relevance

YOLO v1 is the best-studied baseline for FHE adaptation:

**Advantages:**
- Single forward pass → fixed arithmetic circuit
- No dynamic branching
- Large fraction of compute is in FHE-native linear operations (conv, FC)
- C=1 (face-only) reduces output tensor to 7×7×12 — lower ciphertext cost

**Challenges requiring adaptation:**
- Leaky ReLU → polynomial approximation (degree 2–4 typically)
- Max pooling → average pooling or polynomial smooth-max
- NMS → must move to client-side in zero-trust architecture

**FHE-adapted variants under investigation:**
- Replace all activations with low-degree polynomial approximations
- Replace max pooling with average pooling (FHE-compatible, small accuracy loss)
- Reduce S (grid size) or B (boxes per cell) to lower multiplicative depth

---

## See Also

[[yolov1|YOLOv1]] (source) · [[joseph-redmon|Joseph Redmon]] · [[single-stage-detection|Single-Stage Detection]] · [[object-detection|Object Detection]] · [[bounding-box-regression|Bounding Box Regression]]
