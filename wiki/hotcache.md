---
title: "Hotcache"
aliases: ["Hotcache"]
type: overview
tags: [session-context, cache]
updated: 2026-05-10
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
| Total pages | 11 |
| Last ingest | 2026-05-04 (YOLOv1) |
| Last update | 2026-05-10 (wikilink fix + NMS stub) |
| Analyses filed | 0 |

**Pages:** wiki/sources/yolov1.md, wiki/concepts/object-detection.md, wiki/concepts/single-stage-detection.md, wiki/concepts/bounding-box-regression.md, wiki/concepts/non-maximum-suppression.md, wiki/entities/yolo.md, wiki/entities/joseph-redmon.md, wiki/entities/darknet.md, wiki/overview.md, wiki/index.md, wiki/log.md

---

## Last Session Summary (2026-05-10)

1. Diagnosed broken wikilinks: Obsidian resolves `[[X]]` against filenames + `aliases:` frontmatter, not against the `title:` field. Kebab-case filenames + Title Case link text meant nothing resolved.
2. Added `aliases:` to all 8 existing content pages.
3. Stubbed `wiki/concepts/non-maximum-suppression.md` (was referenced from object-detection.md but missing).
4. Amended CLAUDE.md: Page Format now requires `aliases:`; new "Wikilink Resolution" subsection explains why; Lint workflow now checks for missing aliases / unresolved links.

**Key decisions made:** None affecting domain content. Schema-only change.

---

## Open Questions (unsourced — need future ingests)

1. What polynomial degree for Leaky ReLU approximation preserves YOLO detection accuracy? (surfaced by [[YOLOv1: You Only Look Once]])
2. End-to-end FHE latency for a CKKS-based YOLO-v1 forward pass? (surfaced by [[YOLO]])
3. Does batch normalization (YOLOv2+) fold cleanly into CKKS, or introduce depth overhead? (surfaced by [[YOLO]])
4. YOLO-Face (2021): face-specific architectural changes — do they affect FHE compatibility? (surfaced by [[Single-Stage Detection]])
5. Multiplicative depth budget: minimum depth needed for a useful YOLO approximation? (surfaced by [[YOLOv1: You Only Look Once]])
6. Does client-side NMS leak the *number* of detections, even without coordinates? (surfaced by [[Non-Maximum Suppression]])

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
