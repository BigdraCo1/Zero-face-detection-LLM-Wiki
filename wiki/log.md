# Wiki Log

_Append-only. Most recent entries first._
_Parse: `grep "^## \[" wiki/log.md | head -10`_

---

## [2026-05-10] update | Wikilink resolution fix + NMS stub

**Operation:** update
**Files touched:** wiki/concepts/object-detection.md, wiki/concepts/single-stage-detection.md, wiki/concepts/bounding-box-regression.md, wiki/concepts/non-maximum-suppression.md (new), wiki/entities/yolo.md, wiki/entities/joseph-redmon.md, wiki/entities/darknet.md, wiki/sources/yolov1.md, wiki/overview.md, wiki/index.md, wiki/hotcache.md, CLAUDE.md
**Summary:** Added `aliases:` frontmatter to all 8 content pages so Obsidian wikilinks (Title Case) resolve to kebab-case filenames. Stubbed [[Non-Maximum Suppression]] (previously referenced but missing). Amended CLAUDE.md schema: Page Format requires `aliases:`; new "Wikilink Resolution" subsection; Lint workflow now checks for missing aliases.

---

## [2026-05-04] update | Hotcache introduced

**Operation:** update  
**Files touched:** wiki/hotcache.md, CLAUDE.md  
**Summary:** Created wiki/hotcache.md (~500-word compact session state). Updated CLAUDE.md: hotcache added to directory structure, Session Start Protocol now reads hotcache first, new "Update Hotcache" workflow added.

---

## [2026-05-04] ingest | YOLOv1: You Only Look Once

**Operation:** ingest  
**Files touched:** wiki/sources/yolov1.md, wiki/concepts/object-detection.md, wiki/concepts/single-stage-detection.md, wiki/concepts/bounding-box-regression.md, wiki/entities/yolo.md, wiki/entities/joseph-redmon.md, wiki/entities/darknet.md, wiki/overview.md, wiki/index.md, CLAUDE.md  
**Summary:** First ingest. YOLOv1 (Redmon et al., 2016) processed as foundational CV source. Domain updated to "Zero-Trust Face Detection via FHE × AI." Source page emphasizes speed-accuracy math and architectural design with full FHE compatibility analysis per operation. 10 pages now in wiki.

---

## [2026-05-04] setup | Wiki initialized

**Operation:** setup
**Files touched:** CLAUDE.md, wiki/index.md, wiki/log.md, wiki/overview.md
**Summary:** Initial wiki scaffold created. Domain: AI × Fully Homomorphic Encryption. Directory structure, schema, and all seed files established. No sources ingested yet.
