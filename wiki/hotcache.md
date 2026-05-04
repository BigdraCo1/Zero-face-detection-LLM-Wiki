---
title: "Hotcache"
type: overview
tags: [session-context, cache]
updated: 2026-05-04
---

# Hotcache

_Compact session state. Read this before browsing other wiki files. Max 500 words. Overwrite entirely on each update — not append-only._

---

## Current Domain

**Zero-Trust Face Detection via FHE × AI.** Client encrypts image under FHE (CKKS scheme preferred), server runs YOLO inference on ciphertext, client decrypts and runs NMS. Server never sees plaintext. Single-stage YOLO family is the primary FHE adaptation target due to its fixed-graph, single-pass architecture.

---

## Wiki State

| Metric | Value |
|--------|-------|
| Sources ingested | 1 |
| Total pages | 10 |
| Last ingest | 2026-05-04 (YOLOv1) |
| Analyses filed | 0 |

**Pages:** wiki/sources/yolov1.md, wiki/concepts/object-detection.md, wiki/concepts/single-stage-detection.md, wiki/concepts/bounding-box-regression.md, wiki/entities/yolo.md, wiki/entities/joseph-redmon.md, wiki/entities/darknet.md, wiki/overview.md, wiki/index.md, wiki/log.md

---

## Last Session Summary (2026-05-04)

1. Wiki initialized with CLAUDE.md schema and scaffold files.
2. raw/yolov1.md created (PDF→markdown conversion of Redmon et al. 2016).
3. YOLOv1 ingested as foundational CV source. Emphasis requested on: **math behind speed-accuracy curve** and **architectural design choices**.
4. Domain refined from generic "AI × FHE" to "Zero-Trust Face Detection."
5. All 10 wiki pages written.

**Key decisions made:**
- NMS delegates to client post-decryption (server returns full encrypted candidate tensor; client decrypts → threshold → NMS). Does not leak intermediate activations.
- C=1 (face-only) shrinks YOLO output tensor: 7×7×30 → 7×7×12. Reduces FHE ciphertext cost.
- Leaky ReLU flagged as FHE-hostile (piecewise linear, not polynomial). Polynomial approximation required — degree and accuracy impact TBD.
- Max pooling → replace with average pooling for FHE compatibility (small accuracy loss, documented).

---

## Open Questions (unsourced — need future ingests)

1. What polynomial degree for Leaky ReLU approximation preserves YOLO detection accuracy?
2. What is the end-to-end FHE latency for a CKKS-based YOLO-v1 forward pass? (milliseconds? seconds?)
3. Does batch normalization (present in YOLOv2+) fold cleanly into CKKS, or introduce depth overhead?
4. YOLO-Face (2021): what face-specific architectural changes improve small-face recall — do they affect FHE compatibility?
5. Multiplicative depth budget: what is the minimum depth needed for a useful YOLO approximation?

---

## Suggested Next Sources

| Priority | Source type | Example papers |
|----------|-------------|----------------|
| High | CKKS neural inference | CryptoNets (2016), HETAL (2023), HEAR |
| High | FHE-friendly activations | SiReLU, polynomial ReLU approximations |
| Medium | YOLO-Face | YOLO-Face (2021), TinaFace |
| Low | Zero-trust protocol design | Cheetah, Iron, FALCON |

---

## FHE Compatibility Quick-Reference (YOLOv1 ops)

| Operation | FHE status | Adaptation |
|-----------|-----------|------------|
| Conv layers | ✅ Native | None needed |
| FC layers | ✅ Native | None needed |
| Leaky ReLU | ❌ Hostile | Polynomial approx (deg 2–4) |
| Max pooling | ⚠️ Difficult | Replace with avg pooling |
| NMS | ❌ Very hostile | Delegate to client |
| Box decoding | ✅ OK | Minor adjustments |
