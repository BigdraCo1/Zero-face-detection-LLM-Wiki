# Zero-Face-Detection LLM Wiki

> A curated research wiki covering **Large Language Models (LLMs)**, **Computer Vision**, **Fully Homomorphic Encryption (FHE)**, and **privacy-preserving face detection** — where AI meets cryptography.

---

## Table of Contents

| Topic | Description |
|-------|-------------|
| [Large Language Models](docs/llm.md) | Architecture, training, inference, and benchmarks for LLMs |
| [Computer Vision](docs/computer-vision.md) | Foundational models, face detection, object recognition |
| [Fully Homomorphic Encryption (FHE)](docs/fhe.md) | Theory, schemes, libraries, and performance |
| [Zero / Privacy-Preserving Face Detection](docs/zero-face-detection.md) | Running face detection on encrypted data |
| [AI × Cryptography](docs/ai-cryptography.md) | Secure inference, ZKPs for ML, federated learning |
| [Resources & References](docs/resources.md) | Papers, datasets, open-source tools, and reading lists |

---

## Motivation

Modern AI systems increasingly handle **sensitive biometric data** — faces, voices, medical images — while simultaneously depending on large foundation models that are expensive to deploy privately. This wiki exists to:

1. Map the research landscape at the intersection of **AI / LLMs** and **cryptography**.
2. Provide a practical reference for **FHE-based inference** on vision models.
3. Track state-of-the-art techniques for **zero-knowledge and privacy-preserving face detection**.
4. Serve as a living document for ongoing research notes and paper summaries.

---

## Quick-Start Concepts

```
User image (plaintext)
       │
       ▼
  Encrypt (FHE)
       │
       ▼
Encrypted image ──► Inference on encrypted data (FHE circuit / HE-friendly CNN)
       │
       ▼
Encrypted result ──► Decrypt ──► Face detected / not detected  (NO raw image ever leaves client)
```

This pipeline is the central theme of this wiki: **running face detection without the server ever seeing the unencrypted image**.

---

## How to Contribute

1. Fork the repository.
2. Add or edit a Markdown file under `docs/`.
3. Link the page from this README.
4. Open a pull request with a short description.

---

## License

Research notes and writing in this repository are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Code snippets are released under the [MIT License](https://opensource.org/licenses/MIT).
