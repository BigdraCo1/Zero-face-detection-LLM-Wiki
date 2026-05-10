---
title: Non-Maximum Suppression
aliases:
  - Non-Maximum Suppression
  - NMS
type: concept
tags:
  - object-detection
  - post-processing
  - fhe-hostile
sources:
  - yolov1.pdf
updated: 2026-05-10
---

# Non-Maximum Suppression

Post-processing step that reduces a set of overlapping candidate detections to a smaller set of non-redundant final detections. After a detector emits raw box predictions, multiple boxes typically fire on the same object — NMS keeps the most confident box and suppresses the rest.

> **[UNCERTAIN]** This page is a stub. Detailed treatment requires a dedicated source ingest covering NMS variants (greedy NMS, Soft-NMS, DIoU-NMS, learnable NMS).

---

## Algorithm (Greedy NMS)

Standard form, applied per class:

1. Sort all candidate boxes by confidence score (descending).
2. Pick the highest-scoring remaining box; emit it as a final detection.
3. Compute IOU between that box and every remaining box. Discard any box with IOU above a threshold (typically 0.5).
4. Repeat until the candidate list is empty.

Output: a set of detections with no two boxes of the same class overlapping above the threshold.

---

## Why NMS Is Needed

Single-stage detectors like [[yolo|YOLO]] predict B boxes per grid cell. For a 7×7 grid with B=2, that is 98 raw candidate boxes per image. A real object usually triggers multiple cells (and both predictors per cell), producing duplicate detections. NMS removes the duplicates.

---

## FHE Hostility

NMS is one of the most FHE-hostile operations in the detection pipeline:

| Operation in NMS | FHE difficulty |
|------------------|---------------|
| Sorting by confidence | Comparison-heavy; expensive in CKKS |
| `argmax` to pick highest score | Conditional selection; not polynomial |
| IOU computation | Division; CKKS supports only approximate inversion |
| Threshold + discard | Step function; not polynomial |
| Variable-length output | Dynamic control flow; breaks fixed-circuit assumption |

The combination of comparisons, branching, and variable output size makes server-side NMS impractical under FHE.

---

## Architectural Implication: Move NMS to Client

In a zero-trust [[single-stage-detection|Single-Stage Detection]] pipeline, the server returns the **encrypted raw output tensor** (all S²·B candidate boxes with scores) without running NMS. The client decrypts and runs NMS locally.

```
[Server]                    [Client]
encrypted image
    ↓ FHE forward pass
encrypted S×S×(B·5+C)
    ─────────────────────→  decrypt
                            threshold + NMS (plaintext)
                            final detections
```

**Security implication:** the server never learns which boxes were selected. The client receives all candidates, but the server does too — it just cannot read them. The remaining open question is whether the *number* of post-NMS detections leaks information; this is an open problem flagged in [[yolov1|YOLOv1: You Only Look Once]].

---

## Variants (for future ingests)

- **Greedy NMS** — the standard described above.
- **Soft-NMS** — instead of discarding overlapping boxes, decay their scores. Better recall on crowded scenes.
- **DIoU-NMS** — uses Distance-IoU instead of plain IoU; better for boxes with the same IoU but different center distances.
- **Learnable NMS** — replace the heuristic with a small network. Still requires comparisons, so still FHE-hostile.

---

## See Also

[[object-detection|Object Detection]] · [[single-stage-detection|Single-Stage Detection]] · [[bounding-box-regression|Bounding Box Regression]] · [[yolo|YOLO]]
