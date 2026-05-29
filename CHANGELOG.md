# CHANGELOG

## Evolution of the FLCA Framework

This document records the intellectual trajectory of the FLCA project. Each revision was driven by a specific challenge. The progression is preserved here because the reasoning behind each shift is part of the scholarly record.

---

## NeoPaper I v1.6 — Consolidation and Citation Audit (2026-05)

**Driving challenge:** The v3 and Intervention v1 papers carried the framework as two separate documents with distinct epistemological stances. A single, release-ready manuscript was needed — one whose every empirical claim and citation could survive scrutiny, given that the paper itself diagnoses confident fabrication of plausible-looking references.

**Response:** Consolidate the diagnostic and normative lines into **NeoPaper I** — *LLM Hallucination Is Not Random: Diagnosing Structural Failure and Managing Its Consequences* — and harden it across six review rounds (v1.0 → v1.6).

**Key changes:**
- Single manuscript carrying the four-layer architecture, the human-origin thesis, three falsifiable predictions, and the cost-sensitive hedging stack (H0–H4)
- **Pearl argument tightened** (fix B): training text supplies causal *testimony*, not verifiable causal *models* — so the system holds "Level-1 signal about others' Level-2 conclusions," making the Pearl barrier precise
- **Two distinct "fours" disentangled** (fix C): the four psychological *origin pressures* are not in one-to-one correspondence with the four functional *layers*; the human-origin thesis explains the L3/L4 metacognitive-motivational deficits, the grounding argument explains the L1/L2 world-model/schema deficits
- Limit 5 (maintenance cost) reclassified as design principle **P6**; "Four Structural Limits" + "Six Design Principles"
- McAdams 1993 mis-citation replaced by Bartlett (1932) + Schacter & Slotnick (2004); SQ Magazine down-weighted behind Ji et al. (2023) as the academic anchor
- **Line-by-line citation audit against arXiv.** Several 2026 citations had real arXiv IDs and matching data but systematically wrong author names / titles. All four empirical studies (MIRROR, MEDLEY-BENCH, SaaS-Bench, MAST) were corrected and §11 now states they were verified against their arXiv records. The full process is in `papers/FLCA_NeoPaper_I_review_log.md`.

**Status:** Cleared the "preprint-ready" bar. Four deeper questions (naturalistic-evidence weighting, descriptive-vs-normative tension, matched-system confounds, the mature engineering counter-position) are deferred to the companion **NeoPaper II** (in preparation).

**Relation to lineage:** NeoPaper I supersedes the v3 / Intervention v1 pair as the current statement of the framework. The earlier papers are retained below as the published lineage.

---

## Intervention v1 — Normative Reframing (2026-05)

**Driving challenge:** *"Statistics and probability explain everything. Philosophical causality is post-hoc rationalisation."*

The sharpest version of this challenge: if hallucination is fundamentally a statistical property, then building a four-layer causal architecture on top of it commits the same error it diagnoses in LLMs—narrative coherence pressure filling an evidential gap.

**Response:** Change the epistemological status of the FLCA from causal description to normative intervention map.

**Key structural change:**
- Ground the framework in two mathematical results (Kalai-Vempala theorem; coherence collapse) before introducing any architectural vocabulary
- Reframe validity criterion: not "is this the real causal structure?" but "do interventions designed as if this structure holds outperform those that ignore it?"
- Predictions rewritten at the level of intervention outcomes, not cognitive architecture
- Pearl's ladder introduced as the logical justification for needing structure beyond statistics (Level-2 queries cannot derive from Level-1 data)

**What this reframing explicitly does NOT claim:**
- That LLMs have distinct internal layers corresponding to D1–D4
- That hallucination is causally produced by absence of physical embodiment
- That the human-origin thesis (v3) is proven—it is preserved in v3 as a theoretical depth contribution, but not carried into the intervention paper

---

## FLCA v3 — From Truth-Seeking to Hallucination Hedging (2026-04)

**Driving challenge:** The original normative goal of the framework (instilling truth-seeking in AI systems) was identified as utopian given current architectural constraints.

**Response:** Pragmatic reorientation. The paper's normative target shifted from "achieving machine truth-seeking" to "systematic hallucination hedging"—accepting structural irreducibility while managing consequences through layered interventions calibrated to error cost.

**Key changes from v2:**
- Reframing of core thesis: from "LLMs lack truth-seeking capacity" to "hedging against hallucination is more actionable than pursuing truth"
- Introduction of the human-origin thesis: LLM hallucination as distillation of human cognitive biases (fear-driven confabulation, narrative coherence pressure, social performance incentives) encoded via corpus bias and RLHF amplification
- Integration of empirical production data on current hallucination rates
- Cost-sensitive five-level hedging stack (H0–H4) as a design output
- Five structural limits of engineering mitigation made explicit

**Retained from v2:**
- Formal generative dependency structure ($\mathcal{C}_4 \gg \mathcal{C}_3 \gg \mathcal{C}_2 \gg \mathcal{C}_1$)
- Three falsifiable predictions (now acknowledged as underspecified vs. pure statistics—see Intervention v1)
- Counterexample treatment (RT-2/SayCan; vicarious metacognition)
- Distinction from CLARION and CoALA

---

## FLCA v2 — Adversarial Peer Review Revision (2026-03)

**Driving challenge:** Internal adversarial review identified five major weaknesses in v1.

**Response:** Substantial revision across all five points.

**Key changes from v1:**
1. **Operationalisation of generative dependency**: Definition 2 rewritten to use the structural generalisation gap $\Delta_k(S)$ with an isomorphism criterion (Polyjuice-style), making the dependency claim non-circular and measurable
2. **Three falsifiable predictions added**: explicit operationalisation and falsification conditions for L1-L2, L3 boundary, and L4 reward independence
3. **Counterexample treatment**: RT-2/SayCan (embodied but weak L2) and scaled LLM calibration (vicarious metacognition) addressed explicitly
4. **Dunning-Kruger removed as primary evidence**: downgraded from central evidence to one illustrative pattern; not robust enough to carry weight as primary support
5. **Differentiation from CLARION and CoALA**: Section 9 rewritten with three specific distinctions for each

---

## FLCA v1 — Initial Development (2026-02/03)

**Origin:** Developed through extended interdisciplinary dialogue spanning AI architecture, cognitive science, philosophy of mind, and system design.

**Core framework:** Four-layer architecture mapping cognition:
- L1 Embodiment / World Models
- L2 Abstraction / Reasoning
- L3 Metacognition / Self-Narrative
- L4 Motivation / Meaning

Applied bidirectionally: to diagnose LLM structural limitations and to understand human cognition. Generative dependency chain ($\mathcal{C}_4 \gg \mathcal{C}_3 \gg \mathcal{C}_2 \gg \mathcal{C}_1$) proposed as the unifying structural claim.

**v1 weaknesses (addressed in v2):** Circular operationalisation; no falsifiable predictions; no counterexample treatment; Dunning-Kruger over-relied upon; insufficient differentiation from existing architectures.

---

*The trajectory from v1 to Intervention v1 represents three distinct epistemological upgrades, each driven by a specific challenge. The framework that remains is not stronger because it has accumulated more claims—it is stronger because it has shed claims it cannot support.*
