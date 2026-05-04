# Computer Vision

> Back to [Home](../README.md)

---

## Contents

1. [Overview](#overview)
2. [Core Tasks](#core-tasks)
3. [Key Architectures](#key-architectures)
4. [Face Detection Deep-Dive](#face-detection-deep-dive)
5. [Datasets](#datasets)
6. [Evaluation Metrics](#evaluation-metrics)
7. [Privacy Challenges](#privacy-challenges)
8. [Intersection with LLMs (Vision-Language Models)](#intersection-with-llms-vision-language-models)
9. [Open Research Questions](#open-research-questions)

---

## Overview

**Computer Vision (CV)** is the field of AI that enables machines to interpret and understand visual information from the world — images, video, depth maps, and other visual signals.

The deep learning revolution (AlexNet, 2012) transformed CV from hand-crafted feature pipelines into end-to-end trainable neural networks. Modern systems routinely surpass human-level performance on classification benchmarks.

---

## Core Tasks

| Task | Description | Example Models |
|------|-------------|----------------|
| Image Classification | Assign a single label to an image | ResNet, EfficientNet, ViT |
| Object Detection | Localise and classify multiple objects | YOLO, DETR, Faster R-CNN |
| Semantic Segmentation | Assign a class to every pixel | SegFormer, DeepLab |
| Instance Segmentation | Per-object pixel masks | Mask R-CNN, SAM |
| Face Detection | Detect and localise faces | MTCNN, RetinaFace, InsightFace |
| Face Recognition | Identify or verify individuals | ArcFace, FaceNet, AdaFace |
| Depth Estimation | Predict per-pixel depth | DPT, Depth-Anything |
| Video Understanding | Classify / segment video clips | VideoMAE, SlowFast |
| Image Generation | Synthesise realistic images | Stable Diffusion, DALL-E 3 |

---

## Key Architectures

### Convolutional Neural Network (CNN)

The dominant paradigm pre-2021.

```
Input Image
     │
[Conv → BN → ReLU] × N
     │
Pooling layers (spatial downsampling)
     │
Global Average Pooling
     │
Fully Connected Head
     │
Softmax / sigmoid output
```

Landmark CNN families:
- **VGG** (2014) — very deep with small (3×3) filters.
- **ResNet** (2015) — skip connections solve vanishing gradients.
- **MobileNet / EfficientNet** — lightweight, mobile-friendly.

### Vision Transformer (ViT)

Applies the Transformer architecture directly to image patches.

```
Image → 16×16 patches → Linear embedding → [CLS] token + position embed
     → Transformer Encoder × N layers
     → Classification head on [CLS] token
```

Variants: DeiT, Swin Transformer (hierarchical ViT), BEiT, MAE.

### YOLO Family (Object Detection)

Single-stage, anchor-based (then anchor-free) detectors optimised for real-time performance. YOLOv8 and YOLOv10 are currently popular for edge deployment.

### Segment Anything Model (SAM)

Meta's promptable segmentation model — accepts point, box, or text prompts, returns masks. Foundation model for segmentation.

---

## Face Detection Deep-Dive

Face detection is the specific CV task central to this wiki. It involves:

1. **Detecting** — finding bounding boxes around all faces in an image.
2. **Aligning** — normalising pose for downstream recognition.
3. **Recognising** — matching against a gallery (1:N) or verifying (1:1).

### Classic Approach: Viola-Jones (2001)

- Haar-like features + AdaBoost cascade.
- Real-time but poor under varied conditions.

### Deep Learning Approaches

| Model | Year | Key Innovation |
|-------|------|----------------|
| MTCNN | 2016 | Cascaded CNNs (P-Net, R-Net, O-Net) for coarse-to-fine detection + landmark alignment |
| SSH | 2017 | Single-stage headless detector, context module |
| RetinaFace | 2019 | Multi-task learning: detection + 5-point landmarks + 3D mesh (state-of-the-art on WiderFace) |
| SCRFD | 2021 | Sample-balanced face detection, efficient for edge devices |
| InsightFace (ArcFace) | 2019 | Additive angular margin loss for discriminative face embeddings |
| AdaFace | 2022 | Adaptive margin based on image quality |

### Typical Face Recognition Pipeline

```
Input image
     │
   RetinaFace (detection + alignment)
     │
   ArcFace backbone (ResNet-50 / MobileNetV3)
     │
   512-d L2-normalised embedding
     │
   Cosine similarity vs. gallery embeddings
     │
   Match / No-match decision (threshold)
```

---

## Datasets

### Face Detection

| Dataset | Images | Notes |
|---------|--------|-------|
| WIDER FACE | 32,203 | Industry standard for face detection; split by scene difficulty |
| FDDB | 2,845 | Ellipse annotations; classic benchmark |
| AFW | 205 | Annotated Faces in the Wild |

### Face Recognition

| Dataset | Identities | Images | Notes |
|---------|-----------|--------|-------|
| MS-Celeb-1M | 100 K | 10 M | Large-scale training; privacy controversies led to retraction |
| VGGFace2 | 9,131 | 3.3 M | Diverse age, pose, ethnicity |
| LFW | 5,749 | 13,233 | Classic verification benchmark |
| IJB-C | 3,531 | 138 K | Unconstrained recognition |
| AgeDB | 568 | 16,488 | Age-variant face verification |

---

## Evaluation Metrics

| Metric | Formula | Used For |
|--------|---------|----------|
| Average Precision (AP) | Area under Precision-Recall curve | Detection |
| mAP | Mean AP across classes / IoU thresholds | Detection |
| TAR @ FAR | True Accept Rate at given False Accept Rate | Verification |
| Rank-1 Accuracy | Top-1 identity match rate in gallery | Identification |
| IoU | Intersection over Union | Bounding box quality |

---

## Privacy Challenges

Face detection and recognition raise significant privacy concerns:

- **Biometric data is permanent** — unlike passwords, a compromised face embedding cannot be revoked.
- **Mass surveillance** — real-time face recognition in public spaces.
- **Re-identification** — linking anonymised subjects across datasets.
- **Adversarial attacks** — perturbed images that fool recognition systems.

Mitigation strategies covered in this wiki:

| Approach | Description | See |
|----------|-------------|-----|
| FHE inference | Run the model on encrypted images | [FHE](fhe.md) |
| Secure Multi-Party Computation (MPC) | Split computation across non-colluding parties | [AI × Cryptography](ai-cryptography.md) |
| Differential Privacy | Add calibrated noise to embeddings or training | [AI × Cryptography](ai-cryptography.md) |
| Zero-Knowledge Proofs | Prove match/no-match without revealing embeddings | [Zero Face Detection](zero-face-detection.md) |

---

## Intersection with LLMs (Vision-Language Models)

Modern **Vision-Language Models (VLMs)** unify CV and LLMs:

| Model | Description |
|-------|-------------|
| CLIP | Contrastive image-text pre-training; enables zero-shot classification |
| BLIP-2 | Q-Former bridges frozen image encoder and LLM |
| LLaVA | Visual instruction tuning on top of LLaMA |
| GPT-4V / GPT-4o | Proprietary multimodal with strong visual reasoning |
| Gemini | Natively multimodal (text, image, audio, video) |
| InternVL2 | Open-source VLM with strong benchmark scores |

These models can perform face-related reasoning ("describe the person in the image") but introduce new privacy risks — the model can caption or identify individuals.

---

## Open Research Questions

1. **Efficient encrypted inference** — how to run RetinaFace or ArcFace under FHE without major accuracy loss?
2. **Fair face recognition** — reducing demographic bias (accuracy disparity across skin tones, genders).
3. **Synthetic training data** — can synthetic faces fully replace real biometric data for training?
4. **Adversarial robustness** — certified defences for face recognition against physical attacks.
5. **Foundation models for faces** — a SAM-equivalent for face analysis?

---

*Last updated: 2025 | [Edit this page](../docs/computer-vision.md)*
