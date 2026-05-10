---
title: "YOLOv1: You Only Look Once"
aliases: ["YOLOv1", "YOLOv1: You Only Look Once"]
type: source
tags: [object-detection, single-stage, real-time, cnn, foundational-cv]
sources: [yolov1.pdf]
updated: 2026-05-10
---

# YOLOv1: You Only Look Once

**Full title:** You Only Look Once: Unified, Real-Time Object Detection  
**Authors:** Joseph Redmon, Santosh Divvala, Ross Girshick, Ali Farhadi  
**Year:** 2016 (arXiv:1506.02640v5)  
**Category:** Foundational CV  
**Relevance to project:** Defines the single-stage detector architecture that is the primary candidate for FHE adaptation. Understanding its mathematical structure and architectural design is prerequisite to FHE compatibility analysis.

---

## Summary

YOLO reframes object detection as a **single regression problem**: one forward pass of a convolutional network maps an input image directly to a tensor of bounding box coordinates and class probabilities. No region proposals, no multi-stage pipeline. This architectural decision — a fixed-size computation graph with no conditional branching — is what makes YOLO the most promising foundation for FHE-based inference.

The paper establishes a clear speed-accuracy tradeoff curve: YOLO at 45 fps / 63.4% mAP and Fast YOLO at 155 fps / 52.7% mAP on PASCAL VOC 2007, versus Faster R-CNN at 7 fps / 73.2% mAP. The 10× speedup over near-real-time detectors comes from eliminating the region proposal stage, not from model compression.

The key weakness is localization accuracy: 19% of YOLO's errors are localization errors versus 8.6% for Fast R-CNN. This is a structural consequence of the coarse S×S grid — each cell is responsible for a spatial region, and objects near cell boundaries are harder to localize precisely.

---

## Mathematical Structure

### Output Tensor

The central abstraction: YOLO predicts a single tensor of shape:

$$\text{Output} \in \mathbb{R}^{S \times S \times (B \cdot 5 + C)}$$

For PASCAL VOC: **S=7, B=2, C=20 → 7×7×30 tensor**  
For face detection adaptation: **C=1** (face / no face) → 7×7×12 or adjustable with S

Each of the S² grid cells encodes:
- **B bounding boxes**, each with 5 values: (x, y, w, h, confidence)
- **C class probabilities**: one set shared across all B boxes per cell

Total parameters in output: 7×7×30 = **1,470 values per image**

### Bounding Box Parameterization

Coordinates are normalized and bounded:
- **(x, y)**: center of box relative to grid cell bounds → ∈ [0, 1]
- **(w, h)**: relative to full image dimensions → ∈ [0, 1]
- **confidence**: Pr(Object) × IOU<sup>truth</sup><sub>pred</sub>

At test time, class-specific confidence per box:

$$\text{Score}(c, j) = \underbrace{\Pr(\text{Class}_c \mid \text{Object})}_{\text{cell class prob}} \times \underbrace{\Pr(\text{Object}) \times \text{IOU}^{\text{truth}}_{\text{pred}}}_{\text{box confidence}}$$

This unified score encodes both *what* (class probability) and *where* (localization quality) in a single scalar per (class, box) pair.

### Multi-Part Loss Function

$$\mathcal{L} = \lambda_{\text{coord}} \sum_{i=0}^{S^2} \sum_{j=0}^{B} \mathbb{1}^{\text{obj}}_{ij} \left[(x_i - \hat{x}_i)^2 + (y_i - \hat{y}_i)^2\right]$$

$$+ \lambda_{\text{coord}} \sum_{i=0}^{S^2} \sum_{j=0}^{B} \mathbb{1}^{\text{obj}}_{ij} \left[(\sqrt{w_i} - \sqrt{\hat{w}_i})^2 + (\sqrt{h_i} - \sqrt{\hat{h}_i})^2\right]$$

$$+ \sum_{i=0}^{S^2} \sum_{j=0}^{B} \mathbb{1}^{\text{obj}}_{ij}(C_i - \hat{C}_i)^2 + \lambda_{\text{noobj}} \sum_{i=0}^{S^2} \sum_{j=0}^{B} \mathbb{1}^{\text{noobj}}_{ij}(C_i - \hat{C}_i)^2$$

$$+ \sum_{i=0}^{S^2} \mathbb{1}^{\text{obj}}_{i} \sum_{c \in \mathcal{C}} (p_i(c) - \hat{p}_i(c))^2$$

**Parameters and their rationale:**

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| λ<sub>coord</sub> | 5 | Up-weight localization; compensates for class-imbalanced gradient |
| λ<sub>noobj</sub> | 0.5 | Down-weight empty cells; prevents gradient from object-free cells overwhelming training |
| √w, √h | square root | Normalizes error scale: small errors in small boxes penalized more than small errors in large boxes |

**Design weakness acknowledged by authors:** Sum-squared error does not directly optimize mAP. It treats all spatial cells equally regardless of whether they contribute to detections. Later YOLO versions (v2, v3) replace this with anchor-box formulations and better loss terms.

### Speed-Accuracy Tradeoff: Mathematical Basis

FPS is determined primarily by network depth (number of layers through which activations must be computed sequentially) and the size of the dominant convolution operations.

**YOLO vs Fast YOLO architectural comparison:**

| Property | YOLO | Fast YOLO |
|----------|------|-----------|
| Conv layers | 24 | 9 |
| FC layers | 2 | 2 |
| Filters in key layers | up to 1024 | fewer |
| mAP (VOC 2007) | 63.4% | 52.7% |
| FPS (Titan X) | 45 | 155 |
| FPS ratio | 1× | ~3.4× |

The 3.4× speedup from 24→9 convolutional layers is sub-linear because the two FC layers (dominant in parameter count but not in FLOPs) are shared. The bulk of compute is in the later conv layers (14×14×1024 → 7×7×1024 at stride 2), not the early layers.

**Compute profile of key YOLO layers (approximate):**

```
Input:      448×448×3
Conv 7×7×64-s2:   112×112×64    → ~25M FLOPs
MaxPool 2×2:      56×56×64
Conv 3×3×192:     56×56×192     → ~110M FLOPs
...
Conv 3×3×1024×2:  7×7×1024      → dominant
FC 4096:          4096 units     → 7×7×1024×4096 ≈ 206M FLOPs
FC 7×7×30:        1470 units     → 6M FLOPs
```

The 4096-unit FC layer after the final conv block is computationally significant and **FHE-friendly** (pure matrix multiply — no non-linearity until after). This is a structural advantage for FHE adaptation.

---

## Architectural Design

### Layer Structure

```
Input (448×448×3)
  │
  ├─ Conv 7×7×64, stride 2  → 224×224×64
  ├─ MaxPool 2×2            → 112×112×64
  ├─ Conv 3×3×192           → 112×112×192
  ├─ MaxPool 2×2            → 56×56×192
  │
  ├─ [Conv 1×1×128, Conv 3×3×256, Conv 1×1×256, Conv 3×3×512] → 56×56×512
  ├─ MaxPool 2×2            → 28×28×512
  │
  ├─ [Conv 1×1×256, Conv 3×3×512] ×4
  ├─ [Conv 1×1×512, Conv 3×3×1024]  → 28×28×1024
  ├─ MaxPool 2×2            → 14×14×1024
  │
  ├─ [Conv 1×1×512, Conv 3×3×1024] ×2
  ├─ [Conv 3×3×1024, Conv 3×3×1024-s2] → 7×7×1024
  ├─ [Conv 3×3×1024, Conv 3×3×1024]    → 7×7×1024
  │
  ├─ FC 4096 (+ Leaky ReLU)
  └─ FC 7×7×30 = 1470 (linear activation)
```

### Key Design Choices and Their Rationale

**1×1 reduction layers before 3×3 convolutions:**  
Borrowed from Network-in-Network (Lin et al., 2013). The 1×1 conv reduces channel depth before the expensive 3×3 conv, cutting FLOPs without significant loss of representational power. This is a standard channel bottleneck.

**Leaky ReLU (not standard ReLU):**
$$\phi(x) = \begin{cases} x & \text{if } x > 0 \\ 0.1x & \text{otherwise} \end{cases}$$
Avoids "dying neuron" problem on negative activations. Slope 0.1 was chosen empirically. **FHE note:** this is a piecewise linear function — not polynomial. To evaluate under FHE (CKKS), it must be approximated by a polynomial, e.g., via minimax polynomial approximation or composite polynomial methods.

**Linear activation on final layer:**  
The output layer uses a linear (identity) activation. This is unconditionally FHE-compatible — no approximation needed.

**Two FC layers at the end:**  
The transition from spatial feature maps (7×7×1024) to the prediction tensor (7×7×30) goes through a bottleneck: 7×7×1024 → FC 4096 → FC 1470. This is unusual; later architectures avoid FC layers. For FHE, FC layers are matrix multiplications — expensive in ciphertext arithmetic but straightforward to implement.

**Pretrain at 224×224, fine-tune at 448×448:**  
ImageNet pretraining uses 224×224 (standard). Detection fine-tuning doubles resolution for fine-grained spatial localization. This means FHE inference must handle 448×448 inputs — higher resolution increases ciphertext packing complexity.

### Why Not Inception Modules?

GoogLeNet (which inspired YOLO's architecture) uses inception modules — parallel paths with different kernel sizes. YOLO replaces these with the simpler 1×1→3×3 bottleneck pattern. For FHE, this simplification is advantageous: fewer parallel branches means simpler circuit topology.

---

## Key Claims

- Single forward pass → bounding boxes + class probabilities (no region proposals required)
- YOLO at 45 fps achieves 63.4% mAP on VOC 2007; Fast YOLO at 155 fps achieves 52.7%
- Faster R-CNN achieves 73.2% mAP at 7 fps (10% higher mAP, 6× slower)
- YOLO's error profile: 19% localization, 4.75% background false positive
- Fast R-CNN's error profile: 8.6% localization, 13.6% background false positive
- Fast R-CNN + YOLO ensemble: 75.0% mAP (+3.2% over Fast R-CNN alone) — proves complementary error profiles
- On artwork generalization: YOLO 53.3% AP, R-CNN 10.4% AP — YOLO degrades far less

---

## Key Entities

[[yolo|YOLO]] · [[joseph-redmon|Joseph Redmon]] · [[darknet|Darknet]]

## Key Concepts

[[object-detection|Object Detection]] · [[single-stage-detection|Single-Stage Detection]] · [[bounding-box-regression|Bounding Box Regression]]

---

## FHE Compatibility Analysis

| Component | Status | Notes |
|-----------|--------|-------|
| Conv layers | ✅ Compatible | Linear; CKKS native |
| 1×1 reduction layers | ✅ Compatible | Linear |
| Fully connected layers | ✅ Compatible | Matrix multiply |
| Linear output activation | ✅ Compatible | Identity function |
| Leaky ReLU | ❌ Requires approximation | Polynomial approx needed; depth cost |
| Max pooling | ⚠️ Requires approximation | Replace with avg pooling or smooth-max |
| Non-max suppression | ❌ Move to client | Comparison/argmax; infeasible server-side |
| Grid-cell responsibility assignment | ✅ Fixed structure | No dynamic branching |

**Net assessment:** YOLO's fixed-graph, single-pass structure is the strongest argument for FHE viability. The primary engineering work is in activation function approximation and pooling substitution. NMS must be delegated to the client (reveals only final detections to client, not intermediate activations — acceptable in zero-trust model).

---

## Contradictions & Open Questions

- No contradictions with existing wiki content (first source).
- **Open:** What polynomial degree for Leaky ReLU approximation preserves YOLO detection accuracy? Typical FHE-ML papers use degree 2–4 composite polynomials.
- **Open:** Does moving NMS to client leak information about the number of detections in an image? (Could reveal presence/absence of faces even without coordinates.)
- **Open:** YOLO was designed for 20-class PASCAL VOC. Adapting to face-only detection (C=1) should improve both accuracy and FHE cost — smaller output tensor, simpler loss.

---

## Raw Source

`raw/yolov1.pdf` / `raw/yolov1.md`
