# FLCA: Four-Layer Cognitive Architecture for LLM Hallucination

**[English](README.md)** | [中文](README.zh-CN.md) | [日本語](README.ja.md)

**Eskil Yufeng XU** · Expoundlabs · eskil@expoundlabs.io

---

> *Between statistical description—which explains everything and prescribes nothing—and causal explanation—which prescribes too much and can currently justify too little—lies the space of normative intervention design.*

---

## What This Is

This repository collects the FLCA work on LLM hallucination, developed through iterative adversarial peer review.

**Latest paper — NeoPaper I (Preprint v1.6).** *LLM Hallucination Is Not Random: Diagnosing Structural Failure and Managing Its Consequences* consolidates the diagnostic and the normative lines into a single manuscript: the four-layer architecture, the human-origin thesis, three falsifiable predictions, and the cost-sensitive hedging stack — now backed by four independent 2025–2026 evaluation studies (MIRROR, MEDLEY-BENCH, SaaS-Bench, MAST), each verified against its arXiv record. The companion **NeoPaper II** — *Intervening on Hallucination: Normative Design Rules and Empirical Grounding* — is in preparation.

| Paper | Position | Core question |
|-------|----------|---------------|
| **NeoPaper I (v1.6)** ⭐ *latest* | Diagnostic + hedging, consolidated | *Why* does hallucination happen where it does — and *how* do we manage it? |
| FLCA v3 | Causal-diagnostic (lineage) | *Why* do LLMs hallucinate? |
| FLCA Intervention v1 | Normative-prescriptive (lineage) | *How* do we manage hallucination systematically? |

NeoPaper I supersedes the v3 / Intervention v1 pair as the current statement of the framework; the two earlier papers are retained as the published lineage (see `CHANGELOG.md`). v3 provides theoretical depth and a bidirectional mapping to human cognition; the Intervention paper provides a methodologically stricter foundation, derived from two mathematical constraints rather than cognitive analogy and defining validity at the level of intervention outcomes rather than descriptive accuracy.

**How it was hardened.** The full path from v1.0 → v1.6 — round-by-round reviewer findings, three deeper structural fixes, and a line-by-line verification of every 2026 citation against its arXiv record — is documented in the review log (`papers/FLCA_NeoPaper_I_review_log.md`). For a paper that diagnoses *"AI confidently fabricates plausible-looking citations,"* verifying its own bibliography was a hard release precondition, not an afterthought.

---

## The Central Argument

LLM hallucination is **structurally irreducible** in calibrated generative systems—not an engineering defect, but a mathematical consequence (Kalai & Vempala, 2024). Any calibrated model must hallucinate on long-tail queries as a theorem.

This changes the question from *"how do we eliminate hallucination?"* to *"how do we manage its consequences, proportional to the cost of error in each domain?"*

The FLCA organises the intervention space into four non-redundant dimensions:

```
D4  Motivational Alignment    ← epistemic care gap, HITL
D3  Metacognitive Coverage    ← confidence calibration, guardrails
D2  Schema Generalisation     ← structural transfer, fine-tuning
D1  Physical Grounding        ← world-state anchoring, RAG
```

Each dimension addresses a class of failure modes the others cannot. Interventions that omit a dimension systematically leave a class of failures unaddressed.

---

## Repository Structure

```
FLCA/
│
├── README.md           ← English (this file)
├── README.zh-CN.md     ← 中文
├── README.ja.md        ← 日本語
│
├── papers/
│   ├── FLCA_NeoPaper_I_v16_EN.md      # ⭐ English — latest consolidated paper (v1.6)
│   ├── FLCA_NeoPaper_I_v16_EN.pdf     # English PDF
│   ├── FLCA_NeoPaper_I_v16_CN.pdf     # 中文 PDF
│   ├── FLCA_NeoPaper_I_review_log.md  # Review & revision log (v1.0→v1.6) + citation audit
│   ├── FLCA_NeoPaper_I_review_log.pdf # Review log (PDF)
│   │
│   ├── FLCA_paper_v3_EN.md            # English — causal diagnostic framework (lineage)
│   ├── FLCA_paper_v3_CN.md            # 中文 — 因果诊断框架
│   ├── FLCA_paper_v3_JA.md            # 日本語 — 因果診断フレームワーク
│   ├── FLCA_intervention_v1_EN.md     # English — normative intervention map (lineage)
│   ├── FLCA_intervention_v1_CN.md     # 中文 — 干预版论文
│   └── FLCA_intervention_v1_JA.md     # 日本語 — 介入版論文
│
└── CHANGELOG.md
```

---

## The Two Mathematical Foundations

The Intervention paper's structure derives from two results, not cognitive analogy:

**1. Kalai-Vempala Theorem (2024)**
Any calibrated language model must hallucinate on long-tail queries. This is a theorem about the structure of probability, not an empirical observation. Scaling does not fix it—it redistributes hallucination from common to rare queries without eliminating the category.

**2. Coherence Collapse**
Validators drawn from the same model class as generators share failure modes at distribution boundaries. Where hallucination is most likely to occur, same-class neural validators are most likely to approve incorrect outputs. Effective validation must therefore be *heterogeneous*: retrieval-based, rule-based, or human.

These two results jointly bound the solution space to four structurally distinct intervention classes, which the FLCA dimensions map onto directly.

---

## The Hedging Stack

| Level | Interventions | Target ε | Deploy for |
|-------|--------------|----------|-----------|
| H0 | Bare LLM | 15–50% | Low-stakes creative tasks |
| H1 | RAG | 1–5% | Enterprise Q&A |
| H2 | RAG + Guardrails | 0.5–2% | Customer-facing chat |
| H3 | H2 + Multi-agent validation | 0.1–0.5% | Financial / research |
| H4 | H3 + Human-in-the-loop | <0.1% | Medical, legal, autonomous agents |

**Key structural rules** derived from the mathematical constraints:
- Autonomous agents require H3 minimum (error accumulation: $1-(1-\varepsilon)^n$)
- Same-class neural validation is insufficient at distribution boundaries (Coherence Collapse)
- D4 motivational misalignment cannot be closed by RLHF alone—it is the mechanism that creates the gap
- Probabilistic systems cannot satisfy deterministic requirements; domain restriction or HITL is required, not tighter distributions

---

## Epistemological Status

The FLCA makes a **normative** claim, not a causal one:

> Interventions designed *as if* these four structural conditions hold outperform interventions that ignore them—regardless of whether the structure is causally real inside LLMs.

This reframing guards against **narrative closure**: the risk of filling evidential gaps with coherent stories. Pearl's ladder of causation establishes why a structural framework is nonetheless logically required for intervention design, even without causal truth: Level-2 (intervention) queries cannot be derived from Level-1 (observational) statistics alone, regardless of dataset size.

The framework's validity rests on four falsifiable predictions about *intervention outcomes*—not about cognitive architecture. If those predictions fail, the framework should be discarded.

---

## Falsifiable Predictions

Four predictions testable without mechanistic interpretability:

1. **D1–D2 non-redundancy:** RAG alone fails on structurally novel queries where fine-tuning (D2) succeeds, and vice versa.
2. **D3 coherence collapse:** Same-class neural validators show disproportionate degradation on OOD queries versus heterogeneous validators matched on in-distribution performance.
3. **D4 reward corruption:** HITL-augmented systems maintain truth-tracking under miscalibrated reward; RLHF-only systems do not.
4. **Dimension omission costs:** An $n$-dimensional configuration significantly outperforms the best $(n-1)$-dimensional configuration, for $n \in \{2, 3, 4\}$.

---

## Peer Review Invitation

This work is being circulated for informal peer review prior to arXiv submission. We are particularly interested in feedback from researchers working on:

- **Calibration theory and long-tail failure** — especially responses to the use of the Kalai-Vempala theorem as a first-order constraint
- **Cognitive architectures for agents** — especially CoALA authors on the L1/D1 collapse argument
- **Causal representation learning** — especially on the use of Pearl's ladder to justify normative frameworks
- **Empirical hallucination evaluation** — especially on operationalisation of the four predictions

To comment or discuss: **eskil@expoundlabs.io**

Issues and pull requests are welcome.

---

## Companion Papers

| | v3 (Causal) | Intervention v1 (Normative) |
|--|-------------|----------------------------|
| **Strongest contribution** | Human-origin thesis; bidirectional human-AI mapping | Two mathematical constraints; derived hedging stack |
| **Weakest link** | Predictions underspecified vs. pure statistics | Predictions untested |
| **Target venue** | Cognitive science / AI foundations | ML systems / NLP deployment |
| **Epistemological stance** | Descriptive hypothesis | Normative tool |

---

## Key References

NeoPaper I rests on a set of theoretical anchors and is corroborated by recent empirical studies. The full bibliography lives in the paper itself (`papers/FLCA_NeoPaper_I_v16_EN.md`); the load-bearing entries are listed here.

**Theoretical anchors**

- Kalai, A. T. & Vempala, S. S. (2024). *Calibrated language models must hallucinate.* ACM STOC, 160–170. — proves hallucination is irreducible; grounds the shift from *eliminate* to *manage*.
- Pearl, J. (2000). *Causality.* Cambridge UP; Pearl, J. & Mackenzie, D. (2018). *The Book of Why.* Basic Books. — causal hierarchy proving L1/L2/L3 are functionally irreducible.
- Friston, K. (2010). *The free-energy principle.* Nature Reviews Neuroscience, 11(2):127–138. — framework for the shallow-vs-grounded L1 distinction.
- Hume, D. (1739). *A Treatise of Human Nature.* — is/ought basis for L4 irreducibility (used analogically).
- Bartlett, F. C. (1932). *Remembering.* Cambridge UP; Schacter, D. L. & Slotnick, S. D. (2004). *The cognitive neuroscience of memory distortion.* Neuron, 44(1):149–160. — memory reconstruction as the human analogue of the floating schema (replaces the earlier McAdams 1993 mis-citation).
- Kahneman, D. (2011). *Thinking, Fast and Slow.* FSG; Kruglanski, A. W. (1990). *Lay epistemic theory.* — why RLHF cannot close the epistemic care gap.
- Schölkopf, B., et al. (2021). *Toward causal representation learning.* Proc. IEEE, 109(5):612–634. — C2 ≫ C1 evidence.
- Guo, C., et al. (2017). *On calibration of modern neural networks.* ICML. — ECE as the L3 diagnostic.

**Recent empirical corroboration** (each verified against its arXiv record — see the review log)

- **MIRROR** (2026), *A Hierarchical Benchmark for Metacognitive Calibration in Large Language Models*, arXiv:2604.19809 — universal compositional metacognition failure across 16 models (L3 absence).
- **MEDLEY-BENCH** — Abtahi, F., Karbalaie, A., Illueca-Fernandez, E. & Seoane, F. (2026), *Scale Buys Evaluation but Not Control in AI Metacognition*, arXiv:2604.16009 — evaluation improves with scale, control does not (L3 deficit is structural).
- **SaaS-Bench** — Shi, K., Li, Z., Ma, T., et al. (2026), *Can Computer-Use Agents Leverage Real-World SaaS to Solve Professional Workflows?*, arXiv:2605.15777 — error cascades in real deployments (Limit 3).
- **MAST** — Cemri, M., Pan, M. Z., Yang, S., et al. (2025), *Why do multi-agent LLM systems fail?*, arXiv:2503.13657 — 14 failure modes across 1,600+ traces from seven frameworks, re-read under four structural root causes.

> **Note on citation integrity.** A web-verified audit found that several 2026 citations had real arXiv IDs and matching data but systematically wrong author names / titles — a live specimen of the very failure mode the paper diagnoses (real source + fabricated bibliographic detail). v1.6 corrects each entry and states in §11 that all four empirical studies were verified against their arXiv records, turning a potential embarrassment into a credibility argument.

---

## Citation

```bibtex
@article{xu2026flca_neopaper1,
  title   = {LLM Hallucination Is Not Random: Diagnosing Structural
             Failure and Managing Its Consequences},
  author  = {XU, Eskil Yufeng},
  year    = {2026},
  note    = {FLCA NeoPaper I. Preprint v1.6. Expoundlabs.}
}

@article{xu2026flca_v3,
  title   = {A Four-Layer Cognitive Architecture for Diagnosing and
             Hedging Structural Hallucination in Large Language Models},
  author  = {XU, Eskil Yufeng},
  year    = {2026},
  note    = {Preprint v3. Expoundlabs.}
}

@article{xu2026flca_intervention,
  title   = {Intervening on Hallucination: A Normative Design Framework
             for Large Language Model Deployment},
  author  = {XU, Eskil Yufeng},
  year    = {2026},
  note    = {Preprint v1. Expoundlabs.}
}
```

---

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — Free to share and adapt with attribution.
