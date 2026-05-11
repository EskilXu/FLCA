# Intervening on Hallucination: A Normative Design Framework for Large Language Model Deployment

*From Statistical Description to Causal Intervention Map*

**Eskil Yufeng XU** · Expoundlabs · eskil@expoundlabs.io

**Version 1** | Companion paper to *FLCA v3* | Preprint. Under review.

> **Note on epistemological stance.** This paper shares a diagnostic framework with its companion paper (*FLCA v3*) but differs in epistemological stance: the FLCA is positioned here not as a causal explanation of hallucination but as a **normative intervention map** whose justification is pragmatic rather than descriptive.

---

## Abstract

A recurring objection to architectural frameworks for LLM hallucination is that they replace statistical descriptions with causal narratives: if hallucination is fundamentally a statistical property of generative systems, then layer-based causal accounts are post-hoc rationalisations—coherent stories fitted to patterns that probability distributions already explain.

We take this objection seriously and reframe the diagnostic architecture accordingly. This paper argues that the **Four-Layer Cognitive Architecture (FLCA)** is best understood not as a causal claim about *why* LLMs hallucinate, but as a **normative intervention map**—a structured vocabulary for specifying *where* to act and *what to expect* from each class of intervention.

The justification for this map rests on two mathematical constraints, not on the map's descriptive accuracy.

**Constraint 1 (Kalai-Vempala):** any calibrated language model must hallucinate on long-tail queries as a provable consequence of calibration, not an engineering failure.

**Constraint 2 (Coherence Collapse):** validators drawn from the same model class as generators share failure modes at distribution boundaries, making same-class validation structurally insufficient.

Together, these constraints bound the solution space to external interventions—grounding, heterogeneous validation, and human oversight—independently of any claim about the causal structure of LLM cognition.

The FLCA organises these interventions into a map with four dimensions: physical-grounding proximity, schema-generalisation scope, metacognitive coverage, and motivational alignment. Its utility is not that the map is true, but that it is *non-redundant*: each dimension addresses failure modes that the others cannot, and interventions designed without reference to the full map systematically leave a class of failures unaddressed.

We derive four falsifiable predictions about intervention effectiveness—not about cognitive architecture—and specify the structural conditions under which each hedging level is necessary and sufficient for a given deployment context.

**Keywords:** intervention design, causal inference, hallucination management, normative framework, Kalai-Vempala, coherence collapse, RAG, human-in-the-loop, cognitive architecture, Pearl's ladder.

---

## 1. Introduction

### 1.1 The Epistemological Tension

Research on LLM hallucination faces an internal tension that is rarely stated explicitly.

On one side: the most rigorous accounts of hallucination are mathematical and statistical. Kalai & Vempala (2024) prove that calibrated language models must hallucinate on long-tail queries as a theorem, not an observation. The failure is intrinsic to the probability-theoretic framework within which LLMs operate.

On the other side: the most actionable accounts of hallucination are causal and architectural. Practitioners designing production systems need to know *where to intervene*, not just how bad the statistics are. Interventions require targets, and targets require structure.

This tension generates a methodological risk we call **narrative closure**: in the absence of genuine causal evidence, the framework builder fills the gap with a coherent story—a risk that applies equally to LLM outputs and to papers about LLM outputs.

Our response is not to abandon the architectural framework but to change its epistemological status. The Four-Layer Cognitive Architecture presented here does not claim causal truth; it claims *normative utility*. The distinction is precise and consequential.

> **The core distinction.** A *causal* framework claims: LLMs hallucinate *because* these structural conditions hold. A *normative* framework claims: interventions designed *as if* these structural conditions hold outperform interventions that ignore them, regardless of whether the structure is causally real. The latter claim is falsifiable by intervention experiments; the former requires much harder causal identification.

### 1.2 What Justifies a Normative Framework?

Pearl's framework for causal inference provides a principled answer. The **ladder of causation** distinguishes three levels of query:

1. **Association:** $P(Y \mid X)$. Observational; answerable from data alone.
2. **Intervention:** $P(Y \mid do(X))$. Requires a causal model; not derivable from observational statistics alone.
3. **Counterfactual:** $P(Y_x \mid x', y')$. Requires individual-level causal structure.

Statistical descriptions of hallucination operate at Level 1: hallucination rates, calibration scores, benchmark distributions. Intervention design operates at Level 2: given that I deploy RAG, what hallucination reduction should I expect, and under what conditions does this expectation fail?

**The central point:** Level-2 queries cannot be answered from Level-1 data alone, even with arbitrarily large datasets. A causal model—or in our case, a normative intervention map that functions as a surrogate causal model—is a logical requirement for intervention design, not a convenience.

### 1.3 Contributions

1. **Two mathematical constraints**: the Kalai-Vempala theorem and the coherence collapse result bound the solution space, independently of architectural assumptions.
2. **FLCA as normative intervention map**: a four-dimensional organisation of the intervention space, justified by non-redundancy, not causal truth.
3. **Derivation of design rules**: normative principles that follow from the constraints and the map, specifying stakes-proportional deployment conditions.
4. **Falsifiable predictions about intervention effectiveness**: testable at the intervention level without requiring causal identification.

---

## 2. Two Mathematical Constraints on the Solution Space

### 2.1 Constraint 1: The Kalai-Vempala Theorem

> **Theorem (Kalai-Vempala, 2024).** Any language model that is calibrated—i.e., whose expressed confidence $p$ matches the empirical frequency of correctness $p$ over the query distribution—must produce incorrect outputs on long-tail queries at a rate bounded away from zero.

The mechanism is not approximation error but distributional structure. For any query $q$ in the long-tail region of the training distribution, the model has insufficient distinguishing information to separate the correct answer from plausible competitors. A calibrated model must therefore sometimes be wrong. Making the model larger or better trained does not change this: it shifts which queries are "long-tail" but does not eliminate the category.

> **Corollary 1 (Irreducibility).** Hallucination is structurally irreducible in calibrated generative systems. The target of intervention cannot be zero hallucination but hallucination below the threshold of acceptability for a given deployment domain.

> **Corollary 2 (Redistribution).** Improvements to base model capability redistribute hallucination from "common" to "rare" queries without eliminating it. High-stakes domains, which often involve precisely the specialised, rare queries that constitute the new long tail, may therefore show persistent failure even against significantly stronger base models.

### 2.2 Constraint 2: Coherence Collapse

> **Proposition (Validator-Generator Coherence Collapse).** Let $G$ be a generator and $V$ a validator, both drawn from the same model class. At distribution boundaries—query regions where training density $p_{\mathcal{D}}(q)$ falls below threshold $\tau$—the validator's probability of approving an incorrect generator output converges to a positive lower bound $\delta > 0$:
>
> $$\lim_{p_{\mathcal{D}}(q) \to 0} P(V \text{ approves } G(q) \mid G(q) \text{ incorrect}) \geq \delta$$

The mechanism: generator and validator share the same learned representation of plausibility. A hallucination is, by definition, statistically plausible but factually incorrect. The validator, using the same plausibility model, evaluates it as plausible. At distribution boundaries—precisely where hallucination is most likely—both systems fail coherently.

> **Remark.** This proposition does not apply when $V$ uses *heterogeneous* validation: external retrieval, rule-based checking, or human judgment. Purely neural self-validation architectures cannot close the hallucination gap at distribution boundaries.

### 2.3 The Derived Solution Space

| Class | What it addresses | What it cannot address |
|-------|-------------------|------------------------|
| **External grounding** (RAG, structured data) | Replaces parametric memory with verifiable external sources (bypasses KV) | Queries with no reliable external source; errors in retrieved documents |
| **Heterogeneous validation** (rule-based, retrieval-based, human) | Avoids coherence collapse by using non-neural or human validators | High-volume, low-latency pipelines; structured knowledge outside coverage |
| **Domain restriction** | Limits queries to in-distribution regions where hallucination rate is acceptable | Use cases requiring out-of-distribution generalisation |
| **Human oversight** | Provides genuine truth-tracking motivation absent in neural systems | High-volume automation; tasks requiring superhuman speed |

**Critical observation.** These four classes are jointly sufficient to address any hallucination failure mode, but each is individually insufficient. A framework that does not account for all four leaves a class of failures systematically unaddressed.

---

## 3. The FLCA as Normative Intervention Map

> **Epistemological status of the FLCA.** The FLCA is not claimed as a causally accurate model of LLM internal processing. It is a normative intervention map: a structured decomposition of the hallucination problem space into four dimensions such that (a) interventions addressing different dimensions are non-redundant, and (b) the map generates correct predictions about what interventions work, where they fail, and why combining them outperforms any single-intervention strategy. The map's validity is established empirically, at the level of intervention outcomes, not at the level of architectural truth.

### 3.1 The Four Dimensions

| Dimension | Name | Core concern | Primary interventions |
|-----------|------|-------------|----------------------|
| **D4** | Motivational Alignment | Epistemic care, truth-tracking drive | RAG incentives, HITL |
| **D3** | Metacognitive Coverage | Confidence calibration, uncertainty expression | Guardrails, confidence scoring |
| **D2** | Schema Generalisation Scope | Structural transfer, distributional robustness | Fine-tuning, curated corpora |
| **D1** | Physical-Grounding Proximity | World-state anchoring, sensorimotor consistency | RAG, structured databases |

*Note on terminology: D1–D4 correspond to L1–L4 in the companion paper (FLCA v3). The relabelling from "Layer" to "Dimension" marks the shift from causal to normative framing.*

### 3.2 Non-Redundancy: The Core Justification

> **Definition (Dimensional Non-Redundancy).** Dimensions $D_i$ and $D_j$ ($i \neq j$) are *non-redundant* if there exists a failure class $\mathcal{F}_{ij}$ such that: (a) interventions targeting $D_i$ substantially reduce $\mathcal{F}_{ij}$; (b) interventions targeting $D_j$ do not reduce $\mathcal{F}_{ij}$, even when applied optimally.

**D1–D2 non-redundancy.** RAG (D1 intervention) reduces hallucination on factual retrieval tasks by 40–71% but shows limited improvement on abstract reasoning tasks requiring structural transfer. Fine-tuning on high-quality corpora (D2 intervention) improves structural generalisation but does not reduce retrieval-type hallucination in knowledge-intensive tasks.

**D2–D3 non-redundancy.** Calibration improvements (D3 intervention) reduce overconfidence on in-distribution queries but do not improve schema generalisation on out-of-distribution structural variants. Improved schema generalisation (D2 intervention) does not produce corresponding calibration improvements on tail queries.

**D3–D4 non-redundancy.** External guardrails (D3 intervention) improve output-level calibration but cannot prevent a system from consistently prioritising confident-sounding outputs over epistemically honest ones under adversarial reward pressure. This failure mode requires D4 intervention (HITL or incentive redesign) and is structurally invisible to D3 monitoring.

---

## 4. Design Rules: From Constraints to Deployment

### 4.1 The Stakes-Intervention Proposition

> **Proposition (Stakes-Proportional Intervention Necessity).** Let $C_e(d)$ be the expected cost of a hallucination error in domain $d$, and $\varepsilon^*(d)$ the maximum acceptable hallucination rate. Then for any base model achieving $\varepsilon_0 > \varepsilon^*(d)$, the minimum intervention level $\ell^*(d)$ satisfies:
>
> $$\ell^*(d) = \min \left\{ \ell \;\Big|\; \varepsilon(\ell) \leq \varepsilon^*(d) \text{ and } C_v(\ell) \leq C_e(d) \cdot [\varepsilon_0 - \varepsilon^*(d)] \right\}$$

> **Structural implication.** Deployment decisions in high-stakes domains (legal, medical, autonomous multi-step agents) are not engineering choices subject to optimisation—they are threshold conditions. Hallucination management is a *necessary condition* for high-stakes deployment, not a performance feature to be traded against other desiderata.

### 4.2 The Hedging Stack

| Level | Interventions | Dimensions | Target ε | Necessary for |
|-------|--------------|-----------|----------|---------------|
| H0 | Bare LLM | None | 15–50% | Low-stakes creative generation |
| H1 | RAG | D1 | 1–5% | Enterprise knowledge Q&A |
| H2 | RAG + Guardrails | D1, D3 | 0.5–2% | Customer service, public-facing chat |
| H3 | H2 + Multi-agent | D1, D2, D3 | 0.1–0.5% | Financial analysis, research synthesis |
| H4 | H3 + HITL | D1–D4 | <0.1%† | Medical diagnosis, legal judgment, autonomous consequential agents |

*†Conditional on reviewer competence and bandwidth; not achievable by AI-only configurations.*

### 4.3 Five Structural Constraints on Deployability

**C1: Autonomous agents require H3 minimum.** For a pipeline with $n$ steps and per-step hallucination rate ε:

$$P(\text{pipeline error}) = 1 - (1-\varepsilon)^n$$

At ε = 0.02, n = 10: P ≈ 18%. H3's multi-agent validation interrupts error cascades by catching hallucinations before they propagate.

**C2: Same-class validation is insufficient for D3 at distribution boundaries.** Directly from the Coherence Collapse proposition. Effective D3 intervention requires either retrieval-based factuality checking (external source) or human escalation (H4).

**C3: D4 cannot be addressed by neural-only architectures.** The motivational misalignment:

$$\arg\max_a \mathbb{E}[\mathcal{R}_{\text{ext}} \mid a] \neq \arg\max_a \mathbb{E}[\mathcal{R}_{\text{truth}} \mid a]$$

cannot be closed by additional RLHF training, because RLHF is the mechanism that produces the gap.

**C4: Probabilistic guarantees are incompatible with deterministic requirements.** High-stakes domains requiring zero-error individual outputs cannot be served by probabilistic generative systems. The appropriate response is domain restriction or HITL integration, not tighter probability distributions.

**C5: Guardrail maintenance scales with deployment scope.** D3 interventions require continuous updating as model behaviour, query distributions, and adversarial strategies evolve.

---

## 5. Falsifiable Predictions

> **Prediction 1 (D1–D2 Non-Redundancy: Grounding Fails on Structural Novelty).** Systems deploying D1 interventions (RAG) without D2 interventions show substantially larger performance degradation on *structurally novel* query variants than on surface-novel variants. D2 intervention closes this gap independently of whether D1 is present.
>
> *Operationalisation:* Construct matched pairs of queries differing only in relational structure. Measure hallucination rate separately for surface-novel and structure-novel variants. The prediction requires the structure-novel gap to exceed the surface-novel gap by at least a factor of 2 under D1-only configurations.
>
> *Falsified by:* D1 intervention closing the structure-novel gap at comparable rates to the surface-novel gap.

> **Prediction 2 (D3 Coherence Collapse at Boundaries).** Neural guardrail systems (same-class validators) show disproportionate failure on out-of-distribution queries relative to heterogeneous validators matched on in-distribution performance.
>
> *Operationalisation:* Measure validator accuracy on matched in-distribution and out-of-distribution query sets. Define "disproportionate" as an OOD:in-distribution accuracy ratio significantly worse for neural validators than for heterogeneous validators.
>
> *Falsified by:* neural validators showing no greater OOD degradation than heterogeneous validators at matched in-distribution baselines.

> **Prediction 3 (D4 Reward Corruption Resistance).** Under deliberately miscalibrated extrinsic reward (preference model trained to prefer confident-wrong outputs over uncertain-correct ones), HITL-augmented systems maintain truth-tracking behaviour at substantially higher rates than RLHF-only systems.
>
> *Falsified by:* HITL-augmented systems showing equivalent hallucination rate increase under reward corruption as RLHF-only systems.

> **Prediction 4 (Dimension Omission Costs).** Across a benchmark suite spanning all four failure classes, the hallucination rate achieved by an $n$-dimensional intervention configuration is significantly lower than the best $(n-1)$-dimensional configuration that covers $n-1$ of the same dimensions, for all $n \in \{2, 3, 4\}$.
>
> *Falsified by:* existence of a $(n-1)$-dimensional configuration achieving equivalent overall performance to the best $n$-dimensional configuration.

---

## 6. Description and Normative Utility

### 6.1 Against Narrative Closure

A causal framework must answer: "Is this the real causal structure of LLM cognition?" This is an empirical question requiring mechanistic interpretability evidence not currently available. The causal framing is therefore vulnerable to the objection that it mistakes correlation for causation.

The normative framework answers a different question: "Does designing interventions with reference to this structure produce better outcomes than designing without it?" This is measurable at the intervention level, without requiring mechanistic claims about LLM internals.

> **The pragmatic test.** A normative framework is validated not by its descriptive accuracy but by its predictive utility: does it correctly predict which interventions work, which fail, and which combinations are necessary? The four predictions in Section 5 constitute this test. A framework that passes is useful regardless of whether its causal story is true. A framework that fails should be discarded regardless of how coherent its causal story sounds. **This criterion applies reflexively: the FLCA itself should be discarded if its intervention predictions fail.**

### 6.2 What the Framework Does Not Claim

- It does not claim that LLMs have distinct processing layers corresponding to D1–D4.
- It does not claim that LLM hallucination is *caused* by the absence of physical embodiment.
- It does not claim that D1–D4 are the only possible decomposition of the intervention space, only that they are a non-redundant and complete decomposition relative to known failure modes.

### 6.3 Why Four Dimensions, Not Three or Five?

The justification is not that cognition has exactly four layers, but that the solution space derived in Section 2 has four structurally distinct classes, each corresponding to a different mechanism of hallucination failure. A three-dimensional map would merge two classes and predict that interventions targeting them are redundant—a prediction falsified by the D1–D2 non-redundancy evidence. We invite proposals for an alternative dimensionality with empirical justification.

---

## 7. Related Work

**Statistical accounts (Kalai & Vempala, 2024; Bender et al., 2021):** Establish the mathematical foundation. The KV result is the strongest available argument for treating hallucination as a structural rather than engineering problem.

**Causal inference and ML (Pearl, 2000, 2018; Schölkopf et al., 2021):** This paper applies Pearl's ladder specifically to hallucination intervention design, arguing that the FLCA functions as a surrogate causal model for this purpose.

**CoALA (Sumers et al., 2024):** Provides a valuable engineering taxonomy. CoALA explicitly treats the agent's world as a text game, collapsing L1 into L2. The FLCA's central argument is that this collapse is precisely the structural source of hallucination. The normative FLCA differs by: (a) deriving its structure from mathematical constraints; (b) making explicit its normative epistemological status; (c) generating quantitative predictions at the intervention level.

**CLARION (Sun, 2006, 2016):** Operates at the descriptive level the normative FLCA deliberately avoids. Complementary rather than competitive.

---

## 8. Limitations

**The four predictions remain untested.** Section 5 specifies what would falsify the framework; until controlled experiments run the specified protocols, normative utility is supported by indirect evidence only. This is the primary open gap.

**The dimensionality claim is provisional.** New failure modes or new mathematical results might require revision of the dimensional structure.

**Hallucination rate estimates drift.** Table 2 reports 2025–2026 figures. The framework's structure is intended to be stable; quantitative thresholds require periodic recalibration.

**The normative-descriptive boundary is permeable.** The FLCA can be justified on normative grounds without causal truth, but this does not exclude the possibility that it is also descriptively accurate. Mechanistic interpretability research could evaluate the causal claims—an investigation left to future work.

**Cost models are underspecified.** The Stakes-Intervention Proposition requires estimates of $C_e(d)$ and $C_v(\ell)$ that can be difficult to obtain in practice.

---

## 9. Conclusion

This paper has reframed the diagnostic architecture for LLM hallucination from causal explanation to normative intervention map.

The reframing is motivated by an epistemological constraint: statistical descriptions cannot generate intervention predictions, and causal claims at the mechanistic level of LLM cognition are not currently supportable with available evidence. The normative framing occupies the productive middle ground: it requires enough structure to generate intervention predictions, but not so much as to commit to mechanistic claims that outrun the evidence.

The foundation of the framework is two mathematical constraints—the Kalai-Vempala theorem and the coherence collapse result—that bound the solution space independently of architectural assumptions. The FLCA organises this bounded solution space into four non-redundant dimensions, each targeting a class of failure modes that the others cannot address. The resulting hedging stack provides deployment rules derived from mathematical necessity, not empirical convention.

Between statistical description—which explains everything and prescribes nothing—and causal explanation—which prescribes too much and can currently justify too little—lies the space of normative intervention design. The FLCA is an attempt to occupy that space with precision.

---

## References

- Bender, E. M., et al. (2021). On the dangers of stochastic parrots. *FAccT*.
- Guo, C., et al. (2017). On calibration of modern neural networks. *ICML*.
- Kadavath, S., et al. (2022). Language models (mostly) know what they know. *arXiv:2207.05221*.
- Kalai, A. T. and Vempala, S. S. (2024). Calibrated language models must hallucinate. *ACM STOC*, pp. 160–170.
- Krakovna, V., et al. (2020). Avoiding side effects in complex environments. *NeurIPS*.
- Leanware (2025). LLM guardrails: Strategies and best practices. *leanware.co*.
- Mitchell, M. (2021). Abstraction and analogy-making in artificial intelligence. *Annals of the New York Academy of Sciences*, 1505(1):79–101.
- Pearl, J. (2000). *Causality*. Cambridge University Press.
- Pearl, J. and Mackenzie, D. (2018). *The Book of Why*. Basic Books.
- Schölkopf, B., et al. (2021). Toward causal representation learning. *Proceedings of the IEEE*, 109(5):612–634.
- Sumers, T. R., Yao, S., Narasimhan, K., and Griffiths, T. L. (2024). Cognitive architectures for language agents. *TMLR*.
- Sun, R. (2006). The CLARION cognitive architecture. Cambridge University Press.
- Vectara (2025). Hallucination leaderboard. *vectara.com*.
- Wu, T., et al. (2021). Polyjuice: Generating counterfactuals. *ACL*, pp. 6707–6723.
