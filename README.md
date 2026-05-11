# FLCA: Four-Layer Cognitive Architecture for LLM Hallucination

**[English](README.md)** | [中文](README.zh-CN.md) | [日本語](README.ja.md)

**Eskil Yufeng XU** · Expoundlabs · eskil@expoundlabs.io

---

> *Between statistical description—which explains everything and prescribes nothing—and causal explanation—which prescribes too much and can currently justify too little—lies the space of normative intervention design.*

---

## What This Is

This repository contains two companion papers on LLM hallucination, developed through iterative adversarial peer review. They share a diagnostic framework but take distinct epistemological positions—by design.

| Paper | Position | Core question |
|-------|----------|---------------|
| **FLCA v3** | Causal-diagnostic | *Why* do LLMs hallucinate? |
| **FLCA Intervention v1** | Normative-prescriptive | *How* do we manage hallucination systematically? |

The two papers are not in competition. v3 provides theoretical depth and a bidirectional mapping to human cognition. The Intervention paper provides a methodologically stricter foundation: it derives its structure from two mathematical constraints rather than cognitive analogy, and defines validity at the level of intervention outcomes rather than descriptive accuracy.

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
│   ├── FLCA_paper_v3_EN.md            # English — causal diagnostic framework
│   ├── FLCA_paper_v3_CN.md            # 中文 — 因果诊断框架
│   ├── FLCA_paper_v3_JA.md            # 日本語 — 因果診断フレームワーク
│   ├── FLCA_intervention_v1_EN.md     # English — normative intervention map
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

## Citation

```bibtex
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
