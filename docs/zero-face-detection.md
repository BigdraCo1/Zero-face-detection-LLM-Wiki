# Zero / Privacy-Preserving Face Detection

> Back to [Home](../README.md)

---

## Contents

1. [Motivation](#motivation)
2. [Threat Model](#threat-model)
3. [Approach 1 — FHE-Based Face Detection](#approach-1--fhe-based-face-detection)
4. [Approach 2 — Secure Multi-Party Computation (MPC)](#approach-2--secure-multi-party-computation-mpc)
5. [Approach 3 — Zero-Knowledge Proofs for Face Matching](#approach-3--zero-knowledge-proofs-for-face-matching)
6. [Approach 4 — Trusted Execution Environments (TEE)](#approach-4--trusted-execution-environments-tee)
7. [Approach 5 — Federated & On-Device Processing](#approach-5--federated--on-device-processing)
8. [Comparison of Approaches](#comparison-of-approaches)
9. [Reference Architectures](#reference-architectures)
10. [Known Attacks and Limitations](#known-attacks-and-limitations)
11. [Open Research Questions](#open-research-questions)

---

## Motivation

Conventional face detection and recognition pipelines require uploading raw biometric images to a server. This creates serious privacy risks:

- The server can store, re-use, or leak biometric data.
- A single breach exposes permanently irrevocable biometric identifiers.
- Regulatory frameworks (GDPR, Illinois BIPA, CCPA) increasingly restrict how biometric data is processed.

**Goal**: enable a server to detect / recognise a face *without ever seeing the raw image or embedding*.

---

## Threat Model

We consider two main threat models:

### Honest-But-Curious (Semi-Honest) Server

The server follows the protocol correctly but tries to infer as much information as possible from the data it observes.

- **Guarantee needed**: the server should learn nothing about the image beyond the detection result.
- **Approaches**: FHE, Oblivious Transfer, garbled circuits, TEE.

### Malicious Server

The server may deviate from the protocol to extract information.

- **Guarantee needed**: cryptographically enforced — provably no information leakage regardless of server behaviour.
- **Approaches**: FHE + ZKP (verifiable computation), full MPC with malicious security.

---

## Approach 1 — FHE-Based Face Detection

Run the entire face detection model on a fully encrypted image.

### Protocol

```
Client                                      Server
──────                                      ──────
Image x                                     Public model weights W
  │
[Encrypt with public key pk]
  │
ct_x ────────────────────────────────────► Eval(W, ct_x) = ct_y
                                                │
ct_y ◄───────────────────────────────────────────
  │
[Decrypt with secret key sk]
  │
Bounding boxes / face detected?
```

### Key Requirements

1. The model must be expressed as a low-degree polynomial circuit.
2. Non-linear operations (ReLU, NMS) require polynomial approximation or hybrid TFHE switching.
3. Image must be encoded (e.g., 8-bit pixels packed into CKKS slots).

### Current Research Status

| Component | FHE Feasibility | Notes |
|-----------|----------------|-------|
| 2D convolution | ✅ Efficient | Plaintext weights, CKKS rotation tricks |
| Batch normalisation | ✅ | Fold into conv weights |
| ReLU / activation | ⚠️ Expensive | Replace with degree-3 polynomial; accuracy trade-off |
| Max pooling | ❌ Very expensive | Replace with average pooling or strided conv |
| Non-Maximum Suppression (NMS) | ❌ Currently impractical | Comparison requires many TFHE bootstraps |
| Anchor-based detection head | ⚠️ Partial | Fixed-anchor schemes can be linearised |

### Practical Steps (CKKS + TFHE Hybrid — Pegasus Style)

1. **Linear layers (conv, FC)**: compute under CKKS for efficiency.
2. **Non-linear (ReLU, sigmoid)**: switch to TFHE via key-switching, evaluate exact non-linearity, switch back.
3. **Detection head**: output fixed set of confidence scores per anchor; client performs thresholding in plaintext.

---

## Approach 2 — Secure Multi-Party Computation (MPC)

Split the computation between two (or more) non-colluding servers, or between client and server.

### 2-Party Computation (2PC)

```
Client holds:  image x (secret-shared as x₀)
Server holds:  model weights W (secret-shared as x₁)

Joint computation:
  Linear layers: additive secret sharing — no interaction needed
  Non-linear (ReLU): garbled circuits or OT extension
  Both parties see only their shares; neither learns x or W
```

### Frameworks

| Framework | Protocol | Notes |
|-----------|----------|-------|
| **ABY** | Arithmetic, Boolean, Yao sharing | Flexible switching between modes |
| **EzPC / CrypTen** | GMW / ABY | Facebook; PyTorch-friendly |
| **MP-SPDZ** | SPDZ + many variants | Research-grade, highly flexible |
| **Falcon** | 3-party RSS | Efficient 3-server model for CV |
| **Delphi** | Precomputed garbled circuits | Fast online phase for CNN inference |
| **Cheetah** | HE + OT | State-of-the-art 2PC CNN inference |

### Cheetah Protocol (2022)

State-of-the-art for private CNN inference:

- **Linear layers**: BFV/CKKS homomorphic evaluation.
- **Non-linear layers**: oblivious transfer (OT) extensions.
- End-to-end ResNet-50 on ImageNet: ~2.7 seconds, 175 MB communication.

---

## Approach 3 — Zero-Knowledge Proofs for Face Matching

Instead of proving "this image contains a face", prove:

> "I know a face embedding **e** such that **cos_sim(e, gallery[id]) > threshold**, without revealing **e** or the raw image."

### zkSNARK for Face Verification

```
Prover (client)                      Verifier (server / blockchain)
─────────────────                    ────────────────────────────
Knows: raw image x, embedding e      Knows: public gallery embedding g_id
                                             public threshold τ
                                             public model weights (or commitment)

Prover computes:
  e = FaceNet(x)                     (locally)
  π = SNARK_Prove(
        circuit: e = FaceNet(x) ∧ cos_sim(e, g_id) > τ,
        public_inputs: hash(x), g_id, τ,
        private_inputs: x, e
      )

Prover sends: π, hash(x)

Verifier checks: SNARK_Verify(π, hash(x), g_id, τ) → accept/reject
```

### ZKP Schemes Suited for ML Circuits

| Scheme | Proof size | Verify time | Prover time | Notes |
|--------|-----------|-------------|-------------|-------|
| Groth16 | ~200 bytes | ~1 ms | Minutes for large circuits | Requires trusted setup |
| PLONK | ~400 bytes | ~5 ms | Faster prover than Groth16 | Universal trusted setup |
| STARK | ~100 KB | ~10 ms | Fast; no trusted setup | Quantum-safe |
| Halo2 | ~1 KB | ~10 ms | No trusted setup | Used in Zcash |
| Nova/SuperNova | ~1 KB | fast | Folding-based; good for repeated structure | IVC |

### Challenges

- Neural network circuits are **large** (millions of constraints for a 512-dim embedding model).
- Quantisation required to express floating-point ops as finite-field arithmetic.
- Active research: **EZKL**, **zkml**, **Giza**, **Orion** compile ONNX models to ZKP circuits.

---

## Approach 4 — Trusted Execution Environments (TEE)

Run the face model inside a hardware-isolated enclave. The OS and cloud provider cannot inspect enclave memory.

| Technology | Vendor | Notes |
|-----------|--------|-------|
| Intel SGX | Intel | Strongest isolation; limited memory (EPC); attestation support |
| AMD SEV | AMD | Encrypts VM memory; weaker isolation model than SGX |
| ARM TrustZone | ARM | Used in mobile; limited compute |
| AWS Nitro Enclaves | AWS | Hypervisor-level isolation; no persistent storage |
| Azure Confidential Computing | Microsoft | SGX or SEV-SNP; integrated with Azure ML |

### TEE Face Detection Flow

```
Server TEE Enclave
──────────────────
  Encrypted channel with client (TLS + remote attestation)
  │
  Receive encrypted image → decrypt inside enclave
  │
  Run face detection model (plaintext, fast)
  │
  Return encrypted result (only result, never raw image outside enclave)
```

**Limitation**: requires trusting the hardware manufacturer and correct enclave implementation.

---

## Approach 5 — Federated & On-Device Processing

Move all computation to the client device:

- **On-device inference**: face detection runs locally (e.g., MediaPipe Face Detection, Core ML). Nothing is ever transmitted.
- **Federated learning**: model is trained collaboratively without raw data leaving devices.
- **Limitation**: does not help when the verifier needs to confirm the detection result.

---

## Comparison of Approaches

| Approach | Privacy Guarantee | Latency | Communication | Verification Possible | Practical Today? |
|----------|------------------|---------|---------------|-----------------------|-----------------|
| FHE | Cryptographic (IND-CPA) | High (seconds–minutes) | Low (ciphertext only) | Limited | Partial |
| MPC (2PC) | Computational (semi-honest or malicious) | Medium (~seconds) | High | Yes (with ZKP) | Near-practical |
| ZKP (zkSNARK) | Cryptographic (ZK) | High (proving) | Low (proof only) | Yes | Partial |
| TEE | Hardware trust | Low (~plaintext) | Low | Via attestation | Yes |
| On-device | Physical (no network) | Low | None | No | Yes |

---

## Reference Architectures

### Architecture A — FHE Face Screening (Privacy-First)

```
Client → [FHE Encrypt image] → Server
Server → [Encrypted CNN inference (CKKS + TFHE)] → Client
Client → [Decrypt] → Face bounding boxes
```

Use when: client has strong privacy requirements, server must not see images.

### Architecture B — 2PC Face Verification (Split Trust)

```
Client holds image x (secret share x₀)
Server holds model W (secret share W₀)
Joint 2PC protocol (Cheetah / Delphi) → encrypted decision
```

Use when: model is proprietary AND image is private — both parties want mutual privacy.

### Architecture C — ZKP Face Authentication (Verifiable)

```
Client proves: "I match identity ID" without revealing face
Verifier (smart contract / server) checks proof
```

Use when: non-interactive verification is needed (blockchain, decentralised ID).

### Architecture D — TEE Face Detection (Practical)

```
Client → [Encrypted channel + remote attestation] → SGX Enclave
Enclave → [Plaintext inference] → Encrypted result → Client
```

Use when: latency matters and hardware trust is acceptable.

---

## Known Attacks and Limitations

| Attack | Description | Mitigation |
|--------|-------------|------------|
| Model inversion | Reconstruct input from encrypted activations (if partial info leaks) | Ensure no intermediate ciphertext is released |
| Membership inference | Determine if a face was in the training set | Differential privacy during training |
| Malicious client | Submit adversarial ciphertext to get unintended detections | Input validation + ZKP of well-formed ciphertext |
| Side-channel (TEE) | Timing, cache attacks on SGX enclaves | Constant-time implementations, ORAM for memory access |
| ZKP soundness gaps | Incomplete circuit encoding skips constraints | Formal circuit audits |

---

## Open Research Questions

1. **End-to-end FHE face detection** — can RetinaFace be fully evaluated under CKKS in under 10 seconds?
2. **zkSNARK for ArcFace** — feasibility and proof-generation time for 512-d embeddings.
3. **NMS under encryption** — efficient protocol for non-maximum suppression on encrypted confidence scores.
4. **Private gallery management** — updating the face gallery without revealing which faces are enrolled.
5. **Auditability** — how to audit that the server is running the agreed model, not a backdoored version?

---

*Last updated: 2025 | [Edit this page](../docs/zero-face-detection.md)*
