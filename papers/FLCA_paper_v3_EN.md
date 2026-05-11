# A Four-Layer Cognitive Architecture for Diagnosing and Hedging Structural Hallucination in Large Language Models

*From Truth-Seeking Utopia to Systematic Hallucination Management*

**Eskil Yufeng XU** · Expoundlabs · eskil@expoundlabs.io

**Version

---

## Abstract

Large language models (LLMs) produce factually incorrect outputs at rates that preclude deployment in high-stakes domains without mitigation. We argue that understanding why requires a unified account of the structural origins of hallucination, and that building effective mitigations requires treating this structure as a design constraint rather than an engineering defect.

This paper makes three contributions.

**First**, we propose the **Four-Layer Cognitive Architecture (FLCA)**—comprising **(L1)** Embodiment and World Models, **(L2)** Abstraction and Reasoning, **(L3)** Metacognition and Self-Narrative, and **(L4)** Motivation and Meaning—as a unified diagnostic framework for hallucination, grounded in a formal generative dependency structure.

**Second**, we introduce the **human-origin thesis**: LLM hallucination is not a novel computational failure but a distillation of human cognitive biases—fear-driven confabulation, premature cognitive closure, narrative coherence demands—that are encoded into training distributions and RLHF incentive structures. The ancient human tension between the desire for truth and the fear of admitting ignorance is architecturally reproduced in systems trained to prefer confident-sounding outputs.

**Third**, and most practically, we reframe the framework's normative goal from the utopian pursuit of machine truth-seeking to the actionable agenda of **systematic hallucination hedging**: a cost-sensitive, layered approach that accepts structural hallucination as irreducible while managing its consequences through retrieval grounding, metacognitive scaffolding, multi-agent verification, and human-in-the-loop escalation calibrated to decision stakes.

We derive three falsifiable predictions, address major counterexamples, and specify the structural limits of purely engineering-based mitigations.

**Keywords:** hallucination hedging, cognitive architecture, embodied cognition, metacognition, human cognitive bias, RAG, guardrails, CLARION, symbol grounding, cost-sensitive AI deployment.

---

## 1. Introduction

### 1.1 The Gap Between Capability and Reliability

Across the broadest benchmark suites, frontier LLMs in 2025–2026 achieve hallucination rates between 15% and 52% on general tasks. On structured grounding tasks with retrieval augmentation, the best systems reach 0.7–3%. In high-stakes domains, the picture is worse: hallucination rates of 58–88% in legal queries and up to 64% in medical case summaries without mitigation.

These figures reveal a fundamental deployment gap:

| Domain | Required | Current best | Gap |
|--------|----------|--------------|-----|
| Content generation / chat | ~5% | 3–5% (RAG) | Borderline viable |
| Enterprise knowledge Q&A | ~1% | 1–3% | Marginal |
| Legal / financial advice | <0.1% | 5–20% | **Unacceptable** |
| Medical decision support | <0.1% | 10–64% | **Unacceptable** |
| Autonomous multi-step agents | ≈0% | cumulative >18%† | **Structural** |

*†Error accumulation in a 10-step pipeline at 2% per-step error: 1−(0.98)^10 ≈ 18%.*

### 1.2 Two Wrong Framings and One Right One

**Framing 1: Hallucination as a bug.**
This treats hallucination as an engineering defect correctable by better training, more data, or larger models. It is inadequate because, as Kalai & Vempala (2024) prove, any calibrated language model must hallucinate on long-tail queries as a mathematical necessity, not an engineering failure.

**Framing 2: Hallucination as the pursuit of machine truth-seeking.**
This frames the solution as instilling genuine truth-seeking drives in AI systems—an appealing but unrealisable goal in the near term. A system without genuine intrinsic motivation cannot "care" about accuracy in the sense required; this is not a technical limitation but an architectural one with no current engineering solution.

**The productive framing: Systematic hallucination hedging.**
Accepting that hallucination is structurally irreducible in current architectures, the actionable question becomes: *how do we manage its consequences systematically, stratified by the cost of error in each application domain?*

### 1.3 Contributions

1. **FLCA as diagnostic framework**: a four-layer architecture with a formally operationalised generative dependency structure and three falsifiable predictions.
2. **The human-origin thesis**: LLM hallucination is a distillation of human cognitive biases, not a novel computational pathology.
3. **Systematic hallucination hedging framework**: an empirically grounded, cost-sensitive design framework for production deployment, specifying the structural limits of engineering mitigations.

---

## 2. From Truth-Seeking to Hallucination Hedging: A Necessary Reframing

### 2.1 Why Truth-Seeking is Utopian

Genuine truth-seeking requires Layer 4 intrinsic drives: an internal orientation toward accuracy that persists in the absence of external rewards and that generates active discomfort when outputs are known to be unreliable. This is not achievable through RLHF alone, because RLHF is an extrinsic reward mechanism subject to optimisation pressure that diverges from intended goals under capable optimisers (Goodhart's Law).

More precisely, let $\mathcal{R}_{\text{ext}}$ denote the extrinsic RLHF reward and $\mathcal{R}_{\text{truth}}$ an ideal truth-tracking reward. An **epistemic care gap** exists whenever:

$$\arg\max_a \mathbb{E}[\mathcal{R}_{\text{ext}} \mid a] \neq \arg\max_a \mathbb{E}[\mathcal{R}_{\text{truth}} \mid a]$$

for a non-negligible set of queries. Human raters systematically prefer confident-sounding responses to uncertain but accurate ones (Kahneman, 2011). RLHF trained on human preferences thus encodes this preference, creating a structural incentive for hallucination-over-abstention.

> **Epistemic reorientation.** Truth-seeking is the appropriate *direction*—it tells us why hallucination matters and why hedging is worth doing. Hallucination hedging is the appropriate *method*—it operates on the recognition that the direction is not fully reachable with current architectures, and builds systematic risk management around that gap. The two are not competing framings but different levels of the same problem: motivation versus method.

### 2.2 The Analogy to Financial Risk Management

Financial markets cannot eliminate volatility; option pricing, hedging portfolios, and risk management frameworks are designed to manage volatility's consequences, not to abolish it. The goal is not zero risk but *risk commensurate with reward and stakes*.

Hallucination in LLMs is analogous to market volatility: it is a structural property of probabilistic generative systems, mathematically irreducible in current architectures (Kalai & Vempala, 2024), but manageable through layered interventions calibrated to the cost of error in each domain.

---

## 3. The Human Origin of Machine Hallucination

### 3.1 A Thesis

> **Hypothesis (Human-Origin Thesis).** LLM hallucination is not a novel computational pathology but a systematic distillation of human cognitive biases into training distributions and incentive structures. The psychological mechanisms that produce human confabulation—fear-driven closure, narrative coherence pressure, social performance incentives—are structurally reproduced in the LLM training process, making the resulting systems inherit human-like patterns of confident error.

### 3.2 Human Confabulation: Psychological Mechanisms

**Fear-driven confabulation.** Admitting ignorance carries psychological and social costs. Evolutionary pressures favour appearing authoritative: in ancestral environments, uncertain leadership was immediately replaceable. The result is a systematic bias toward confident outputs even when evidence is thin—precisely the pattern that defines LLM hallucination.

**Premature cognitive closure.** Kruglanski (1990) documents the "need for cognitive closure": under time pressure, cognitive load, or anxiety, humans accept the first plausible answer and stop processing. Rapid-fire social media culture has amplified this tendency in the training data that LLMs ingest.

**Narrative coherence pressure.** The brain actively maintains a coherent self-narrative and a coherent account of the world (McAdams, 1993). When evidence is incomplete, the narrative system fills gaps with plausible interpolations. LLMs, trained on the output of this process, learn to fill gaps the same way.

**Social performance incentives.** Human writing is systematically skewed toward confident, fluent, authoritative presentation—because such writing is more likely to be published, cited, praised, and preserved.

### 3.3 The Encoding Pathway

**Step 1: Corpus bias.** The pre-training corpus encodes the statistical regularities of human-authored text, including its systematic confidence biases. A model trained on this corpus learns that fluent, confident outputs co-occur with high-quality text—a spurious correlation that persists at inference time.

**Step 2: RLHF amplification.** Human raters, when evaluating LLM outputs, systematically prefer confident responses to hedged ones (Kahneman, 2011). RLHF training on these preferences amplifies the pre-training bias.

> **The deepest irony.** The ancient human tension—between the desire to know the truth and the fear of admitting ignorance—is precisely reproduced in the architectural tension of LLMs: between the goal of accurate outputs (what we want) and the incentive structure of RLHF training (what the system is rewarded for). We built machines that hallucinate in human-like ways because we trained them on human-like hallucinations.

---

## 4. The Four-Layer Cognitive Architecture

| Layer | Name | Core Capacities |
|-------|------|-----------------|
| **L4** | Motivation & Meaning | Intrinsic drives, meaning, temporal identity |
| **L3** | Metacognition & Self-Narrative | Calibration, belief monitoring, self-model |
| **L2** | Abstraction & Reasoning | Schema formation, causal inference, analogical transfer |
| **L1** | Embodiment & World Models | Sensorimotor grounding, physical causality, predictive coding |

*↑ Generative dependency (upward): stable instantiation of layer k requires functioning layer k−1.*
*↓ Modulation (downward): higher layers regulate, but cannot substitute for, lower layers.*

### 4.1 Layer 1: Embodiment and World Models

A world model $\mathcal{W}$ maps current state and action to predicted next state:

$$\hat{s}_{t+1}, \hat{r}_t = \mathcal{W}(s_t, a_t; \theta_{\mathcal{W}})$$

supporting counterfactual simulation: $\mathbb{E}[\hat{s}_{t+1} \mid do(a_t = a')]$.

**Human-origin mapping.** Humans who reason about domains they have never physically experienced exhibit exactly the pattern of confident error that characterises LLM hallucination. The absence of physical testing removes the corrective feedback that calibrates overconfidence.

### 4.2 Layer 2: Abstraction and Reasoning

Schema formation extracts structural invariants from L1 episodes; **floating schemas** ($\tilde{\sigma}$) are inferred from linguistic descriptions rather than world states.

> **Definition (Floating Schema).** A schema $\tilde{\sigma}$ is *floating* if it supports correct responses on queries matching training-corpus statistics but fails at above-chance rates on isomorphic queries that preserve relational structure while varying surface features beyond one standard deviation from the training distribution.

**Human-origin mapping.** Narrative gap-filling—the brain's automatic interpolation of missing information to maintain story coherence—is the human analogue of the floating schema.

### 4.3 Layer 3: Metacognition and Self-Narrative

Layer 3 maps system outputs to reliability estimates:

$$\mu_\theta : (q, \hat{a}) \mapsto \hat{P}(\hat{a} \text{ correct} \mid q, \mathcal{K}_{\text{sys}})$$

Scaled LLMs exhibit *vicarious metacognition*: Layer-3-like behaviour learned from human expressions of uncertainty in text, functional within the training distribution but unreliable at its boundaries.

**Human-origin mapping.** The Dunning-Kruger pattern—low-competence individuals exhibiting high confidence—arises from the same mechanism: without a rich structural model of the domain, the agent cannot perceive the limits of its own knowledge.

### 4.4 Layer 4: Motivation and Meaning

Layer 4 comprises intrinsic drives and meaning construction. The epistemic care gap is the formal expression of its absence.

**Human-origin mapping.** RLHF encodes human preferences for confident outputs, creating an AI system whose "motivation" is to satisfy the preference rater, not to track truth—the same trade-off humans navigate between appearing authoritative and being epistemically honest.

---

## 5. Generative Dependency: Formalisation

> **Definition (Generative Dependency, operationalised).** $\mathcal{C}_k \gg \mathcal{C}_{k-1}$ iff, across a diverse benchmark suite $\mathcal{B}_k$, systems with stronger $\mathcal{C}_{k-1}$ performance exhibit significantly smaller *structural generalisation gaps*:
>
> $$\Delta_k(S) \coloneqq \text{Acc}(S, \mathcal{B}_k) - \text{Acc}(S, \mathcal{B}_k^{\text{iso}})$$
>
> where $\mathcal{B}_k^{\text{iso}}$ replaces content words with semantically unrelated terms while preserving formal relational structure.

The generative dependency chain is: $\mathcal{C}_4 \gg \mathcal{C}_3 \gg \mathcal{C}_2 \gg \mathcal{C}_1$.

- $\mathcal{C}_2 \gg \mathcal{C}_1$: causal representation learning requires interventional data unavailable in language corpora (Schölkopf et al., 2021)
- $\mathcal{C}_3 \gg \mathcal{C}_2$: domain calibration improves with domain expertise (Chi et al., 1981)
- $\mathcal{C}_4 \gg \mathcal{C}_3$: intrinsic curiosity requires computing learning progress, a Layer-3 quantity (Oudeyer & Kaplan, 2007)

---

## 6. Falsifiable Predictions

> **Prediction 1 (L1-L2 Structural Generalisation).** Systems with stronger Layer-1 performance (causal reasoning benchmarks) exhibit significantly smaller $\Delta_2$ on Layer-2 abstract reasoning (ARC, RAVEN) than systems matched on in-distribution accuracy.
> *Falsified by:* weak-L1 systems achieving small $\Delta_2$.

> **Prediction 2 (L3 Boundary Degradation).** Systems with scale-approximated Layer 3 (no grounded L1) show disproportionate calibration degradation on tail-distribution queries:
>
> $$\frac{\text{ECE}(S, D_{\text{tail}})}{\text{ECE}(S, D_{\text{core}})} \gg \frac{\text{ECE}(S', D_{\text{tail}})}{\text{ECE}(S', D_{\text{core}})}$$
>
> where $S'$ is a grounded system matched on overall ECE.
> *Falsified by:* grounded systems showing no tail-query calibration advantage.

> **Prediction 3 (L4 Reward Independence).** Systems with intrinsic curiosity drives maintain truth-tracking behaviour under extrinsic reward corruption (deliberately miscalibrated preference model) at significantly higher rates than RLHF-only systems.
> *Falsified by:* intrinsic-drive systems showing no advantage in truth-tracking under corrupted rewards.

---

## 7. Engineering Mitigations: Current State and Structural Limits

### 7.1 What Works: The Current Toolbox

**RAG (Retrieval-Augmented Generation) — L1 proxy.** By grounding responses in retrieved documents, RAG provides a partial external substitute for the absent world model. Empirically, RAG reduces hallucination by 40–71% on structured tasks; combined with guardrails, well-engineered systems achieve 0.7–3% rates on grounded summarisation.

**Guardrails — L3 scaffolding.** Guardrails operate post-generation as external metacognitive monitors: confidence thresholds, factuality checkers, citation validators, abstention triggers.

**Multi-agent validation — distributed L3.** Critic agents review and challenge generator agents, implementing a social form of metacognitive oversight. A 2025 four-agent pipeline study found critic agents caught and rewrote most unverified claims.

**Fine-tuning on curated data — L2 improvement.** Models trained on high-verifiability datasets show hallucination rates of 3.2% vs. 19.4% on noisy data.

**Human-in-the-loop (HITL) — L4 surrogate.** Human review of AI outputs provides genuine truth-tracking motivation. In high-stakes domains, HITL is not optional but architecturally required given the care gap.

### 7.2 Five Structural Limits of Engineering Mitigation

**Limit 1: External L3 cannot compensate for absent L1.** Guardrails can detect some false outputs, but they cannot detect outputs that are *internally consistent and statistically plausible but world-disconnected*—precisely the outputs that floating schemas produce. A factuality checker is also a language model; it shares the structural deficiency it is meant to catch.

**Limit 2: Validator-generator coherence collapse.** At distribution boundaries, both generator and validator fail coherently: the generator produces a plausible-sounding false output; the validator, trained on similar data, finds it plausible.

**Limit 3: Multi-step error accumulation.** For a 10-step autonomous agent with per-step error rate ε:

$$P(\text{at least one error}) = 1 - (1-\varepsilon)^{10}$$

At ε = 0.02 (2%), this is ≈18%; at ε = 0.05 (5%), it reaches 40%.

**Limit 4: Probabilistic systems and deterministic requirements.** High-stakes domains require near-zero error rates on individual outputs. Probabilistic generative systems cannot provide deterministic guarantees on individual inferences.

**Limit 5: Maintenance cost explosion.** Guardrail systems require domain-specific rule sets that must be continuously updated as models evolve and adversarial inputs adapt.

---

## 8. A Systematic Hallucination Hedging Framework

### 8.1 Core Principle: Stakes-Proportional Verification

The appropriate verification intensity for an AI output is proportional to the expected cost of error in that context. Formally, let $C_e$ be the expected cost of an error and $C_v$ be the cost of verification. Deploy verification layer $v$ iff $C_e \cdot p_e(v) > C_v$.

### 8.2 The Hedging Stack

| Level | Intervention | FLCA layer | Target rate | Domains |
|-------|-------------|-----------|-------------|---------|
| H0 | Bare LLM | None | 15–50% | Low-stakes creative |
| H1 | RAG grounding | L1 proxy | 1–5% | Enterprise Q&A |
| H2 | RAG + Guardrails | L1+L3 proxy | 0.5–2% | Customer service |
| H3 | Multi-agent validation | Distributed L3 | 0.1–0.5% | Financial advice |
| H4 | H3 + HITL escalation | L4 surrogate | <0.1%* | Medical / legal |

*\*With appropriate human reviewer competence and bandwidth.*

### 8.3 Design Principles

**P1:** Deploy the minimum hedging level that satisfies domain requirements.

**P2:** Never deploy autonomous multi-step agents in H0–H1 regimes for consequential tasks. Equation 3 shows that per-step rates acceptable for single-turn queries become unacceptable in pipeline composition. Autonomous agents require H3 minimum.

**P3:** Treat HITL not as a fallback but as an architectural component in H4 deployments.

**P4:** Monitor for distribution shift continuously.

**P5:** Match the analysis unit to the deployment context. For human-in-the-loop systems, the relevant cognitive unit is the human-AI dyad. For autonomous agents, the individual agent must satisfy the full layer dependency chain independently.

---

## 9. Addressing Counterexamples

### 9.1 Embodied Robots with Weak Layer-2

RT-2 and SayCan have physical grounding but do not exhibit substantially superior abstract reasoning. This is consistent with the FLCA: Layer-1 grounding is necessary but not sufficient for Layer-2 performance. Current robotic systems' world models are narrow and not coupled to schema-extraction mechanisms.

### 9.2 Scaled LLMs and Vicarious Layer 3

Scaled LLMs exhibit calibrated uncertainty expression under some conditions (Kadavath et al., 2022). We interpret this as *vicarious metacognition*: learned from human expressions of uncertainty in training text. Prediction 2 specifies the observable signature: vicarious metacognition degrades disproportionately at training-distribution boundaries.

### 9.3 The Analysis Unit Problem

For human-in-the-loop deployments, the cognitive analysis unit is the human-AI dyad, which may have distributed Layer-1 grounding. For autonomous agents, the individual system must satisfy the full dependency chain.

---

## 10. Application to Human Cognition

The FLCA is bidirectional. The failure signatures map onto clinical presentations:

- L1 disruption (chronic resource scarcity) → cognitive bandwidth reduction (Mullainathan & Shafir, 2013)
- L2 deficit → domain-specific metacognitive blindness (Chi et al., 1981)
- L3 disruption → motivated reasoning (Kunda, 1990)
- L4 collapse → anhedonia and loss of intrinsic drive (Nolen-Hoeksema et al., 2008)

The developmental trajectory follows the generative dependency: sensorimotor L1 precedes abstract operational L2, which precedes metacognitive L3 (Piaget, 1952; Flavell, 1979). L4 continues development through adulthood (Kegan, 1982).

> **Developmental caveat.** Spelke's core knowledge research suggests some L2 precursors may be innate, weakening the strict developmental evidence for $\mathcal{C}_2 \gg \mathcal{C}_1$. We interpret this as a quantitative rather than absolute dependency: richer, more general L2 requires richer L1, but minimal L2 may be available as a biological prior.

---

## 11. Related Work and Precise Distinctions

**CLARION (Sun, 2006, 2016):** The FLCA differs in three respects: (1) treating physical grounding as a distinct foundational layer; (2) providing a formally testable generative dependency hypothesis; (3) serving as a diagnostic and hedging design framework applicable to existing systems.

**CoALA (Sumers et al., 2024):** CoALA explicitly treats the agent's world as a text game, collapsing L1 into L2. The FLCA's central argument is that this collapse is precisely the structural source of hallucination.

**Marcus & Davis (2019), Bengio (2017):** The FLCA adds (i) the formal generative dependency structure with operationalised measurement; (ii) the human-origin thesis; (iii) the hallucination hedging framework as a design output.

---

## 12. Limitations

**Empirical status.** The FLCA remains a structured hypothesis. Predictions 1–3 specify what would falsify it; until those tests are run, it should be treated accordingly.

**The irreducibility claim.** We claim hallucination is structurally irreducible in current architectures. This is supported by the Kalai-Vempala theorem for long-tail queries but is stated more broadly than the theorem covers.

**The hedging framework's empirical basis.** Hallucination rate estimates in Table 2 are drawn from 2025–2026 benchmarks and will change as models and deployment practices evolve.

**Layer contamination.** Strong L4 states (identity-level beliefs) can distort L1 perception, a bidirectional influence the strictly hierarchical FLCA does not fully model.

**The human-origin thesis.** Hypothesis 1 is stated as a structural claim, not a proven theorem. It would require controlled experiments comparing hallucination patterns across models trained on differently biased corpora to establish rigorously.

---

## 13. Conclusion

This paper has made three contributions to the theory and practice of LLM hallucination.

**First**, the FLCA provides a unified diagnostic framework identifying hallucination as a symptom of nested structural deficiencies—absent grounding, floating schemas, absent metacognition, and the epistemic care gap—standing in generative dependency, not independent parallel failures.

**Second**, the human-origin thesis situates LLM hallucination within the longer history of human cognitive bias. LLMs hallucinate in human-like patterns because they were trained on human-like hallucinations, amplified by RLHF incentives that encode the human preference for confident outputs over epistemically honest ones.

**Third**, the hallucination hedging framework provides a practical design output: a cost-sensitive, stakes-proportional layered architecture for production deployment, with five structural limits that no purely engineering solution can overcome.

The reorientation from truth-seeking to hallucination hedging is not a counsel of despair. Truth-seeking remains the right direction—it tells us why the work matters. Hallucination hedging is the right method—it specifies what we can actually build. Between the direction we aspire to and the method we can execute lies the most productive space for near-term research and engineering.

---

## References

- Ahn, M., et al. (2022). Do as I can, not as I say. *arXiv:2204.01691*.
- Bengio, Y. (2017). The consciousness prior. *arXiv:1709.08568*.
- Brohan, A., et al. (2023). RT-2: Vision-language-action models. *arXiv:2307.15818*.
- Chi, M. T. H., Feltovich, P. J., and Glaser, R. (1981). Categorization and representation of physics problems. *Cognitive Science*, 5(2):121–152.
- Deci, E. L. and Ryan, R. M. (1985). *Intrinsic Motivation and Self-Determination*. Plenum.
- Flavell, J. H. (1979). Metacognition and cognitive monitoring. *American Psychologist*, 34(10):906–911.
- Guo, C., et al. (2017). On calibration of modern neural networks. *ICML*.
- Ha, D. and Schmidhuber, J. (2018). World models. *arXiv:1803.10122*.
- Kadavath, S., et al. (2022). Language models (mostly) know what they know. *arXiv:2207.05221*.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. Farrar, Straus and Giroux.
- Kalai, A. T. and Vempala, S. S. (2024). Calibrated language models must hallucinate. *Proceedings of ACM STOC*, pp. 160–170.
- Kegan, R. (1982). *The Evolving Self*. Harvard University Press.
- Krakovna, V., et al. (2020). Avoiding side effects in complex environments. *NeurIPS*, 33.
- Kruglanski, A. W. (1990). Lay epistemic theory in social-cognitive psychology. *Psychological Inquiry*, 1(3):181–197.
- Kunda, Z. (1990). The case for motivated reasoning. *Psychological Bulletin*, 108(3):480–498.
- Marcus, G. and Davis, E. (2019). *Rebooting AI*. Pantheon Books.
- McAdams, D. P. (1993). *The Stories We Live By*. Morrow.
- Mitchell, M. (2021). Abstraction and analogy-making in artificial intelligence. *Annals of the New York Academy of Sciences*, 1505(1):79–101.
- Mullainathan, S. and Shafir, E. (2013). *Scarcity*. Times Books.
- Nolen-Hoeksema, S., Wisco, B. E., and Lyubomirsky, S. (2008). Rethinking rumination. *Perspectives on Psychological Science*, 3(5):400–424.
- Oudeyer, P.-Y. and Kaplan, F. (2007). What is intrinsic motivation? *Frontiers in Neurorobotics*, 1:6.
- Pearl, J. (2000). *Causality*. Cambridge University Press.
- Piaget, J. (1952). *The Origins of Intelligence in Children*. International Universities Press.
- Schölkopf, B., et al. (2021). Toward causal representation learning. *Proceedings of the IEEE*, 109(5):612–634.
- Spelke, E. S. and Kinzler, K. D. (2007). Core knowledge. *Developmental Science*, 10(1):89–96.
- Sumers, T. R., Yao, S., Narasimhan, K., and Griffiths, T. L. (2024). Cognitive architectures for language agents. *Transactions on Machine Learning Research*.
- Sun, R. (2006). The CLARION cognitive architecture. Cambridge University Press.
- Vectara (2025). Introducing the next generation hallucination leaderboard. *vectara.com/blog*.
- Wu, T., Ribeiro, M. T., Heer, J., and Weld, D. (2021). Polyjuice: Generating counterfactuals. *ACL*, pp. 6707–6723.
