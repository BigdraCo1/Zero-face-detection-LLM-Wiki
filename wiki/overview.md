---
title: "Overview: Zero-Trust Face Detection via FHE × AI"
aliases: ["Overview", "Overview: Zero-Trust Face Detection via FHE × AI"]
type: overview
tags: [fhe, face-detection, yolo, zero-trust, privacy, overview]
sources: []
updated: 2026-05-10
---

# Overview: Zero-Trust Face Detection via FHE × AI

_Evolving synthesis. Rewritten on every ingest. Does not replace source pages — synthesizes across them._

---

## The Thesis

Face detection systems in deployment today require sending plaintext images (or embeddings) to a server running the model. The server learns your face. This is not an architectural limitation — it is a design assumption that can be broken.

The goal of this wiki is to track the research and engineering required to build a **zero-trust face detection pipeline**: a system where the client submits an *encrypted* image, the server runs inference *without decrypting it*, and returns an *encrypted* result. Only the client can decrypt the result. The server learns nothing about the image, the detected faces, or the model's intermediate activations.

The technical foundation is **Fully Homomorphic Encryption (FHE)** applied to a **YOLO-family single-stage detector** adapted for face detection.

---

## Why YOLO for FHE?

Single-stage detectors (YOLO) are significantly more FHE-friendly than two-stage detectors (R-CNN family) for one structural reason: they perform **one forward pass** through a fixed-architecture network to produce all detections. Two-stage methods require conditional branching on region proposals — branching on encrypted data is extremely expensive in FHE (requires circuit conversion or TFHE gate evaluation).

YOLO's architecture maps to an S×S grid prediction structure that is a **fixed-size tensor computation** — no dynamic control flow. This is the necessary property for practical FHE inference.

That said, YOLO still contains FHE-hostile operations that must be addressed:

| Operation | FHE Compatibility | Notes |
|-----------|------------------|-------|
| Convolutions (3×3, 1×1) | ✅ Excellent | Linear; CKKS handles efficiently |
| Fully connected layers | ✅ Excellent | Linear |
| Leaky ReLU (slope 0.1) | ❌ Hostile | Non-polynomial; must be approximated |
| Max pooling | ⚠️ Difficult | Non-linear; approximated with average pooling or polynomial |
| Non-max suppression (NMS) | ❌ Very hostile | Comparison operations; may need to move to client-side |
| Bounding box decoding | ✅ OK | Arithmetic; feasible in CKKS |

The central engineering challenge of this project is resolving the non-linear operations (activation functions, pooling, NMS) while preserving detection accuracy.

---

## Key Open Questions

_Updated during ingest and lint passes._

- [ ] What polynomial approximation degree is sufficient for Leaky ReLU in YOLO-scale networks?
- [ ] Can NMS be moved entirely to the client without leaking information about detection count?
- [ ] Which FHE scheme (CKKS vs TFHE) gives better latency for a YOLO-scale forward pass?
- [ ] What quantization level is required before FHE encoding, and what is the accuracy cost?
- [ ] Are there FHE-native face detection architectures that avoid the adaptation problem entirely?
- [ ] What is the current state-of-the-art latency for FHE inference on a YOLO-scale network?

---

## Architecture Layers (System View)

```
[Client]
  ├── Capture image (plaintext)
  ├── Encode + encrypt under FHE public key
  └── Send ciphertext to server

[Server — zero-trust zone]
  ├── Receive ciphertext
  ├── Run FHE-adapted YOLO forward pass on ciphertext
  │     ├── Conv layers (CKKS-native)
  │     ├── Polynomial activation approximations
  │     └── Fixed-size output tensor (encrypted)
  └── Return encrypted detection tensor to client

[Client]
  ├── Decrypt output tensor
  ├── Run NMS on plaintext detections
  └── Render results
```

---

## Source Map

| Category | Sources Ingested |
|----------|-----------------|
| Foundational CV | [[yolov1|YOLOv1]] |
| FHE Schemes | _(none yet)_ |
| FHE-ML | _(none yet)_ |
| Zero-Trust Systems | _(none yet)_ |

---

## Major Concepts

[[object-detection|Object Detection]] · [[single-stage-detection|Single-Stage Detection]] · [[bounding-box-regression|Bounding Box Regression]] · [[non-maximum-suppression|Non-Maximum Suppression]]

## Major Entities

[[yolo|YOLO]] · [[joseph-redmon|Joseph Redmon]]
