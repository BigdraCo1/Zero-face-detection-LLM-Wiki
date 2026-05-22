# AI × Cryptography

> Back to [Home](../README.md)

---

## Contents

1. [Overview](#overview)
2. [Private ML Inference](#private-ml-inference)
3. [Zero-Knowledge Machine Learning (zkML)](#zero-knowledge-machine-learning-zkml)
4. [Federated Learning and Privacy](#federated-learning-and-privacy)
5. [Differential Privacy](#differential-privacy)
6. [Watermarking and Model Integrity](#watermarking-and-model-integrity)
7. [LLMs for Cryptographic Research](#llms-for-cryptographic-research)
8. [Adversarial Robustness and Cryptographic Guarantees](#adversarial-robustness-and-cryptographic-guarantees)
9. [Regulatory and Ethical Landscape](#regulatory-and-ethical-landscape)
10. [Open Research Questions](#open-research-questions)

---

## Overview

The intersection of AI and cryptography is one of the fastest-growing areas in applied research. Key themes:

| Direction | Description |
|-----------|-------------|
| **Crypto for AI** | Cryptographic protocols that make AI systems more private, verifiable, and secure |
| **AI for Crypto** | Using ML to attack or improve cryptographic systems |
| **Verifiable AI** | Proving that an AI system behaved correctly without revealing its internals |
| **Private AI** | Running AI models on sensitive data without exposing it |

---

## Private ML Inference

The goal: **a client wants predictions from a server's model, but neither wants to reveal their data to the other**.

### Protocol Taxonomy

```
Private ML Inference
├── Cryptographic
│   ├── Fully Homomorphic Encryption (FHE)      ── server operates on ciphertext
│   ├── Secure Multi-Party Computation (MPC)    ── split computation
│   │   ├── Secret Sharing (additive, Shamir)
│   │   ├── Garbled Circuits (Yao)
│   │   └── Oblivious Transfer (OT)
│   └── ZK Proofs (prove result correctness)
├── Hardware
│   └── Trusted Execution Environments (TEE)
└── Algorithmic
    ├── On-device inference
    └── Federated Learning (training privacy)
```

### Comparison

| Protocol | Client Privacy | Server Model Privacy | Verification | Overhead |
|----------|---------------|---------------------|--------------|----------|
| FHE | ✅ Strong | ✅ (weights public) | Limited | 100–10 000× |
| 2PC (Delphi/Cheetah) | ✅ | ✅ | With ZKP | 5–100× |
| TEE (SGX) | ✅ (vs. OS) | ✅ | Remote attestation | ~1× |
| Federated Learning | ✅ (raw data) | ✅ | No | ~1–5× |

### Key Papers

- **CryptoNets** (2016) — first FHE neural network inference (SEAL/BFV).
- **SecureML** (2017) — 2PC for training logistic regression and neural nets.
- **Delphi** (2020) — linear layers via HE + non-linear via GC with precomputed garbled circuits.
- **Cheetah** (2022) — HE + OT for state-of-the-art 2PC CNN inference.
- **THE-X** (2022) — transformer inference under FHE.
- **Iron** (2022) — BERT-style inference under CKKS.

---

## Zero-Knowledge Machine Learning (zkML)

**zkML** = generating a zero-knowledge proof that a model inference was computed correctly, on a committed input, without revealing the input or intermediate activations.

### Use Cases

| Use Case | Description |
|----------|-------------|
| AI authenticity | Prove an image was processed by model M, not altered |
| Private medical diagnosis | Prove diagnosis result without revealing patient data |
| Face verification on-chain | Blockchain smart contract verifies face match proof |
| Model auditing | Regulator verifies a model behaves as claimed |
| Content moderation proof | Prove content was flagged without revealing the content |

### zkML Toolchain

```
PyTorch / ONNX model
        │
[Quantise to fixed-point integers]
        │
[Lower to arithmetic circuit / R1CS / PLONK constraints]
        │
[ZKP prover (Groth16 / PLONK / STARK)]
        │
Proof π + public inputs
        │
[On-chain or remote verifier]
```

### Toolkits

| Toolkit | ZKP Backend | Notes |
|---------|------------|-------|
| **EZKL** | Halo2 (PLONK) | ONNX → ZKP; active development; used in production |
| **zkml** | Halo2 | Research-focused; similar to EZKL |
| **Giza** | Stark (Cairo / Orion) | Starkware ecosystem |
| **Orion** | ONNX Runtime on Cairo | Cairo → STARK proofs |
| **Risc Zero** | STARK (RISC-V zkVM) | Run any RISC-V code in a ZKP VM |
| **sp1** | STARK (RISC-V zkVM) | Succinct Labs; very fast prover |

### EZKL Quickstart

```bash
# Export model to ONNX
python export_model.py --output model.onnx

# Calibrate and generate SRS
ezkl gen-settings -M model.onnx
ezkl calibrate-settings -M model.onnx -D input.json
ezkl get-srs

# Compile and prove
ezkl compile-circuit -M model.onnx -S settings.json
ezkl prove -M model.compiled -W witness.json
ezkl verify
```

---

## Federated Learning and Privacy

**Federated Learning (FL)** trains models across distributed devices without aggregating raw data.

```
Central Server
      │ (distribute global model)
      │
 ┌────┼────┐
 │    │    │
Dev1 Dev2 Dev3  … (local training on private data)
 │    │    │
 └────┼────┘
      │ (upload gradient updates, NOT raw data)
      │
Central Server aggregates updates (FedAvg, FedProx, …)
```

### Privacy Attacks on FL

| Attack | Description |
|--------|-------------|
| Gradient inversion | Reconstruct training images from gradient updates (Geiping et al., 2020) |
| Model poisoning | Malicious clients inject backdoors via crafted updates |
| Membership inference | Determine if a sample was used to train the model |

### Defences

| Defence | Mechanism |
|---------|-----------|
| Differential Privacy (DP-SGD) | Add calibrated Gaussian noise to gradients |
| Secure Aggregation (SecAgg) | Server only sees *sum* of updates (MPC) |
| Byzantine-robust aggregation | Krum, Trimmed Mean, FLTrust |

---

## Differential Privacy

**Differential Privacy (DP)** provides a mathematically rigorous privacy guarantee: the output of an algorithm changes negligibly when any single individual's data is included or excluded.

### Formal Definition

A randomised algorithm *M* satisfies **(ε, δ)-DP** if for all neighbouring datasets D, D' (differing in one record) and all outputs S:

```
Pr[M(D) ∈ S] ≤ exp(ε) · Pr[M(D') ∈ S] + δ
```

- **ε (epsilon)**: privacy budget — smaller = stronger privacy.
- **δ (delta)**: failure probability (usually 10⁻⁵ or smaller).

### DP-SGD (Abadi et al., 2016)

Trains neural networks with differential privacy:

1. **Clip** each gradient to norm bound *C*.
2. **Add Gaussian noise** σ·C to the sum of clipped gradients.
3. **Divide** by batch size.

Libraries: **Opacus** (PyTorch), **TensorFlow Privacy**, **JAX Privacy**.

### Trade-offs

| ε value | Privacy level | Typical accuracy cost |
|---------|--------------|----------------------|
| 0.1 | Very strong | Large (–10–20%) |
| 1.0 | Strong | Moderate (–5–10%) |
| 8.0 | Weak | Small (–1–3%) |
| ∞ | None (baseline) | 0% |

---

## Watermarking and Model Integrity

### Model Watermarking

Embed a secret signal into model weights to prove ownership if the model is stolen.

- **Black-box**: trigger-based (specific inputs produce specific outputs).
- **White-box**: embed mark directly into weight distributions.

### Dataset Watermarking / Poisoning Detection

- **Radioactive data** (Sablayrolles et al., 2020) — watermark training images to detect if they were used.
- **GLAZE** / **Nightshade** — protect artistic data from being used in generative model training.

### Verifiable Inference

Combine model commitments with ZKP:

```
Model owner publishes: hash(W) = commitment
At inference: ZKP proves output y = f(x; W) for committed W
User verifies: correct model was used, no tampering
```

---

## LLMs for Cryptographic Research

AI is increasingly used *to study and improve* cryptography:

| Application | Description |
|-------------|-------------|
| **Automated theorem proving** | LLMs + Lean/Coq to verify cryptographic proofs |
| **Vulnerability detection** | LLMs scan cryptographic implementations for timing leaks, weak RNG usage |
| **Symbolic protocol analysis** | LLMs suggest invariants for tools like Tamarin, Proverif |
| **Lattice attack assistance** | ML identifies weak parameters in LWE/NTRU instances |
| **Side-channel analysis** | ML on power traces → extract AES keys (profiled attacks) |
| **Cipher design** | Neural networks as PRFs / PRPs (research stage) |

### Notable Examples

- **DeepMind AlphaTensor** (2022) — discovered faster matrix multiplication algorithms; relevant to NTT in FHE.
- **AlphaCode** / GPT-4 — used to audit open-source crypto libraries for bugs.
- **LLM-based fuzzing** — Whisker/ChatFuzz use LLMs to generate inputs that trigger protocol edge cases.

---

## Adversarial Robustness and Cryptographic Guarantees

### The Adversarial ML Problem

Small, imperceptible perturbations δ can cause misclassification:

```
x (correctly classified) → x + δ (misclassified)
where ‖δ‖ < ε
```

### Certified Defences

Cryptographic-style *guarantees* for neural network robustness:

| Method | Guarantee Type | Notes |
|--------|---------------|-------|
| Randomised Smoothing | Probabilistic `ℓ₂` certificate | Easy to apply to any model |
| Interval Bound Propagation (IBP) | Deterministic `ℓ∞` certificate | Training-time regularisation |
| Lipschitz-constrained networks | Global Lipschitz bound | Architecture-level constraint |
| SDP relaxations | Deterministic tighter bound | More compute-intensive |

---

## Regulatory and Ethical Landscape

| Regulation / Framework | Relevance |
|------------------------|-----------|
| **GDPR Art. 22** | Right not to be subject to solely automated decisions; affects AI profiling |
| **GDPR Art. 9** | Biometric data as special category — strict processing rules |
| **EU AI Act** | Biometric identification systems classified as high-risk |
| **Illinois BIPA** | Private right of action for biometric data collection without consent |
| **NIST AI RMF** | Risk management framework for AI systems |
| **NIST PQC Standards** | Post-quantum standards (ML-KEM, ML-DSA) relevant to AI system key management |

---

## Open Research Questions

1. **Scalable zkML** — can we prove ResNet-50 inference in under 1 second?
2. **Unified privacy accounting** — composing DP budgets across federated learning rounds and FHE noise.
3. **Certified robustness under encryption** — providing adversarial robustness guarantees while operating on ciphertext.
4. **Regulatory compliance automation** — LLM-assisted auditing of AI systems for GDPR/BIPA compliance.
5. **Post-quantum secure private inference** — what happens to LWE-based FHE when LWE is standardised as post-quantum?

---

*Last updated: 2025 | [Edit this page](../docs/ai-cryptography.md)*
