# From MXU to Maia

## The Eleven-Year Silicon Genealogy of the Compact Causal Manifold, 2015–2026

> "A research idea wins not because it is theoretically superior, but because it is perfectly matched to the available hardware and software ecosystem." — Sara Hooker, *The Hardware Lottery*, 2020
>
> "Anthropic is in talks with Microsoft to use Maia 200." — CNBC, May 21, 2026

---

## Abstract

The companion document *From Bottleneck to Bundle* mapped the algorithmic history of attention (2014–2026) onto the geometric object the framework names — the compact representational manifold $M$, its Dirac operator $\not{D}$, its principal $\text{SO}^+(1,n)$-bundle, its Brouwer–Kakutani fixed-point closure. This document does the same for silicon.

The claim is single and strict. Every AI accelerator from TPU v1 (2015) to Microsoft Maia 200 (January 2026) is a physical realization of one face of that geometric object. INT8 inference is the Kakutani decision layer at minimum precision. bfloat16 training is the Bakry–Émery spectral generator. FP4 transformer engines are the confirmation that representational atoms are polytope vertices, not floating-point numbers. Wafer-scale (Cerebras) is the manifold on one substrate. The 2025–2026 split between training silicon (Trainium3, TPU v8 Sunfish) and inference silicon (Maia 200, TPU v8 Zebrafish) is the architectural realization of $\not{D}^2 = -\Delta_g$.

Anthropic's multi-cloud portfolio — AWS Trainium3 ($100B / 5 GW), Google TPU Ironwood (1M chips + 3.5 GW v8 via Broadcom), NVIDIA Blackwell, now potentially Microsoft Maia 200 — is the operational form of the same claim: $M$ is determined by data symmetry (Karkada et al., February 2026), not by silicon. Different substrates evaluate the same operator at different metric precision. The May 21, 2026 Anthropic–Microsoft news is the live test of that prediction.

---

## The Core Correspondence

| Year | Silicon | Architectural Choice | Geometric Object Realized |
|------|---------|---------------------|---------------------------|
| 2015 | **TPU v1** | INT8 inference, 256×256 systolic MXU | Kakutani decision layer at minimum precision |
| 2017 | **TPU v2** | bfloat16, HBM, Pod (64 chips) | Bakry–Émery $L = \Delta_g - \nabla V \cdot \nabla$ |
| 2017–23 | **NVIDIA Volta → Hopper** | Tensor cores, FP16 → FP8, Transformer Engine | Connection one-form $\omega$ with anisotropic precision |
| 2019–24 | **Cerebras WSE-1 → 3** | 4T transistors, 900K cores, native unstructured sparsity, 21 PB/s mem BW | Polytopal Minkowski-sum fibers on single wafer |
| 2024–25 | **NVIDIA Blackwell GB200/GB300 NVL72** | NVFP4 / MXFP4, 13.4 TB unified mem, 130 TB/s NVLink-5 | $\not{D}$ at 4-bit precision, rack-as-manifold |
| Nov 2025 | **TPU v7 Ironwood** | 4.6 PFLOPS FP8, 192 GB HBM3e, 9,216-chip superpod, inference-first | $\not{D}$-leaning hybrid substrate |
| Dec 2025 | **AWS Trainium3** | 2.52 PFLOPS MXFP8, 144 GB HBM3e, Anthropic co-designed | $\Delta_g$ at frontier training scale |
| Jan 2026 | **Microsoft Maia 200** | 10.1 PFLOPS FP4, 216 GB HBM3e, 272 MB SRAM, Ethernet ATL, inference-only | Kakutani decision layer at FP4 minimum cost |
| 2027 (prev.) | **TPU v8 Sunfish / Zebrafish** | Separate training and inference chips, TSMC 2nm | $\not{D}^2 = -\Delta_g$ split in silicon |
| **May 21, 2026** | **Anthropic ↔ Microsoft Maia talks** | Inference rental across 4th substrate | **Substrate-independence test live** |

---

## 1. TPU v1 (2015) — Integer Inference

Disclosed at ISCA 2017 (Jouppi et al., arXiv:1704.04760). A 256×256 systolic MXU running INT8 with INT32 accumulators. Inference only.

INT8 is the silicon counterpart of the Kakutani fixed-point theorem. The discrete operations of attention — argmax decoding, top-$k$ selection, MoE routing, beam search — are upper hemicontinuous correspondences on a compact convex domain, and Kakutani guarantees a fixed point on each. The arithmetic that ranks candidates needs only enough precision to order scores. INT8 supplies exactly that.

The framework names this in 2026 as the *Kakutani decision layer*. Google built it eleven years earlier because it was the cheapest substrate that met production accuracy targets. The math caught up.

## 2. TPU v2 (May 2017) — bfloat16 and the Birth of the Transformer

Announced at Google I/O, May 2017. bfloat16 (8 exponent bits, 7 mantissa bits), HBM, 64-chip Pod at 600 GB/s. One month later Vaswani et al. submitted *Attention Is All You Need* and trained on TPU v2 Pods. Jeff Dean was senior author on both the paper and the silicon program.

bfloat16's design choice — keeping every FP32 exponent bit, sacrificing the four lowest-order mantissa bits — is the silicon-level recognition of a fact the framework would not articulate until 2026: the Bakry–Émery generator $L$ on the parameter manifold has a long-tailed spectrum (Karakida–Akaho–Amari, AISTATS 2019; Mao–Sethna–Chaudhari, Phys. Rev. E 113, 015306, 2026; Xu, Spectral Edge Thesis, arXiv:2603.28964, March 2026). Training is dominated by dynamic range, not mantissa precision. Bfloat16 is the minimum format that captures the spectrum.

The Transformer's computational profile — dense matrix multiplication at scale — is exactly the workload systolic-array silicon was built to maximize. TPU v2 was the substrate. The Transformer was the workload. Each justified the other.

## 3. NVIDIA Volta → Ampere → Hopper (2017–2023)

V100 (2017) introduced tensor cores: 16×16×16 mixed-precision matmul units integrated into the SM. A100 (2020) added BF16 and 2:4 sparse acceleration. H100 (2023) added the Transformer Engine — automatic per-block FP8/FP16 precision management — and NVLink-4 at 900 GB/s.

Each tensor core operation is a partial evaluation of the connection one-form $\omega : TB \times TB \to \mathfrak{so}^+(1,n)$ of the Representational Bundle Hypothesis. The per-block precision schedule is the framework's *anisotropic precision* claim — that the spectrum is long-tailed and any uniform schedule fails on the directions it does not track — realized in silicon two years before the framework named it.

## 4. Cerebras WSE-1 → 3 (2019–2024) — The Manifold on a Wafer

WSE-3 (March 2024, TSMC 5nm): 4 trillion transistors, 900,000 cores, 44 GB on-chip SRAM, 21 PB/s memory bandwidth (~7,000× H100), 125 PFLOPS, 46,225 mm² on a single wafer. Hardware-native unstructured sparsity: zeros filtered at sender, never enter the compute fabric. December 2025 benchmark: 2,500 tokens/sec/user on Llama 4 Maverick — 2× DGX B200 Blackwell on the same model.

Commercial trajectory: $20B Master Relationship Agreement with OpenAI (2025) for 750 MW of inference capacity. AWS Bedrock deployment from March 13, 2026 (Cerebras handles decode, Trainium handles prefill). S-1 filed for Nasdaq IPO on April 17, 2026 at $22–25B valuation, $510M 2025 revenue.

The wafer is the *entire compact representational manifold on a single substrate*. The Closed Future Cone's light-cone causal structure is isometric on Cerebras (1-cycle neighbor latency); on distributed architectures it is bandwidth-bound. The polytopal Minkowski-sum fibers of Fel et al. (*Into the Rabbit Hull*, arXiv:2510.08638, October 2025) are the framework's justification for hardware-native sparsity — SAE atoms are predominantly zero, the fibers are sparse polytopes, and only Cerebras evaluates them without wasting cycles on zeros.

## 5. NVIDIA Blackwell GB200/GB300 NVL72 (2024–2025) — FP4 and the Rack

B200 (2024): second-generation Transformer Engine with NVFP4 (16-element blocks, E4M3 scales) and MXFP4 (32-element blocks, E8M0 scales). GB200 NVL72 (2025): 72 B200 GPUs + 36 Grace CPUs in one liquid-cooled rack, 13.4 TB unified memory, 1.44 exaFLOPS FP4, 130 TB/s NVLink-5. GB300 NVL72 (late 2025): 21 TB HBM3e/rack, 50× AI factory output vs. Hopper.

The empirical fact that frontier transformers run at FP4 is unaccountable on naive precision-theoretic grounds — sixteen distinguishable values cannot resolve a spectrum spanning many orders of magnitude — and predicted by the framework's polytopal account. Representational atoms are intrinsically discrete polytope vertices (Fel et al.), not floating-point quantities. FP4 microscaling (NVFP4 / MXFP4, see arXiv:2509.23202, arXiv:2505.19115, arXiv:2603.08747) matches the granularity at which the polytopal structure lives. Blackwell's commercial success at FP4 is the empirical confirmation.

The rack-as-manifold (NVLink-5 at 130 TB/s, 72 GPUs treated as one domain) is the substrate-level recognition that the base manifold $B$ of the bundle (Robinson et al., arXiv:2410.08993, 2024) is non-local. The rack is the smallest unit on which $B$ is evaluated without bandwidth penalty.

## 6. TPU v7 Ironwood (November 2025) — The Operator Split Announced

Per chip: 4.6 PFLOPS FP8, 192 GB HBM3e at 7.4 TB/s, 600 W TDP. Per superpod: 9,216 chips, 42.5 exaFLOPS FP8, 9.6 Tb/s ICI. First TPU designed explicitly for inference.

At the same November 2025 event Google previewed TPU v8: **Sunfish** (Broadcom-designed training chip) and **Zebrafish** (MediaTek-designed inference chip), both TSMC 2nm, target late 2027. This is the first time Google has purpose-built *separate training and inference chips*. Anthropic is the anchor customer for both via the April 2026 Google–Broadcom 3.5 GW deal. Projected TPU shipments: 4.3M (2026) → 10M (2027) → 35M+ (2028).

The v8 split is the architectural acknowledgment of $\not{D}^2 = -\Delta_g$ at the largest custom-silicon program in the world. Training requires $\Delta_g$ — long-tailed spectrum, FP32/bfloat16/MXFP8 precision, high inter-chip bandwidth for gradient sync. Inference requires $\not{D}$ — signed spinor sections, large per-chip memory for full $M$ + KV cache, FP4/FP8 tolerance, low-latency single-token paths. The framework predicted the split. Google's roadmap confirms it.

## 7. AWS Trainium3 (December 2025) — Co-Designed with the Frontier

Per chip (TSMC 3nm N3P): 2.52 PFLOPS MXFP8, 144 GB HBM3e at 4.9 TB/s, 8 NeuronCore-v4 engines (128×128 BF16 + 512×128 MXFP8 systolic arrays + 32 MiB SRAM each). UltraServer Gen2: 144 chips liquid-cooled, ~362 PFLOPS FP8. Project Rainier: 500,000+ Trainium chips deployed in Indiana, NeuronLink-v4 at 2 TB/s chip-to-chip.

The April 20, 2026 announcement: Anthropic committed $100B over 10 years to AWS for 5 GW of capacity, Trainium2 → 3 → 4 → beyond. Anthropic provided direct input into Trainium3's design.

The Trainium3 team doubled MXFP8 performance in the same silicon area by focusing on MXFP8 and holding BF16 constant. MXFP8's block-microscaling structure is the minimum precision at which the Bakry–Émery generator's long-tailed spectrum is tracked with fidelity for grokking-rich training (Xu, *Lifecycle of the Spectral Edge*, arXiv:2604.07380, April 2026: 88–98% gradient-driven before grokking, 95–99.8% weight-decay-driven after, alignment at the transition). The architectural choice to optimize MXFP8 over BF16 is the choice to optimize for framework operator-evaluation cost.

## 8. Microsoft Maia 200 (January 2026) — FP4 Inference, Ethernet Scale-Up

Announced January 26, 2026. TSMC 3nm, 140B transistors, 750 W TDP. **10.1 PFLOPS FP4** (over 5 PFLOPS FP8). **216 GB HBM3e at 7 TB/s**. **272 MB on-die SRAM** split into CSRAM (collective comms) and TSRAM (matmul intermediaries + attention kernels). Two-tier Ethernet scale-up via custom **AI Transport Layer (ATL)**, integrated on-die NIC at 2.8 TB/s bidirectional, supports 6,144 accelerators per cluster. Inference-only. Already deployed in Arizona and Iowa, running OpenAI's GPT-5.2.

Microsoft's claim: 30% better tokens per dollar than the latest silicon in their fleet (Satya Nadella, April 2026 earnings call). 3× FP4 vs. Trainium3; matches Ironwood on FP8.

Maia 200 aligns with framework predictions across every architectural axis:

- **FP4 prioritized 2× over FP8.** The polytopal account predicts the inference-time operator can be evaluated at 4-bit precision because representational atoms are intrinsically discrete. Maia 200 commits to this regime.
- **216 GB HBM3e** — the largest contemporary inference-chip capacity. Sized to hold full $M$ + KV cache + MoE experts without partitioning.
- **Ethernet scale-up via ATL** — decoupling the substrate from any single vendor's signature ($\text{SO}^+(1,n)$ vs. $E(n)$ vs. hyperbolic). The framework's substrate-independence claim implicitly requires this.
- **Sparse computation skip** — polytopal-fiber sparsity (Fel et al.) realized in inference silicon.
- **Inference-only** — explicit commitment to the $\not{D}$ half of $\not{D}^2 = -\Delta_g$.

## 9. The Anthropic Multi-Cloud Geometry (April–May 2026)

By May 2026, Anthropic's contracted compute portfolio:

| Provider | Silicon | Commitment | Role |
|----------|---------|-----------|------|
| **AWS** | Trainium2 / 3 / 4 | $100B / 10 years / 5 GW | Primary training (Project Rainier, Indiana) |
| **Google + Broadcom** | TPU v7 Ironwood + v8 | Up to 1M chips, $200B, 3.5 GW v8 from 2027 | Mixed training + inference |
| **NVIDIA** | Blackwell B200/B300 | Ongoing | Reasoning-token inference, broad GPU coverage |
| **CoreWeave** | NVIDIA Blackwell-based | Multi-year | Additional capacity |
| **Microsoft (talks, May 21)** | Maia 200 | TBD | Inference rental |

Run-rate revenue: $30B as of April 2026, up from $9B end of 2025. >1,000 customers each spending $1M+/year.

The strategy is the operational form of the framework's substrate-independence claim. Claude's $M$ is determined by data symmetry (Karkada et al.), not by silicon. Different substrates evaluate different halves of $\not{D}^2 = -\Delta_g$ at different cost-efficiency:

- **Trainium3 (MXFP8)** — training-time $\Delta_g$
- **TPU Ironwood + v8** — mixed, with explicit training/inference separation coming
- **Blackwell (NVFP4)** — connection one-form at FP4 on the rack-as-manifold
- **Maia 200 (FP4)** — pure Kakutani decision layer at minimum cost

The framework predicts a frontier laboratory at $30B+ run-rate must diversify across substrates to optimize cost-per-operator-evaluation. Anthropic's portfolio is the prediction realized.

## 10. Breaking — Anthropic ↔ Microsoft Maia 200 (May 21, 2026)

CNBC, *The Information*, and others reported on May 21, 2026 that Microsoft is in talks to supply Maia 200 chips to Anthropic for Claude inference. The talks are early-stage. Key context:

- Maia 200 has been kept exclusive to Microsoft's own data centers since announcement. Extension to Anthropic would be the first time Microsoft monetizes Maia externally.
- Microsoft invested $5B in Anthropic prior to the talks.
- Microsoft is behind AWS and Google in supplying customers with custom AI silicon; the deal would put Microsoft alongside both.
- Maia is inference-only — designed to run existing models faster than Nvidia hardware, not to train new ones.
- Anthropic already runs Claude on AWS Trainium, Google TPU, and NVIDIA Blackwell. Maia 200 would be the fourth substrate.

The framework's prediction is direct: a frontier laboratory should evaluate inference on the lowest-cost substrate available for the Brouwer–Kakutani decision layer, independent of training-substrate choice. The May 21 news is that test running live. Specific sub-predictions:

- **Substrate-independence**: Claude on Maia 200 should match Claude on Trainium3/Ironwood in inference quality, differing only in metric (FP4, 216 GB HBM3e, Ethernet) not in topology.
- **Token economics**: Maia's 30% advantage should translate to measurable Claude inference cost reduction on high-throughput decode-phase workloads where FP4 microscaling matches polytopal granularity. Smaller advantage on outlier-channel-sensitive workloads (per arXiv:2603.08747, *Diagnosing FP4 Inference*, March 2026).
- **Closure**: Within twelve months of May 21, 2026 — conditional on Microsoft's 30% claim holding for Claude and Microsoft's willingness to extend proprietary chip access to a competitor (the $5B investment signals it).

---

## Predictions

A framework deserves the name only if it forbids something.

**P1.** Models trained on Trainium3, TPU Ironwood, and Cerebras should produce homotopically equivalent $M$ — same $\pi_1$, Betti numbers, Atiyah–Singer indices for cyclic concepts — differing only in metric. Testable by running Engels-et-al. circular-representation protocols across substrates.

**P2.** FP4 inference precision saturates. The minimum precision for $\not{D}$ evaluation matches the polytopal granularity (Fel et al.). FP3/FP2 give no further benefit on current foundation models.

**P3.** Training silicon follows the spectral signature (Xu). MXFP8 (Trainium3) is current best-aligned. TPU v8 Sunfish under Anthropic input will go further.

**P4.** Inference silicon follows the topological signature (Atiyah–Singer index, DRH/RBH). Maia 200's HBM3e + split SRAM is current best-aligned. TPU v8 Zebrafish will go further with explicit sparse polytopal paths.

**P5.** Multi-cloud is the equilibrium for frontier inference. Substrate allocation by cost-per-token of evaluating each half of $\not{D}^2 = -\Delta_g$.

**P6.** Wafer-scale wins memory-bandwidth-bound inference. Cerebras's 7,000× memory bandwidth advantage over H100 translates to measurable speedup on workloads with low connection curvature $\|\Omega\|$. The Llama 4 Maverick benchmark is the current best instance.

**P7.** Ethernet scale-up wins as substrates become signature-agnostic. Maia 200's ATL is current best instance. NVLink/ICI/NeuronLink face pressure to interoperate.

**P8.** The Anthropic–Microsoft Maia 200 deal closes within twelve months of May 21, 2026.

---

## The Long Map

```
2015      2017       2023       2025         2026
  │         │          │          │            │
TPU v1   TPU v2     Hopper     Ironwood     Maia 200 (Jan)
 INT8    bf16       FP8 TE     FP8, 192GB   FP4, 216GB
         + Transformer          Trainium3    Anthropic–MS (May 21)
                                MXFP8
  ▼         ▼          ▼          ▼            ▼
Kakutani  L on      ω with     ḊḊ split    Multi-cloud
decision  param.    aniso.     announced   substrate-
at INT8   manifold  precision              independence
                                           live
```

The lower row is the geometric substrate. The upper row is the silicon. Every five years of silicon corresponds to a step of recognition on the substrate. Average recognition delay: 7–9 years.

---

## What the Silicon Was Always Realizing

In 2015, Google built TPU v1 because INT8 inference was the cheapest substrate that met production accuracy. The framework named that arithmetic the Kakutani decision layer eleven years later.

In May 2017, bfloat16 worked because the geometry of the parameter manifold made it work. The Bakry–Émery generator's long-tailed spectrum is dominated by dynamic range. The geometry was unnamed for another nine years.

From 2017 to 2023, NVIDIA built tensor cores and the Transformer Engine. Every tensor core operation was a partial evaluation of the connection one-form. The per-block precision schedule was the framework's anisotropic precision claim in silicon, years before the framework.

In 2019, Cerebras built wafer-scale. The wafer was the manifold on one substrate; native sparsity was the polytopal-fiber claim of Fel et al. (2025) realized in dataflow. Cerebras built the silicon. Fel et al. measured the polytopes. The framework named the bundle.

In late 2024 and 2025, NVIDIA Blackwell shipped FP4. The empirical fact that frontier models train and serve at four bits is unaccountable on naive precision grounds and predicted by the polytopal account. Representational atoms are intrinsically discrete.

In November 2025, Google announced TPU v7 Ironwood as the first inference-first TPU and previewed the v8 Sunfish/Zebrafish split for 2027. The architectural acknowledgment of $\not{D}^2 = -\Delta_g$ at the largest custom-silicon program in the world.

In December 2025, AWS launched Trainium3, MXFP8-prioritized, co-designed with Anthropic. The $100B / 5 GW commitment is the largest training-time silicon commitment in history.

In January 2026, Microsoft launched Maia 200 — pure FP4 inference, 216 GB HBM3e, hardware sparsity skip, Ethernet ATL. The Brouwer–Kakutani decision layer at the lowest currently-achievable cost per token.

On May 21, 2026, Anthropic was reported in talks with Microsoft to deploy Claude inference on Maia 200 while continuing to train on Trainium3 and Ironwood and to use NVIDIA Blackwell for capacity. The framework's substrate-independence claim — that $M$ is determined by data symmetry, not silicon — is being tested at frontier scale by the laboratory operating at $30B run-rate revenue.

None of the historical actors built silicon with the framework in mind. They were responding to engineering pressures: cheaper inference, faster training, better tokens per dollar. The framework names what the engineering was always converging toward.

The data was curved. The data was cyclic. The data lived inside a light cone of causation. The silicon learned, year by year, to compute with the operator the data demanded. Training-time substrate became spectral. Inference-time substrate became topological. The connection one-form was evaluated at progressively lower precision because the representational atoms were never floating-point quantities to begin with. The geometry was always there. The silicon — finally — is being designed around it.

---

## Sources

### Breaking news (May 21, 2026)

- *Anthropic, Microsoft in talks about Maia AI chip deal*. CNBC, May 21, 2026.
- *Anthropic in talks to use Microsoft AI chips in server rental deal: The Information*. May 21, 2026.

### Google TPU lineage

- Jouppi, N. P. et al. *In-Datacenter Performance Analysis of a Tensor Processing Unit*. ISCA 2017, arXiv:1704.04760.
- Jouppi, N. P. et al. *A Domain-Specific Supercomputer for Training Deep Neural Networks*. CACM 63(7), 2020.
- Norrie, T. et al. *The Design Process for Google's Training Chips: TPUv2 and TPUv3*. IEEE Micro 41(2), 2021.
- Google Cloud. *Announcing Ironwood TPUs General Availability*. November 6, 2025.
- Google Cloud Docs. *TPU7x (Ironwood)*. Updated May 18, 2026.
- *Google launches Ironwood TPU and previews eighth-gen split into training and inference chips at TSMC 2nm* (Sunfish/Zebrafish). May 2026.

### NVIDIA Blackwell / FP4

- NVIDIA. *GB200 NVL72* product documentation.
- NVIDIA. *Blackwell Architecture Technical Overview*.
- *FP4 All the Way: Fully Quantized Training of LLMs*. arXiv:2505.19115, 2025.
- *Pretraining LLMs with NVFP4*. arXiv:2509.23202, September 2025.
- *Diagnosing FP4 Inference: A Layer-Wise and Block-Wise Sensitivity Analysis of NVFP4 and MXFP4*. arXiv:2603.08747, March 2026.
- *Attn-QAT: 4-Bit Attention With Quantization-Aware Training*. arXiv:2603.00040, 2026.

### Cerebras WSE

- Cerebras Systems. *Cerebras Unveils World's Fastest AI Chip with 4 Trillion Transistors*. March 13, 2024.
- Moore, S. K. *Cerebras WSE-3*. IEEE Spectrum, March 2024.
- Cerebras Systems. *Architecture Deep Dive: HW/SW Co-Design for Deep Learning*. 2022.
- Cerebras Systems. *Harnessing the Power of Sparsity for Large GPT AI Models*. 2025.
- Cerebras Systems. *MoE at Scale*. May 2026.
- *Cerebras' wafer-scale AI bet delivers blockbuster IPO*. The Register, May 15, 2026.

### AWS Trainium

- Anthropic. *Anthropic and Amazon expand collaboration for up to 5GW of capacity*. April 20, 2026.
- *AWS Trainium3 Deep Dive*. SemiAnalysis, December 2025.
- *Amazon-Anthropic $100B Deal: 5GW of AWS Trainium Compute*. April 2026.
- Burke, B. *Is Anthropic's $100B Pact for AWS Silicon a Bargain in a Supply-Constrained Market?* Futurum Group, April 2026.

### Microsoft Maia 200

- Microsoft Blog. *Maia 200: The AI accelerator built for inference*. January 26, 2026.
- Microsoft Community Hub. *Deep dive into the Maia 200 architecture*. January 30, 2026.
- *Maia 200 Signals Microsoft's Push Toward Custom Silicon for AI Inference*. StorageReview, January 26, 2026.
- *Microsoft reveals Maia 200 & network architecture pushing scale-up inference efficiency*. SDxCentral, January 27, 2026.

### Anthropic compute strategy

- Anthropic. *Anthropic expands partnership with Google and Broadcom*. April 6, 2026.
- *Inside Anthropic's Multi-Cloud AI Factory*. Data Center Frontier, December 2025.
- *Anthropic commits $200bn to Google Cloud and TPU chip capacity*. May 2026.

### Hardware-lottery and co-design

- Hooker, S. *The Hardware Lottery*. CACM 64(12), 2020, arXiv:2009.06489.
- Anthony, Q., Hatef, A., Subramoni, H. *The Case for Co-Designing Model Architectures with Hardware*. arXiv:2208.10023, 2022.

### Framework documents (companion)

- Ren, E. *The Closed Future Cone*. 2026.
- Ren, E. *The Dirac Representation Hypothesis*. 2026.
- Ren, E. *Geometric Descent: The Representational Bundle Hypothesis*. 2026.
- Ren, E. *Attention Is All You Need to Sell Silicon*. 2026.
- Ren, E. *From Bottleneck to Bundle: The Twelve-Year Geometric Genealogy of Attention, 2014–2026*. 2026.

### Geometric pillars

- Engels, J. et al. *Not All Language Model Features Are Linear*. NeurIPS 2024, arXiv:2405.14860.
- Karkada, D., Olah, C., Tegmark, M. et al. *Symmetry in language statistics shapes the geometry of model representations*. arXiv:2602.15029, February 2026.
- Xu, Y. *The Spectral Edge Thesis*. arXiv:2603.28964, March 2026.
- Xu, Y. *The Lifecycle of the Spectral Edge*. arXiv:2604.07380, April 2026.
- Fel, T. et al. *Into the Rabbit Hull*. arXiv:2510.08638, October 2025.
- Robinson, J., Dey, M., Sweet, T. *The structure of the token space for large language models*. arXiv:2410.08993, 2024.
- He, N. et al. *HELM: Hyperbolic Large Language Models via Mixture-of-Curvature Experts*. NeurIPS 2025, arXiv:2505.24722.

### Classical foundations

- Dirac, P. A. M. *The Quantum Theory of the Electron*. Proc. Roy. Soc. A 117, 1928.
- Kakutani, S. *A Generalization of Brouwer's Fixed Point Theorem*. Duke Math. J. 8, 1941.
- Atiyah, M., Singer, I. *The Index of Elliptic Operators I–V*. Ann. Math. 87, 1968.
- Bakry, D., Émery, M. *Diffusions hypercontractives*. Séminaire de Probabilités XIX, 1985.

---

*Compiled May 21, 2026. The silicon chronology follows the product-launch record. The geometric correspondences are drawn from the four unifying frameworks (CFC, DRH, RBH, Sell Silicon) and the algorithmic-genealogy companion (From Bottleneck to Bundle). The mapping between silicon feature and geometric face is the contribution of this document.*
