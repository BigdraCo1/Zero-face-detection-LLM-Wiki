# Resources & References

> Back to [Home](../README.md)

---

## Contents

1. [Seminal Papers](#seminal-papers)
2. [Survey Papers](#survey-papers)
3. [Key Conferences and Journals](#key-conferences-and-journals)
4. [Open-Source Libraries and Frameworks](#open-source-libraries-and-frameworks)
5. [Datasets](#datasets)
6. [Online Courses and Tutorials](#online-courses-and-tutorials)
7. [Research Groups and Labs](#research-groups-and-labs)
8. [Blogs and News Sources](#blogs-and-news-sources)

---

## Seminal Papers

### Large Language Models

| Paper | Year | Key Contribution |
|-------|------|-----------------|
| *Attention Is All You Need* (Vaswani et al.) | 2017 | Introduced the Transformer architecture |
| *BERT: Pre-training of Deep Bidirectional Transformers* (Devlin et al.) | 2018 | Bidirectional pre-training via MLM |
| *Language Models are Unsupervised Multitask Learners* (GPT-2, Radford et al.) | 2019 | Scaling transforms capability |
| *Scaling Laws for Neural Language Models* (Kaplan et al.) | 2020 | Power-law relationship between compute, data, params and loss |
| *Training language models to follow instructions with human feedback* (RLHF, Ouyang et al.) | 2022 | InstructGPT; RLHF for alignment |
| *LLaMA: Open and Efficient Foundation Language Models* (Touvron et al.) | 2023 | Open foundation model; democratised LLM research |
| *Mistral 7B* (Jiang et al.) | 2023 | Sliding window attention; strong small model |

### Computer Vision & Face Recognition

| Paper | Year | Key Contribution |
|-------|------|-----------------|
| *ImageNet Classification with Deep CNNs* (AlexNet, Krizhevsky et al.) | 2012 | Deep learning breakthrough for CV |
| *Deep Residual Learning for Image Recognition* (ResNet, He et al.) | 2015 | Skip connections; very deep networks |
| *An Image Is Worth 16×16 Words* (ViT, Dosovitskiy et al.) | 2020 | Transformers for vision |
| *ArcFace: Additive Angular Margin Loss* (Deng et al.) | 2019 | State-of-the-art face recognition loss |
| *RetinaFace: Single-stage Dense Face Localisation* (Deng et al.) | 2019 | Multi-task face detector, WiderFace SOTA |
| *FaceNet* (Schroff et al.) | 2015 | Triplet loss + L2-normalised embeddings |
| *SCRFD* (Guo et al.) | 2021 | Efficient sample-balanced face detection |
| *Segment Anything* (Kirillov et al.) | 2023 | Promptable segmentation foundation model |

### Fully Homomorphic Encryption

| Paper | Year | Key Contribution |
|-------|------|-----------------|
| *A Fully Homomorphic Encryption Scheme* (Gentry) | 2009 | First FHE construction (PhD thesis) |
| *(Leveled) Fully Homomorphic Encryption without Bootstrapping* (BGV, Brakerski et al.) | 2011 | Efficient levelled FHE |
| *Somewhat Practical Fully Homomorphic Encryption* (BFV, Fan & Vercauteren) | 2012 | Practical integer FHE |
| *Homomorphic Encryption for Arithmetic of Approximate Numbers* (CKKS, Cheon et al.) | 2017 | Approximate FHE ideal for ML |
| *TFHE: Fast Fully Homomorphic Encryption over the Torus* (Chillotti et al.) | 2016 | Fast bootstrapping per gate |
| *Bootstrapping for Approximate Homomorphic Encryption* (Han & Ki) | 2020 | Practical CKKS bootstrapping |

### Private ML Inference

| Paper | Year | Key Contribution |
|-------|------|-----------------|
| *CryptoNets* (Gilad-Bachrach et al.) | 2016 | First neural network inference under FHE |
| *SecureML* (Mohassel & Zhang) | 2017 | 2PC for neural network training |
| *Delphi* (Mishra et al.) | 2020 | Efficient 2PC CNN inference (HE + GC) |
| *Cheetah* (Huang et al.) | 2022 | HE + OT state-of-the-art 2PC inference |
| *Pegasus* (Lu et al.) | 2021 | CKKS ↔ TFHE bridge for CNN inference |
| *Iron* (Hao et al.) | 2022 | Transformer inference under FHE (CKKS) |
| *THE-X* (Chen et al.) | 2022 | Efficient transformer inference under FHE |

### Zero-Knowledge Proofs

| Paper | Year | Key Contribution |
|-------|------|-----------------|
| *How to prove a theorem so that no one else can claim it* (Goldwasser, Micali, Rackoff) | 1989 | Foundational ZKP paper |
| *Groth16* (Groth) | 2016 | Most-used zk-SNARK; small proof, fast verify |
| *PLONK* (Gabizon, Williamson, Ciobotaru) | 2019 | Universal trusted setup |
| *Halo2* (Bowe, Grigg, Hopwood) | 2019 | Recursive SNARKs without trusted setup |
| *Scalable, transparent, and post-quantum secure computational integrity* (STARK, Ben-Sasson et al.) | 2019 | Transparent, post-quantum ZKP |

### AI × Cryptography

| Paper | Year | Key Contribution |
|-------|------|-----------------|
| *Deep Learning with Differential Privacy* (DP-SGD, Abadi et al.) | 2016 | Differentially private neural network training |
| *Advances and Open Problems in Federated Learning* (Kairouz et al.) | 2021 | Comprehensive FL survey |
| *Inverting Gradients* (Geiping et al.) | 2020 | Gradient inversion attack on FL |
| *Radioactive Data* (Sablayrolles et al.) | 2020 | Watermarking training data |
| *AlphaTensor* (Fawzi et al., DeepMind) | 2022 | AI-discovered faster matrix multiplication |

---

## Survey Papers

| Survey | Scope |
|--------|-------|
| *A Survey on Homomorphic Encryption Schemes* (Acar et al., 2018) | FHE overview |
| *Privacy-Preserving Deep Learning* (Mireshghallah et al., 2020) | DP, FL, FHE for DL |
| *SoK: Privacy-Preserving Machine Learning* (Mireshghallah et al., 2021) | Systematic comparison of PML approaches |
| *A Survey of Zero-Knowledge Proof for ML* (Sun et al., 2023) | zkML landscape |
| *Trustworthy AI: A Computational Perspective* (Liu et al., 2021) | Broad AI safety/security |
| *Deep Face Recognition: A Survey* (Wang & Deng, 2021) | Face recognition methods |

---

## Key Conferences and Journals

### Cryptography

| Venue | Type | Focus |
|-------|------|-------|
| **CRYPTO** | Conference | Theoretical and applied cryptography |
| **EUROCRYPT** | Conference | European cryptography conference |
| **ASIACRYPT** | Conference | Asian cryptography conference |
| **CCS** | Conference | Computer and communications security |
| **IEEE S&P (Oakland)** | Conference | Security and privacy |
| **USENIX Security** | Conference | Systems security |
| **Journal of Cryptology** | Journal | Peer-reviewed cryptographic theory |

### Machine Learning / AI

| Venue | Type | Focus |
|-------|------|-------|
| **NeurIPS** | Conference | Broad ML research |
| **ICML** | Conference | International Conference on ML |
| **ICLR** | Conference | Learning representations |
| **CVPR** | Conference | Computer vision |
| **ICCV** | Conference | Computer vision (biennial) |
| **ECCV** | Conference | European computer vision |
| **AAAI** | Conference | Broad AI |

### Privacy & Policy

| Venue | Type | Focus |
|-------|------|-------|
| **PETS** | Conference | Privacy Enhancing Technologies |
| **FAccT** | Conference | Fairness, Accountability, Transparency |
| **IEEE Transactions on Information Forensics** | Journal | Biometrics, forensics, security |

---

## Open-Source Libraries and Frameworks

### FHE

| Library | Language | URL |
|---------|----------|-----|
| OpenFHE | C++ | https://github.com/openfheorg/openfhe-development |
| SEAL | C++ | https://github.com/microsoft/SEAL |
| HElib | C++ | https://github.com/homenc/HElib |
| Concrete / TFHE-rs | Rust/Python | https://github.com/zama-ai/concrete |
| Concrete-ML | Python | https://github.com/zama-ai/concrete-ml |
| Lattigo | Go | https://github.com/tuneinsight/lattigo |
| HEaaN.STAT | C++ | https://heaan.it |

### Secure MPC / 2PC

| Library | Notes |
|---------|-------|
| MP-SPDZ | https://github.com/data61/MP-SPDZ |
| ABY | https://github.com/encryptogroup/ABY |
| CrypTen (Facebook) | https://github.com/facebookresearch/CrypTen |
| EzPC | https://github.com/mpc-msri/EzPC |
| MOTION | https://github.com/encryptogroup/MOTION |

### ZKP / zkML

| Library | Notes |
|---------|-------|
| EZKL | https://github.com/zkonduit/ezkl |
| Circom | https://github.com/iden3/circom |
| snarkjs | https://github.com/iden3/snarkjs |
| Halo2 | https://github.com/zcash/halo2 |
| RISC Zero | https://github.com/risc0/risc0 |
| sp1 (Succinct) | https://github.com/succinctlabs/sp1 |

### Face Detection / Recognition

| Library | Notes |
|---------|-------|
| InsightFace | https://github.com/deepinsight/insightface |
| RetinaFace | https://github.com/biubug6/Pytorch_Retinaface |
| MediaPipe | https://github.com/google/mediapipe |
| OpenCV | https://github.com/opencv/opencv |
| FaceNet-PyTorch | https://github.com/timesler/facenet-pytorch |
| DeepFace | https://github.com/serengil/deepface |

### Differential Privacy

| Library | Notes |
|---------|-------|
| Opacus (PyTorch) | https://github.com/pytorch/opacus |
| TensorFlow Privacy | https://github.com/tensorflow/privacy |
| Google DP library | https://github.com/google/differential-privacy |

---

## Datasets

### Computer Vision / Face

| Dataset | License | URL |
|---------|---------|-----|
| WIDER FACE | Research only | http://shuoyang1213.me/WIDERFACE/ |
| LFW (Labeled Faces in the Wild) | Unrestricted | http://vis-www.cs.umass.edu/lfw/ |
| VGGFace2 | Research | https://github.com/ox-vgg/vgg_face2 |
| FDDB | Research | http://vis-www.cs.umass.edu/fddb/ |
| CelebA | Research | https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html |
| IJB-C | Government (NIST) | https://www.nist.gov/programs-projects/face-challenges |
| MS1M-ArcFace (filtered) | Research | https://github.com/deepinsight/insightface |

### NLP / LLM Benchmarks

| Dataset | Notes |
|---------|-------|
| The Pile | Large open-source LLM training corpus |
| MMLU | https://github.com/hendrycks/test |
| HumanEval | https://github.com/openai/human-eval |
| GSM8K | https://github.com/openai/grade-school-math |

---

## Online Courses and Tutorials

| Resource | Topic | URL |
|----------|-------|-----|
| **Zama FHE tutorials** | FHE, Concrete-ML | https://github.com/zama-ai/concrete-ml/tree/main/use_case_examples |
| **OpenFHE documentation** | FHE | https://openfhe-development.readthedocs.io |
| **Dan Boneh's Cryptography I** | Foundational crypto | https://www.coursera.org/learn/crypto |
| **EZKL documentation** | zkML | https://docs.ezkl.xyz |
| **Andrej Karpathy's LLM videos** | LLMs from scratch | https://github.com/karpathy |
| **fast.ai Practical Deep Learning** | Computer vision | https://course.fast.ai |
| **CS231n (Stanford)** | CNN for Visual Recognition | https://cs231n.stanford.edu |
| **Privacy-Preserving ML (CMU)** | Private ML | https://ppml-workshop.github.io |

---

## Research Groups and Labs

| Group | Institution | Focus |
|-------|-------------|-------|
| **Zama AI** | Paris, France | FHE tooling and applications |
| **Microsoft Research Cryptography** | Redmond, USA | SEAL, FHE hardware, secure computation |
| **IBM HRL** | USA | HElib, privacy-preserving AI |
| **CrypTen team (Meta)** | USA | MPC for ML |
| **SNUCRYPTO** | Seoul National U. | CKKS, HEaaN |
| **Yonsei Cryptography Lab** | Yonsei U. | FHE optimisation |
| **Berkeley RISELab** | UC Berkeley | Systems for AI, privacy |
| **Turing Institute Privacy group** | UK | Differential privacy, federated learning |
| **InsightFace / MXNet CV team** | Beihang U. | Face recognition (ArcFace) |

---

## Blogs and News Sources

| Source | Content |
|--------|---------|
| [Zama AI Blog](https://www.zama.ai/blog) | FHE, Concrete-ML tutorials and research updates |
| [OpenMined Blog](https://blog.openmined.org) | Privacy-preserving ML, federated learning |
| [zkML Substack / Newsletter](https://zkml.substack.com) | zkML ecosystem updates |
| [The Gradient](https://thegradient.pub) | Deep dives on ML research |
| [Distill.pub](https://distill.pub) | Interactive ML explanations |
| [IACR ePrint](https://eprint.iacr.org) | Cryptography preprints |
| [ArXiv cs.CR + cs.LG](https://arxiv.org) | Daily preprints |
| [Hugging Face Blog](https://huggingface.co/blog) | LLMs, open models, datasets |

---

*Last updated: 2025 | [Edit this page](../docs/resources.md)*
