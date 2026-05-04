# You Only Look Once: Unified, Real-Time Object Detection

**Authors:** Joseph Redmon, Santosh Divvala, Ross Girshick, Ali Farhadi  
**Affiliations:** University of Washington, Allen Institute for AI, Facebook AI Research  
**Published:** May 2016 (arXiv:1506.02640v5)  
**Project:** http://pjreddie.com/yolo/

## Abstract

YOLO presents a new approach to object detection by framing it as a regression problem to spatially separated bounding boxes and class probabilities. A single neural network predicts bounding boxes and class probabilities directly from full images in one evaluation. The entire pipeline is a single network optimized end-to-end on detection performance.

**Key claims:**
- Base YOLO model processes images at 45 fps in real-time on Titan X GPU
- Fast YOLO achieves 155 fps while maintaining 2× mAP of other real-time detectors
- Makes fewer false positives on background than state-of-the-art systems (R-CNN, DPM)
- Learns generalizable representations; outperforms DPM and R-CNN on cross-domain tasks (e.g., artwork)
- Main limitation: more localization errors, struggles with small objects

---

## Introduction

### Problem Statement

Current object detection systems repurpose classifiers to perform detection by:
1. Running classifiers at multiple locations and scales (sliding window, DPM)
2. Generating region proposals then classifying (R-CNN)

Both approaches require complex, multi-stage pipelines that are slow and difficult to optimize end-to-end.

### YOLO's Core Innovation

**Reformulate detection as a single regression problem:** image pixels → bounding box coordinates + class probabilities.

**Pipeline simplicity:**
1. Resize image to 448×448
2. Run single convolutional network
3. Threshold detections by model confidence

**Benefits:**
- Reasons globally about the image (sees full context at training and test time)
- Fewer background false positives than region proposal methods
- Generalizes better to new domains and unusual inputs
- Extremely fast (can process streaming video with <25ms latency)

---

## Unified Detection: Architecture & Formulation

### Grid-based Detection

1. Divide input image into S × S grid
2. If object center falls into grid cell, that cell is responsible for detecting it
3. Each grid cell predicts:
   - **B bounding boxes** with confidence scores
   - **C class probabilities** (one set per cell, regardless of number of boxes)

### Predictions Per Cell

Each bounding box prediction contains 5 values:
- **(x, y)**: center coordinates relative to grid cell bounds
- **(w, h)**: width and height relative to full image
- **confidence**: Pr(Object) × IOU<sup>truth</sup><sub>pred</sub>

Confidence reflects whether the cell contains an object and prediction accuracy (IOU).

### Output Tensor

For PASCAL VOC: S=7, B=2, C=20  
Final prediction: **7×7×30 tensor**
- Each of 49 cells predicts 2 boxes (2×5=10 values) + 20 class probabilities = 30 values

### Test-Time Detection

Multiply class probability and box confidence:
$$\text{Pr}(\text{Class}_i) \times \text{IOU}^{\text{truth}}_{\text{pred}} = \text{Pr}(\text{Class}_i \mid \text{Object}) \times \text{Pr}(\text{Object}) \times \text{IOU}^{\text{truth}}_{\text{pred}}$$

This gives class-specific confidence for each box.

---

## Network Architecture

**Inspired by GoogLeNet** for image classification.

### YOLO
- 24 convolutional layers + 2 fully connected layers
- 1×1 reduction layers followed by 3×3 convolutions (instead of inception modules)
- Pretrained on ImageNet at 224×224, fine-tuned at 448×448
- Input: 448×448 images

### Fast YOLO
- 9 convolutional layers (vs 24) + fewer filters
- All training/testing parameters identical otherwise
- Designed for speed over accuracy

### Training Data & Pretraining

1. Pretrain convolutional layers on ImageNet 1000-class dataset (~1 week)
2. Achieve 88% top-5 accuracy on ImageNet 2012 validation
3. Add 4 convolutional layers + 2 FC layers with random initialization
4. Increase resolution from 224×224 to 448×448 for fine-grained detection

---

## Training

### Loss Function

Multi-part sum-squared error loss:

$$\lambda_{\text{coord}} \sum_{i=0}^{S^2} \sum_{j=0}^{B} \mathbb{1}^{\text{obj}}_{ij} \left[ (x_i - \hat{x}_i)^2 + (y_i - \hat{y}_i)^2 \right]$$

$$+ \lambda_{\text{coord}} \sum_{i=0}^{S^2} \sum_{j=0}^{B} \mathbb{1}^{\text{obj}}_{ij} \left[ \sqrt{w_i} - \sqrt{\hat{w}_i} \right]^2 + \left[ \sqrt{h_i} - \sqrt{\hat{h}_i} \right]^2$$

$$+ \sum_{i=0}^{S^2} \sum_{j=0}^{B} \mathbb{1}^{\text{obj}}_{ij} (C_i - \hat{C}_i)^2 + \lambda_{\text{noobj}} \sum_{i=0}^{S^2} \sum_{j=0}^{B} \mathbb{1}^{\text{noobj}}_{ij} (C_i - \hat{C}_i)^2$$

$$+ \sum_{i=0}^{S^2} \mathbb{1}^{\text{obj}}_{i} \sum_{c \in \text{classes}} (p_i(c) - \hat{p}_i(c))^2$$

**Key design choices:**
- λ<sub>coord</sub> = 5 (emphasize localization)
- λ<sub>noobj</sub> = 0.5 (reduce gradient from empty cells)
- Predict square root of (w, h) to weight small box errors more heavily
- Only penalize classification error if object present in cell
- Only penalize localization error if predictor responsible for ground truth box

**Why sum-squared error?** Easy to optimize, but doesn't perfectly align with mAP maximization.

### Training Schedule

- **Duration:** ~135 epochs on PASCAL VOC 2007 + 2012
- **Batch size:** 64
- **Momentum:** 0.9
- **Decay:** 0.0005
- **Learning rate:**
  - Epochs 1–few: slowly raise from 10<sup>-3</sup> to 10<sup>-2</sup>
  - Epochs ~5–80: 10<sup>-2</sup>
  - Epochs ~81–110: 10<sup>-3</sup>
  - Epochs ~111–135: 10<sup>-4</sup>

**Regularization:**
- Dropout (rate 0.5) after first FC layer
- Data augmentation: random scaling/translations (±20%), random HSV exposure/saturation (×1.5)

### Predictor Assignment

At training time, for multiple predicted boxes per cell:
- Assign each predictor to ground truth box with highest IOU
- This leads to specialization (predictors learn different object sizes, aspect ratios, classes)
- Improves overall recall

---

## Inference

Test-time prediction requires only one network evaluation.

**Details:**
- Predicts 98 bounding boxes per image on PASCAL VOC
- Non-maximal suppression removes duplicate detections
- NMS adds 2–3% mAP (less critical than for R-CNN/DPM)

---

## Limitations

### Spatial Constraints
- Each grid cell only predicts 2 boxes with 1 class
- Struggles with small objects in groups (e.g., flocks of birds)
- Cannot handle large aspect ratio variations

### Coarse Features
- Multiple downsampling layers limit fine-grained localization
- Main source of error: **localization errors** (19% of errors vs 8.6% for Fast R-CNN)

### Loss Function Mismatch
- Treats small box errors same as large box errors
- Small errors in small boxes have larger IOU impact
- Loss function approximates but doesn't directly optimize mAP

---

## Experiments & Results

### Real-Time Detection on PASCAL VOC 2007

| System | mAP | FPS | Notes |
|--------|-----|-----|-------|
| Fast YOLO | 52.7% | 155 | Fastest on record; 2× mAP of prior real-time detectors |
| YOLO | 63.4% | 45 | 10% mAP gain over Fast YOLO; real-time |
| Fastest DPM | 30.4% | 15 | Misses real-time by 2× |
| Fast R-CNN | 70.0% | 0.5 | High accuracy, but 140× slower |
| Faster R-CNN VGG-16 | 73.2% | 7 | 10% mAP higher, 6× slower than YOLO |
| YOLO VGG-16 | 66.4% | 21 | Slower variant; still near real-time |

### Error Analysis: YOLO vs Fast R-CNN

**On PASCAL VOC 2007 (top N predictions per category):**

| Error Type | YOLO | Fast R-CNN |
|------------|------|-----------|
| Correct | 65.5% | 71.6% |
| Localization error | 19.0% | 8.6% |
| Similar class | 6.75% | 4.3% |
| Other | 4.0% | 1.9% |
| Background false positive | 4.75% | 13.6% |

**Key finding:** YOLO makes fewer background mistakes (4.75% vs 13.6%). Fast R-CNN is 3× more likely to predict background detections.

### Model Combination

**Can YOLO improve Fast R-CNN?**

For each Fast R-CNN detection, check if YOLO predicts similar box. If yes, boost prediction based on YOLO confidence.

| Model | Baseline mAP | Combined mAP | Gain |
|-------|--------------|--------------|------|
| Fast R-CNN | 71.8% | - | - |
| Fast R-CNN + Fast R-CNN (2007) | 66.9% | 72.4% | +0.6% |
| Fast R-CNN + YOLO | 63.4% | **75.0%** | **+3.2%** |

**Interpretation:** Different error profiles → complementary. Ensemble provides significant boost.

### PASCAL VOC 2012 Results

- YOLO: 57.9% mAP (lower than state-of-the-art)
- Struggles with small objects (bottle, sheep, tv: 8–10% lower than R-CNN)
- Excels on some classes (cat, train: higher than competitors)
- **Fast R-CNN + YOLO:** 70.7% mAP (4th highest on leaderboard, +2.3% over Fast R-CNN alone)

### Generalization: Person Detection in Artwork

**Test on cross-domain datasets:**

| Dataset | YOLO | R-CNN | DPM | Poselets |
|---------|------|-------|-----|----------|
| VOC 2007 (natural images) | 59.2% AP | 54.2% | 43.2% | 36.5% |
| Picasso (artwork) | **53.3% AP** | 10.4% | 37.8% | 17.8% |
| People-Art (artwork) | **45 AP** | 26 AP | 32 AP | - |

**Key finding:** YOLO degrades less than other methods on artwork. Reasons:
- Models global context, size, and shape (invariant to pixel-level domain shift)
- R-CNN uses Selective Search (tuned for natural images) → catastrophic failure
- DPM models spatial structure but starts from lower baseline

---

## Real-Time Detection In The Wild

YOLO connected to webcam:
- Maintains real-time performance including camera I/O and display
- Acts like a tracking system when processing video stream
- Interactive and engaging user experience

---

## Conclusion

YOLO introduces a unified, end-to-end trainable object detection system:
- Simple to construct
- Trains directly on full images
- Single network jointly optimized on detection performance

**Tradeoffs:** Real-time speed and generalization at the cost of localization accuracy.

Fast YOLO is the fastest general-purpose detector in the literature. YOLO pushes state-of-the-art in real-time detection and generalizes well to new domains, making it ideal for applications requiring fast, robust detection.

---

## References

[Full citation list preserved from original paper — see original for complete references]

Key citations include:
- DPM (Felzenszwalb et al., 2010)
- R-CNN variants (Girshick et al., 2014; Ren et al., 2015)
- GoogLeNet (Szegedy et al., 2014)
- PASCAL VOC dataset (Everingham et al., 2015)
- Selective Search (Uijlings et al., 2013)
