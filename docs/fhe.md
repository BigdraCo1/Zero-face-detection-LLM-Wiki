# Fully Homomorphic Encryption (FHE)

> Back to [Home](../README.md)

---

## Contents

1. [What Is FHE?](#what-is-fhe)
2. [Historical Milestones](#historical-milestones)
3. [FHE Schemes](#fhe-schemes)
4. [Noise Management and Bootstrapping](#noise-management-and-bootstrapping)
5. [Key Concepts](#key-concepts)
6. [FHE Libraries and Frameworks](#fhe-libraries-and-frameworks)
7. [FHE for Machine Learning](#fhe-for-machine-learning)
8. [FHE for Computer Vision](#fhe-for-computer-vision)
9. [Performance Considerations](#performance-considerations)
10. [Open Research Questions](#open-research-questions)

---

## What Is FHE?

**Fully Homomorphic Encryption** allows arbitrary computations to be performed directly on *ciphertext* — without decrypting the data. The cloud/server operates on encrypted inputs and returns an encrypted result; only the data owner can decrypt the final answer.

```
Client                              Server
──────                              ──────
plaintext x ──[Encrypt]──► ct_x ──► f(ct_x) = ct_f(x) ──► [Decrypt]──► f(x)
                                     ▲
                              Server never sees x or f(x)
```

A scheme is **homomorphic** if it supports:

| Operation | Type |
|-----------|------|
| Addition only | Partially Homomorphic (PHE) |
| Multiplication only | PHE |
| Addition + bounded multiplications | Somewhat Homomorphic (SHE / BFV, BGV) |
| Addition + multiplication + **bootstrapping** | **Fully** Homomorphic (FHE) |

---

## Historical Milestones

| Year | Event |
|------|-------|
| 1978 | RSA — first example of multiplication-homomorphic encryption |
| 2009 | **Craig Gentry's PhD thesis** — first FHE construction based on ideal lattices (conceptually proved feasibility) |
| 2011 | BGV scheme (Brakerski-Gentry-Vaikuntanathan) — more practical levelled FHE |
| 2012 | BFV scheme (Brakerski / Fan-Vercauteren) — modular arithmetic, integer plaintext |
| 2016 | CKKS scheme (Cheon-Kim-Kim-Song) — approximate arithmetic, real/complex numbers; ideal for ML |
| 2018 | TFHE / FHEW — fast bootstrapping on single bits, enables fast Boolean circuits |
| 2020s | HE for ML matures — EzPC, HEIR, Concrete, OpenFHE, HEaaN reach near-practical speeds |

---

## FHE Schemes

### BFV (Brakerski/Fan-Vercauteren)

- **Plaintext**: integers mod `t` (discrete).
- **Operations**: exact addition and multiplication.
- **Best for**: integer arithmetic, discrete logic.
- **Batching**: CRT packing — encode a vector of integers into a single ciphertext (SIMD).

### BGV (Brakerski-Gentry-Vaikuntanathan)

- Similar to BFV but noise grows differently.
- **Modulus switching** reduces noise without bootstrapping.
- Used in HElib (IBM).

### CKKS (Approximate Arithmetic)

- **Plaintext**: real or complex numbers (approximate).
- **Key idea**: controlled rounding — small errors are tolerable for ML applications.
- Supports **encoding vectors** of floats into a single ciphertext.
- **Best for**: neural network inference, statistics, genomics.

```
Encoding:  [x₀, x₁, …, xₙ] ──► polynomial ──► ciphertext
Decoding:  ciphertext ──► decrypt ──► polynomial ──► [x₀±ε, x₁±ε, …, xₙ±ε]
```

### TFHE (Fast Fully Homomorphic Encryption over the Torus)

- Operates on **single encrypted bits** (or small integers with programmable bootstrapping).
- **Very fast bootstrapping** (~10 ms per gate on modern hardware).
- Best for: Boolean circuits, branching, comparison operations.
- Implemented in: **Concrete** (Zama), **TFHE-rs** (Zama).

### FHEW

- Precursor to TFHE; similar design based on RGSW ciphertexts.

---

## Noise Management and Bootstrapping

All LWE/RLWE-based FHE schemes accumulate **noise** with each homomorphic operation. When noise exceeds the decryption threshold, the ciphertext becomes undecryptable.

### Levels (Levelled FHE)

Pre-allocate a "noise budget" sufficient for a given circuit depth. Each multiplication consumes one level. When levels are exhausted, the ciphertext is invalid.

```
Fresh ciphertext:  noise level 0  (low noise)
After mult 1:      noise level 1
After mult 2:      noise level 2
…
After mult L:      noise level L  (maximum — decryptable)
After mult L+1:    ✗ undecryptable
```

### Bootstrapping (Gentry's Key Insight)

Bootstrapping **refreshes** a noisy ciphertext by evaluating the decryption circuit homomorphically, resetting the noise. This enables unlimited depth:

```
Noisy ct ──► [Homomorphic Decryption] ──► Fresh ct (same value, low noise)
```

Cost: the most expensive operation in FHE — but amortised over many operations.

### Modulus Switching / Rescaling

Reduces noise cheaply at the cost of reducing the modulus. Used extensively in BGV and CKKS.

---

## Key Concepts

| Concept | Meaning |
|---------|---------|
| LWE (Learning With Errors) | Hard lattice problem underlying most FHE security |
| RLWE | Ring variant — more efficient, enables polynomial batching |
| Polynomial modulus `N` | Dimension of the ring Z[X]/(Xᴺ+1); larger = more secure + slower |
| Ciphertext modulus `q` | Determines noise budget; larger = more levels + larger ciphertext |
| Security parameter `λ` | Bits of security (128-bit is standard) |
| Batching / Packing | Encoding multiple values into one ciphertext for SIMD execution |
| Noise flooding | Deliberately adding extra noise for security (used in threshold FHE) |

---

## FHE Libraries and Frameworks

| Library | Language | Schemes | Notes |
|---------|----------|---------|-------|
| **OpenFHE** | C++ | BFV, BGV, CKKS, TFHE | Actively maintained; successor to PALISADE |
| **HElib** | C++ | BGV, CKKS | IBM Research; bootstrapping support |
| **SEAL** | C++ | BFV, CKKS | Microsoft; clean API, no bootstrapping |
| **Concrete** | Rust / Python | TFHE | Zama; high-level ML compiler |
| **TFHE-rs** | Rust | TFHE | Zama; fast integer operations |
| **Lattigo** | Go | BFV, BGV, CKKS | Multi-party extensions |
| **HEaaN** | C++ / Python | CKKS | SNUCRYPTO; very fast CKKS with bootstrapping |
| **Concrete-ML** | Python | TFHE/CKKS | Sklearn / PyTorch → FHE compiler (Zama) |
| **EVA** | Python | CKKS | Microsoft; SEAL backend |

### Concrete-ML Quick Example

```python
from concrete.ml.sklearn import LogisticRegression
import numpy as np

# Train in plaintext
model = LogisticRegression(n_bits=8)
model.fit(X_train, y_train)

# Compile to FHE circuit
model.compile(X_train)

# Encrypted inference
X_enc = model.quantize_input(X_test)
y_pred_enc = model.predict(X_enc, fhe="execute")  # runs on ciphertext
```

---

## FHE for Machine Learning

The dominant application: **private inference** — the model is public (or shared under MPC), but the user's input remains encrypted.

### Challenges

1. **Non-linear activations** — ReLU, sigmoid, softmax require approximation (polynomials) in FHE.
2. **High multiplicative depth** — each layer adds depth; deeper networks hit noise limits faster.
3. **Latency** — even a small ResNet can take seconds to minutes.
4. **Accuracy degradation** — polynomial approximations of activations reduce accuracy.

### Strategies

| Strategy | Description |
|----------|-------------|
| Polynomial activation | Replace ReLU with degree-2/3/7 polynomial approximation |
| Quantisation-aware training | Lower precision reduces noise requirements |
| Network architecture search | Design HE-friendly networks from scratch |
| Bootstrapping amortisation | Batch many inferences in a single bootstrapped computation |
| Hybrid MPC+FHE | Use garbled circuits for non-linearities, FHE for linear layers |

### Notable Works

- **CryptoNets** (Gilad-Bachrach et al., 2016) — first neural network inference over FHE (SEAL, BFV).
- **HEAR** / **LoLa** — optimised CNN pipelines under CKKS.
- **Pegasus** — seamlessly switches between TFHE (for non-linear ops) and CKKS (for linear ops).
- **HEAR** (He-encrypts-all-representations) — transformer inference under FHE.
- **THE-X / Iron** — BERT-style models under FHE.

---

## FHE for Computer Vision

Applying FHE to image inputs and CV models:

```
Encrypted image (ct_img)
        │
[Linear conv layers — CKKS/BFV]
        │
[Polynomial activation — degree-3 approx of ReLU]
        │
[More conv + pool layers]
        │
[Dense layers]
        │
Encrypted prediction (ct_pred)
        │
[Client decrypts] → face detected / not detected
```

### Current State of the Art

| Task | Method | Latency | Accuracy vs. Plaintext |
|------|--------|---------|----------------------|
| MNIST digit classification | CryptoNets (BFV) | ~250 s | 99% (–0.6%) |
| CIFAR-10 classification | LoLa (CKKS) | ~2.2 s | 71.8% (–5.6%) |
| Face detection (sketch) | Pegasus (CKKS+TFHE) | ~30–60 s | Experimental |

Latency is still orders of magnitude higher than plaintext inference, but improving rapidly with hardware acceleration (GPU, FPGA, custom ASICs).

---

## Performance Considerations

| Parameter | Effect on Performance |
|----------|----------------------|
| Polynomial degree `N` | Larger N → higher security, more parallelism, more memory |
| Ciphertext modulus `q` | Larger q → more levels, larger ciphertexts |
| Batching | Pack up to N/2 values → amortise cost over many values |
| Hardware | GPUs provide ~10× speedup for NTT-heavy operations |
| FPGA/ASIC | 100–1000× speedup; active research in Microsoft F1, Intel HEXL |

### HEXL (Intel)

Intel's HEXL library accelerates Number Theoretic Transform (NTT) operations using AVX-512 SIMD instructions, providing 2–4× CPU speedup over baseline implementations.

---

## Open Research Questions

1. **Fast bootstrapping for CKKS** — how to reduce the cost to allow deep network inference?
2. **HE-native architectures** — can we train models designed specifically for FHE constraints?
3. **Hardware acceleration** — dedicated FHE ASICs (MIT F1, CraterLake) approaching near-practical speeds.
4. **Threshold FHE** — distribute decryption key across multiple parties for multi-stakeholder scenarios.
5. **FHE + ZKP** — proving correct FHE computation without revealing the circuit (verifiable FHE).
6. **Automated compilation** — compiling arbitrary PyTorch models to FHE circuits (Concrete-ML direction).

---

*Last updated: 2025 | [Edit this page](../docs/fhe.md)*
