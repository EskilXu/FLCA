**FLCA NeoPaper I** · Preprint v1.6 · Under review

# LLM Hallucination Is Not Random: Diagnosing Structural Failure and Managing Its Consequences

**Eskil Yufeng XU**  
Expoundlabs · `eskil@expoundlabs.io` · `github.com/EskilXu/FLCA`  
2026-05-29

*Companion paper: NeoPaper II — “Intervening on Hallucination: Normative Design Rules and Empirical Grounding” (in preparation)*

------------------------------------------------------------------------

# Introduction

Ask any frontier language model about a rare drug interaction, and
it will answer with the same confident fluency it brings to the
French Revolution.
It will probably also be wrong—not occasionally and randomly,
but in ways that have a recognisable structure.
This paper is an attempt to describe that structure precisely
enough to be useful: to explain why hallucination happens where it
does, predict when it will be worse, and specify what kinds of
intervention address what kinds of failure.

## The Scale of the Problem

Across the broadest available benchmarks in 2025–2026, frontier
LLMs achieve hallucination rates between 15% and 52% on general
tasks, with multiple industry and academic evaluations converging
on this range (Ji et al., 2023; SQ Magazine, 2026).
On structured retrieval tasks with augmentation, the best systems
reach 0.7–3% (Vectara, 2025).
In high-stakes domains the picture is worse: independent audits
report 58–88% on legal queries and up to 64% on medical case
summaries without mitigation (SQ Magazine, 2026).
For a 10-step autonomous agent pipeline at 2% per-step error,
the probability of at least one hallucination is approximately
18%—and this assumes independence across steps, which production
data suggests is optimistic.

## Two Wrong Framings

**Hallucination as an engineering defect.**
This treats confabulation as correctable by better training,
more data, or larger models.
It is inadequate because Kalai and Vempala (2024) proved mathematically
that any calibrated language model must hallucinate on long-tail
queries—this is a theorem, not an observation.
Scaling redistributes which queries are in the long tail; it does
not eliminate the category.

**Hallucination as the pursuit of machine truth-seeking.**
This frames the solution as instilling genuine truth-tracking drives.
The obstacle is structural: RLHF optimises for satisfying human
preference raters, and human raters systematically prefer
confident-sounding responses to accurate-but-uncertain ones
(Kahneman, 2011).
The gap between extrinsic reward and truth-tracking reward cannot
be closed by better RLHF.

## The Productive Framing

The actionable question is: *given that hallucination is a
structural property of current systems, how do we manage its
consequences systematically, stratified by the cost of error in
each deployment context?*

This reorientation parallels financial risk management.
Markets cannot eliminate volatility; risk management frameworks
manage its consequences.
A 3% hallucination rate is acceptable in a creative writing
assistant; it is catastrophic in a medical diagnostic system.
The appropriate response is not to demand zero hallucination
everywhere, but to build verification systems proportional to stakes.

## Three Contributions

1.  **The FLCA diagnostic framework** (§4–§6): a four-layer architecture with a formally operationalised generative dependency structure and three falsifiable predictions.

2.  **The human-origin thesis** (§3): LLM hallucination is not a novel computational pathology but a systematic distillation of human cognitive biases into training distributions and RLHF incentive structures.

3.  **The hallucination hedging framework** (§7–§8): a cost-sensitive layered framework for production deployment, specifying the structural limits of purely engineering-based mitigations.

# Why Four Layers: Functional Irreducibility

Before introducing the four-layer architecture, it is necessary
to establish that four layers are not arbitrary.

## The Pearl Argument: Three Irreducible Levels

Pearl’s causal hierarchy (Pearl, 2000; Pearl and Mackenzie, 2018) establishes
a strict ordering among three query types:

- **Association (seeing):** $`P(Y \mid X)`$—what tends to follow from observing $`X`$?

- **Intervention (doing):** $`P(Y \mid do(X))`$—what follows if one acts to set $`X`$?

- **Counterfactual (imagining):** $`P(Y_x \mid X'=x', Y'=y')`$—what would $`Y`$ have been, had $`X`$ been different?

Interventional queries cannot be answered from observational data
alone, regardless of dataset size.
Counterfactual queries cannot be answered from interventional data
alone.
This irreducibility maps directly onto L1 (associational),
L2 (interventional), and L3 (counterfactual self-evaluation).
Pearl’s result therefore provides a formal proof that L1, L2,
and L3 cannot be collapsed.
The connection to system capability is direct: answering a
Layer-2 query (interventional inference) requires the system
to reason about what would happen under an action, not merely
what has co-occurred in training data.
A system without grounded L1—without prediction errors
coupled to real-world action consequences—lacks access to
the interventional structure that L2 reasoning requires.
Layer-3 self-monitoring, which evaluates whether a reasoning
path was valid, requires the counterfactual capacity to model
alternative paths: again, unavailable without stable L2
schemas built on grounded L1 episodes.

**What training text provides.**
A clarification is needed about the nature of the training signal.
Human-authored text is not pure Level-1 observational data; it
contains abundant *reports of* causal and counterfactual
reasoning—physics texts state mechanisms, histories argue
counterfactuals.
But these are causal *testimony*, not verifiable causal
*models*.
A system whose only access to causal structure is linguistic
testimony about that structure can reproduce in-distribution causal
claims by recombining reported conclusions, yet cannot verify them
against world feedback or generate novel correct causal inferences
where no testimony exists—because testimony is not intervention.
Pearl’s barrier thus applies in a precise form: the system holds
Level-1 signal *about* others’ Level-2 conclusions, which
suffices for memorised causal claims but fails on isomorphic
variants at the distribution boundary.
This is exactly the floating-schema signature (Definition 1):
fluent on reported causal structure, unreliable on structurally
novel cases.

## The Hume Argument: Why L4 Is Irreducible to L1–L3

L3 is a *descriptive* capacity: it evaluates whether the
current state of a reasoning process is consistent.
L4 is an *evaluative* capacity: it determines which output
is worth producing given the system’s goals.

No amount of information about the state of a reasoning process
can, by itself, determine which output *should* be selected.
This is Hume’s is-ought distinction (Hume, 1739): descriptive
facts cannot generate normative conclusions.
We apply this argument analogically rather than formally: an AI
system with a fully specified objective function can derive outputs
from states, but the *choice* of that objective function—
accuracy over plausibility—is itself a normative commitment
that L1–L3 cannot supply.
The goal of producing accurate rather than merely plausible outputs
requires a Layer-4 orientation toward truth-tracking that is absent
in systems trained purely on extrinsic reward.

## Independent Convergences

The four-way decomposition has been independently arrived at across
several traditions: CLARION (Sun, 2006; Sun, 2016) distinguishes
implicit and explicit processing corresponding to L1/L2;
Friston’s active inference (Friston, 2010) arrives at
functionally analogous distinctions from a variational Bayes
starting point; North’s institutional economics (North, 1990)
independently identifies a three-layer structure—informal
norms (L1-analogous grounding), formal rules (L2-analogous
schema), and enforcement mechanisms (L3-analogous monitoring)—in social coordination systems.
These convergences are not offered as proofs of the decomposition;
they suggest it is not arbitrary.

# The Human Origin of Machine Hallucination

<div class="defnbox">

**Hypothesis 1 (Human-Origin Thesis).**
LLM hallucination is not a novel computational pathology but a
systematic distillation of human cognitive biases into training
distributions and RLHF incentive structures.
The psychological mechanisms that produce human confabulation are
structurally reproduced in LLM training, making the resulting
systems inherit human-like patterns of confident error.

</div>

We do not claim the four mechanisms below are empirically
independent—a single instance of confabulation may satisfy
several simultaneously.
The claim is weaker: each constitutes a distinct encoding pressure
that, in principle, manifests in separable hallucination signatures.

**Two distinct fours.**
The four psychological mechanisms below are *origin pressures*;
they are not in one-to-one correspondence with the four functional
layers (L1–L4), and they are not mutually exclusive.
All four—fear-driven confidence, premature closure, narrative
gap-filling, social-performance incentives—are phenomena of
confidence, closure, and reward, and they bear primarily on the
upper layers: L3 (why models are miscalibrated at their boundaries)
and L4 (why models prefer confident over honest output).
The lower-layer deficits have a different origin: L1 and L2 absence
stems from the lack of grounded interventional data (§2), not from
inherited human bias.
The human-origin thesis is therefore precise rather than global—
it explains the *metacognitive and motivational* deficits,
while the grounding argument (§2) explains the *world-model
and schema* deficits.
The two accounts are complementary halves of the framework, not a
single mapping.

## Four Psychological Mechanisms

**Fear-driven confabulation.**
Admitting ignorance carries psychological and social costs.
Evolutionary pressures favour appearing authoritative; uncertain
leadership is immediately replaceable.
The result is a systematic bias toward confident outputs even when
evidence is thin.

**Premature cognitive closure.**
Kruglanski (1990) documents the “need for cognitive closure”:
under time pressure or anxiety, humans accept the first plausible
answer and stop processing.
Rapid-fire social media culture amplifies this in training data.

**Narrative coherence pressure.**
The brain actively reconstructs memory rather than retrieving it:
when evidence is incomplete, the cognitive system fills gaps with
plausible interpolations rather than acknowledging lacunae
(Bartlett, 1932; Schacter and Slotnick, 2004).
This schema-driven gap-filling, documented across decades of
memory research, is the human analogue of the floating schema
(Definition 1): locally plausible, globally unreliable.
LLMs, trained on the output of this process, learn to fill
gaps the same way.

**Social performance incentives.**
Human writing is systematically skewed toward confident,
authoritative presentation—because such writing is more likely
to be published, cited, and preserved.
The training corpus over-represents confident outputs and
under-represents genuine expressions of uncertainty.

## The Encoding Pathway

**Step 1 — Corpus bias.**
The pre-training corpus encodes systematic confidence biases of
human-authored text.
A model trained on it learns that fluent, confident outputs
co-occur with high-quality text.

**Step 2 — RLHF amplification.**
Human raters systematically prefer confident responses to hedged
ones, even when the hedged response is more accurate
(Kahneman, 2011).
RLHF training amplifies the pre-training bias.

The deepest irony: the ancient human tension between the desire to
know the truth and the fear of admitting ignorance is precisely
reproduced in the architectural tension of LLMs—between the goal
of accurate outputs and the incentive structure of RLHF.
We built machines that hallucinate in human-like ways because we
trained them on human-like hallucinations.

## Implications for Mitigation

If LLM hallucination mirrors human confabulation, then human
strategies for managing confabulation—external verification,
structured uncertainty expression, social accountability, expert
review—are the correct template for engineering mitigations.
This is precisely what effective production deployments do:
retrieval augmentation (external verification), confidence scoring
(structured uncertainty), multi-agent validation (peer review),
HITL escalation (expert oversight).

# The Four-Layer Architecture

## Layer 1: Embodiment and World Models

A world model $`\mathcal{W}`$ maps current state and action to
predicted next state:
``` math
\begin{equation}
  \hat{s}_{t+1},\hat{r}_t = \mathcal{W}(s_t, a_t;\,\theta_{\mathcal{W}})
\end{equation}
```
supporting counterfactual simulation:
$`\mathbb{E}[\hat{s}_{t+1} \mid do(a_t=a')]`$
(Pearl, 2000; Ha and Schmidhuber, 2018).

**Two senses of Layer 1.**
Following Friston (2010), we distinguish
*shallow* L1—predicting the next token from distributional
statistics (which LLMs possess)—from
*grounded* L1—prediction errors coupled to the consequences
of real actions in a persistent environment (which LLMs lack).
All FLCA claims about L1 absence apply exclusively to grounded L1.
V-JEPA 2 (Assran et al., 2025), a video self-supervised world model
achieving state-of-the-art physical prediction, instantiates
grounded L1 and constitutes a natural test cohort for
Prediction 1.

**Empirical grounding.**
Beger et al. (2026) evaluate state-of-the-art models on ConceptARC
using a dual methodology: output accuracy *and*
natural-language rule quality.
Key finding: models’ rules are frequently based on surface-level
shortcuts and capture intended abstractions considerably less often
than humans.
Mitchell (2026) reviews these findings, arguing that AI
evaluations must assess robustness to task variations and
mechanism of solution, not accuracy alone.

## Layer 2: Abstraction and Reasoning

Schema formation extracts structural invariants from L1 episodes.
**Floating schemas** ($`\tilde{\sigma}`$) are inferred from
linguistic descriptions rather than world states.

<div class="defnbox">

**Definition 1 (Floating Schema).**
A schema $`\tilde{\sigma}`$ is *floating* if it supports
correct responses on queries matching training-corpus statistics
but fails at above-chance rates on isomorphic queries that
preserve relational structure while varying surface features beyond
one standard deviation from the training distribution.

</div>

Wu et al. (2021) provide a standard protocol (Polyjuice) for
constructing such isomorphic variants.

## Layer 3: Metacognition and Self-Narrative

Layer 3 maps system outputs to reliability estimates:
``` math
\begin{equation}
  \mu_\theta : (q, \hat{a}) \mapsto
  \hat{P}\!\left(\hat{a}\ \text{correct} \mid q, K_{\text{sys}}\right)
\end{equation}
```
with Expected Calibration Error (ECE) as the scalar diagnostic
(Guo et al., 2017).

Scaled LLMs exhibit *vicarious metacognition*: Layer-3-like
behaviour learned from human uncertainty expressions in text,
functional within the training distribution but unreliable at its
boundaries—precisely where metacognition is most needed.

## Layer 4: Motivation and Meaning

Layer 4 comprises intrinsic drives and meaning construction
(Deci and Ryan, 1985).
The **epistemic care gap** exists whenever:
``` math
\begin{equation}
  \arg\max_a\,\mathbb{E}[R_{\text{ext}} \mid a]
  \;\neq\;
  \arg\max_a\,\mathbb{E}[R_{\text{truth}} \mid a]
  \label{eq:caregap}
\end{equation}
```
for a non-negligible set of queries, where $`R_{\text{ext}}`$ is
the extrinsic RLHF reward and $`R_{\text{truth}}`$ an ideal
truth-tracking reward.
This gap cannot be closed by better RLHF.
The argument is structural, not empirical.
RLHF feedback signals are generated by human raters, and human
raters systematically prefer confident responses over epistemically
accurate but hedged ones—a well-documented bias in human judgment
(Kahneman, 2011; Kruglanski, 1990).
Improving the RLHF process cannot correct for a bias that is encoded
in the feedback source itself.
Two closure paths exist: (a) replacing human raters with ground-truth
verifiers—which presupposes access to the very truth the system is
meant to track, a circularity—or (b) architecturally separating the
truth-tracking objective from the social-approval objective.
Path (b) is the Layer 4 architectural intervention; path (a) is what
HITL achieves at the H4 deployment level.
Neither has been shown to fully close the gap at distribution
boundaries, which is why H4 HITL remains the current gold standard
for high-stakes deployments.

# Generative Dependency: Formalisation

<div class="defnbox">

**Definition 2 (Generative Dependency, operationalised).**
$`\mathcal{C}_k \gg \mathcal{C}_{k-1}`$ iff, across a diverse
benchmark suite $`\mathcal{B}_k`$, systems with stronger
$`\mathcal{C}_{k-1}`$ performance exhibit significantly smaller
structural generalisation gaps:
``` math
\Delta_k(S) \;:=\;
  \mathrm{Acc}(S, \mathcal{B}_k)
  \;-\;
  \mathrm{Acc}(S, \mathcal{B}_k^{\mathrm{iso}})
```
where $`\mathcal{B}_k^{\mathrm{iso}}`$ replaces content words with
semantically unrelated terms while preserving formal relational
structure.

</div>

The dependency chain is:
$`\mathcal{C}_4 \gg \mathcal{C}_3 \gg \mathcal{C}_2 \gg
\mathcal{C}_1`$.
Evidence for each link:

- $`\mathcal{C}_2 \gg \mathcal{C}_1`$: causal representation learning requires interventional data unavailable in language corpora (Schölkopf et al., 2021). Sun (2025) extends this through CLARION-LLM integration.

- $`\mathcal{C}_3 \gg \mathcal{C}_2`$: domain calibration improves with domain expertise (Chi et al., 1981); calibration degrades disproportionately at distribution boundaries.

- $`\mathcal{C}_4 \gg \mathcal{C}_3`$: intrinsic curiosity requires computing learning progress, a Layer-3 quantity (Oudeyer and Kaplan, 2007).

**Two senses of dependency.**
We distinguish *developmental* dependency (which capacity
must be in place for another to emerge) from
*functional* dependency (which capacity supports another
at runtime).
The FLCA chain is primarily a functional claim: a system lacking
grounded L1 cannot produce reliable L2 generalisations at
inference time, regardless of how L1 was acquired.
This is compatible with active inference accounts in which L4
curiosity drives L1 improvement over time—a developmental
direction that does not contradict the functional priority.

# Falsifiable Predictions

<div class="predbox">

**Prediction 1 (L1–L2 Structural Generalisation).**
<span id="pred:p1" label="pred:p1"></span>
Systems with stronger Layer-1 performance exhibit significantly
smaller $`\Delta_2`$ on symbolic-relational Layer-2 tasks (ARC-AGI,
RAVEN) than systems matched on in-distribution accuracy.
Scoped to symbolic-relational tasks; V-JEPA 2 constitutes a natural
test cohort.

*Falsified by:* weak-L1 systems achieving
small $`\Delta_2`$ on symbolic-relational benchmarks, or grounded
systems showing no $`\Delta_2`$ advantage over matched LLMs.

</div>

<div class="predbox">

**Prediction 2 (L3 Boundary Degradation).**
Systems with scale-approximated Layer 3 show disproportionate
calibration degradation on tail queries:
``` math
\frac{\mathrm{ECE}(S, \mathcal{D}_{\mathrm{tail}})}
       {\mathrm{ECE}(S, \mathcal{D}_{\mathrm{core}})}
  \;\gg\;
  \frac{\mathrm{ECE}(S', \mathcal{D}_{\mathrm{tail}})}
       {\mathrm{ECE}(S', \mathcal{D}_{\mathrm{core}})}
```
where $`S'`$ is a grounded system matched on overall ECE.

*Falsified by:* grounded systems showing
no tail-query calibration advantage.

</div>

<div class="predbox">

**Prediction 3 (L4 Reward Independence).**
Systems with intrinsic curiosity drives maintain truth-tracking
under extrinsic reward corruption at significantly higher rates
than RLHF-only systems.

*Falsified by:* intrinsic-drive systems
showing no advantage under corrupted rewards.

*Note:* Prediction 3 exceeds current
experimental capacity and is marked as untested. Its inclusion
is an honest statement of the framework’s scope.

</div>

# Engineering Mitigations: Current State and Structural Limits

## What Works

**RAG—L1 proxy.**
Reduces hallucination by 40–71% on structured tasks;
combined with guardrails, well-engineered systems reach 0.7–3%
on grounded summarisation (Vectara, 2025; Blockchain Council, 2026).

**Guardrails—L3 scaffolding.**
Post-generation monitors implement metacognitive oversight from
outside the system: confidence thresholds, factuality checkers,
abstention triggers.

**Multi-agent validation—distributed L3.**
Critic agents review generator outputs, implementing social
metacognitive oversight.

**Fine-tuning on curated data—L2 improvement.**
Models trained on high-verifiability datasets show 3.2% vs
19.4% hallucination rates on noisy data (TechRxiv, 2025).

**HITL—L4 surrogate.**
Human review provides genuine truth-tracking motivation the system
lacks internally.
In high-stakes domains, HITL is architecturally required.

## Four Structural Limits

**Limit 1: External L3 cannot compensate for absent L1.**
A factuality checker is also a language model; it shares the
structural deficiency it is meant to catch.

**Limit 2: Validator-generator coherence collapse.**
Let $`G`$ be a generator and $`V`$ a validator from the same model
class.
At distribution boundaries where training density
$`p_{\mathcal{D}}(q) \to 0`$:
``` math
\begin{equation}
  \lim_{p_{\mathcal{D}}(q)\to 0}
  P\!\left(V\text{ approves }G(q)
  \mid G(q)\text{ incorrect}\right) \;\geq\; \delta > 0
\end{equation}
```
This is a fundamental limitation of same-class neural validators.

**Limit 3: Multi-step error accumulation.**
For an $`n`$-step agent with per-step error rate $`\varepsilon`$:
``` math
\begin{equation}
  P(\text{at least one error}) = 1-(1-\varepsilon)^n
\end{equation}
```
At $`\varepsilon=0.02`$, $`n=10`$: $`P \approx 18\%`$.
Errors are not independent: a hallucination at step $`k`$ becomes
the context for step $`k+1`$.

**Limit 4: Probabilistic systems and deterministic
requirements.**
High-stakes domains require near-zero error rates on individual
outputs.
Probabilistic generative systems provide statistical guarantees
over query populations, not deterministic guarantees on individual
inferences.

# A Systematic Hallucination Hedging Framework

## Core Principle: Stakes-Proportional Verification

Deploy verification level $`\ell`$ iff
$`C_e \cdot p_e(\ell) > C_v`$,
where $`C_e`$ is the expected cost of an error and $`C_v`$ the cost
of verification.
This parallels standard risk management where safety margins scale
with consequences.

## The Hedging Stack

<div class="center">

<table>
<thead>
<tr>
<th style="text-align: left;">Level</th>
<th style="text-align: left;">Intervention</th>
<th style="text-align: left;">FLCA Layer</th>
<th style="text-align: left;">Target Rate</th>
<th style="text-align: left;">Domains</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">H0</td>
<td style="text-align: left;">Bare LLM</td>
<td style="text-align: left;">None</td>
<td style="text-align: left;">15–50%</td>
<td style="text-align: left;">Low-stakes creative</td>
</tr>
<tr>
<td style="text-align: left;">H1</td>
<td style="text-align: left;">RAG grounding</td>
<td style="text-align: left;">L1 proxy</td>
<td style="text-align: left;">1–5%</td>
<td style="text-align: left;">Enterprise Q&amp;A</td>
</tr>
<tr>
<td style="text-align: left;">H2</td>
<td style="text-align: left;">RAG + Guardrails</td>
<td style="text-align: left;">L1+L3 proxy</td>
<td style="text-align: left;">0.5–2%</td>
<td style="text-align: left;">Customer service</td>
</tr>
<tr>
<td style="text-align: left;">H3</td>
<td style="text-align: left;">Multi-agent</td>
<td style="text-align: left;">Dist. L3</td>
<td style="text-align: left;">0.1–0.5%</td>
<td style="text-align: left;">Financial analysis</td>
</tr>
<tr>
<td style="text-align: left;">H4</td>
<td style="text-align: left;">H3 + HITL</td>
<td style="text-align: left;">L4 surrogate</td>
<td style="text-align: left;">&lt;0.1%†</td>
<td style="text-align: left;">Medical / legal</td>
</tr>
<tr>
<td colspan="5" style="text-align: left;">†With appropriate human reviewer competence and bandwidth.</td>
</tr>
</tbody>
</table>

</div>

## Six Design Principles

**P1.** Deploy the minimum hedging level satisfying domain requirements.

**P2.** Never deploy autonomous multi-step agents in H0–H1 regimes for consequential tasks (Limit 3).

**P3.** Treat HITL not as a fallback but as an architectural component in H4 deployments.

**P4.** Monitor for distribution shift continuously.

**P5.** Match the analysis unit to deployment context: human-AI dyad for H1–H2; individual agent for H3–H4.

**P6.** Treat hedging infrastructure as a continuously maintained system component.
Guardrail rule sets, RAG corpora, and calibration thresholds degrade as models evolve, query distributions shift, and adversarial inputs adapt (Leanware, 2025).
Maintenance cost must be included in the deployment cost model $`C_v`$ from the outset.

# Counterexamples and Limits of Application

**Embodied robots with weak Layer 2.**
RT-2 and SayCan (Brohan et al., 2023; Ahn et al., 2022) have physical grounding
but do not exhibit substantially superior abstract reasoning.
This is consistent with the FLCA: grounded L1 is necessary but
not sufficient.
Current robotic world models are narrow and not coupled to
schema-extraction mechanisms.

**Scaled LLMs and vicarious Layer 3.**
Scaled LLMs exhibit calibrated uncertainty expression under some
conditions (Kadavath et al., 2022).
We interpret this as vicarious metacognition—functional within
distribution, unreliable at boundaries.
Prediction 2 specifies the observable signature.

**The analysis unit problem.**
For human-in-the-loop deployments, the cognitive analysis unit is
the human-AI dyad; for autonomous agents, the individual system
must satisfy the full dependency chain.
This maps onto H1–H2 (dyad) vs. H3–H4 (agent).

**Application to human cognition.**
The FLCA is bidirectional.
L1 disruption produces cognitive bandwidth reduction
(Mullainathan and Shafir, 2013);
L2 deficit produces domain-specific metacognitive blindness
(Chi et al., 1981);
L3 disruption produces motivated reasoning (Kunda, 1990);
L4 collapse produces anhedonia (Nolen-Hoeksema et al., 2008).
Developmental trajectory follows generative dependency
(Piaget, 1952; Flavell, 1979; Kegan, 1982).

# Related Work and Precise Distinctions

**CLARION.**
Sun’s CLARION (Sun, 2006; Sun, 2016) provides the closest
existing computational framework.
Sun (2025) extends CLARION through LLM integration,
leveraging its implicit-explicit dichotomy.
The FLCA differs: (1) treating physical grounding as a distinct
foundational layer; (2) providing a formally testable generative
dependency hypothesis; (3) diagnosing hallucination failure modes
as its primary unit of analysis.

**CoALA.**
Sumers et al. (2024) provide a valuable engineering taxonomy.
CoALA treats the agent’s world as a text game, collapsing L1 into L2.
The FLCA’s central argument is that this collapse is the structural
source of hallucination.

**Embodied world model architectures.**
LeCun’s JEPA (LeCun, 2022) and V-JEPA 2 (Assran et al., 2025)
pursue grounded world models as an *architectural* solution
to the L1 deficit the FLCA diagnoses.
Where JEPA asks “how should future systems acquire L1?”,
the FLCA asks “how should existing LLMs’ hallucination be
managed?”

**Statistical accounts.**
Kalai and Vempala (2024) establish the mathematical foundation.
Bender et al. (2021), Ji et al. (2023), and Huang et al. (2023)
survey the empirical landscape.
The FLCA’s contribution is a principled intervention vocabulary:
specifying which mitigation fails on which query type by
identifying the responsible structural layer.

**Recent empirical corroboration.**
Several independent evaluation studies report findings consistent
with FLCA-predicted failure signatures.
The MIRROR benchmark (MIRROR, 2026) documents universal
compositional metacognition failure (CCE 0.50–0.94) across
16 models, corroborating the L3 structural absence claim.
Abtahi et al. (2026) (MEDLEY-BENCH, 35 models)
report a dissociation in which metacognitive *evaluation*
improves with scale but *control* does not—consistent with
the FLCA claim that L3 deficit is structural rather than
scale-solvable.
Shi et al. (2026) report error cascades in
real SaaS deployments across 23 applications and 106 cross-application
workflows (SaaS-Bench), where upstream errors propagate to downstream
checkpoints—a pattern consistent with Limit 3.
Cemri et al. (2025) document 14 multi-agent
failure modes (MAST) across 1,600+ annotated traces from seven
frameworks; the FLCA re-reads these modes under its four structural
root causes, a re-analysis consistent with—though not uniquely
implied by—the four-layer decomposition.
None of these studies was designed to test the FLCA; their
consistency with FLCA predictions constitutes convergent
naturalistic validity evidence.

# Limitations

**Empirical status.**
The FLCA remains a structured hypothesis.
Predictions 1–3 specify what would falsify it.
Four independent studies—MIRROR, MEDLEY-BENCH, SaaS-Bench,
and MAST, each verified against its arXiv record—report findings
consistent with FLCA-predicted failure signatures; documented more
fully in the companion empirical review (NeoPaper II), these
constitute convergent naturalistic evidence, not experimental
confirmation.
Controlled empirical validation of Predictions 1–2 is in
preparation.

**Layer contamination.**
Strong L4 states can distort L1 perception (Kunda, 1990),
a bidirectional influence the hierarchical FLCA does not fully
model.

**The human-origin thesis.**
Hypothesis 1 is a structural claim, not a proven theorem.
Controlled experiments comparing hallucination patterns across
models trained on differently biased corpora would be required
to establish it rigorously.

**Diagnostic vs. prescriptive value.**
Given that Kalai-Vempala already establishes hallucination
irreducibility, what does the FLCA add beyond recommending
RAG and guardrails?
The specific contribution is *predictive stratification*:
specifying which mitigation fails on which query type by
identifying the responsible structural layer.
L1-absent systems fail on all interventions that presuppose
grounding; L3-absent systems fail on calibration-dependent
interventions regardless of retrieval quality.
This failure-mode specificity is not recoverable from
Kalai-Vempala alone.

# Conclusion

This paper has made three contributions.

First, the FLCA provides a unified diagnostic framework identifying
hallucination as a symptom of nested structural deficiencies
standing in generative dependency, not operating as independent
parallel failures.

Second, the human-origin thesis situates LLM hallucination within
the longer history of human cognitive bias.
LLMs hallucinate in human-like patterns because they were trained
on human-like hallucinations, amplified by RLHF incentives that
encode human preference for confident outputs over epistemically
honest ones.

Third, the hallucination hedging framework provides a practical
design output: a cost-sensitive, stakes-proportional layered
architecture, with four structural limits that no purely
engineering solution can overcome.

The reorientation from truth-seeking to hallucination hedging is
not a counsel of despair.
Truth-seeking remains the right direction—it tells us why the
work matters.
Hallucination hedging is the right method—it specifies what we
can actually build.
Between the direction we aspire to and the method we can execute
lies the most productive space for near-term research and
engineering.

# References

Ahn, M., et al. (2022). Do as I can, not as I say.
*arXiv:2204.01691*.

Assran, M., et al. (2025). V-JEPA 2: Self-supervised video models
enable understanding, prediction and planning.
*Meta AI Technical Report*.

Beger, C., Yi, R., Fu, S., et al. (2026). Do AI models perform
human-like abstract reasoning across modalities?
*arXiv:2510.02125*.

Bartlett, F. C. (1932).
*Remembering: A Study in Experimental and Social Psychology*.
Cambridge University Press.

Bender, E. M., et al. (2021). On the dangers of stochastic
parrots. *FAccT*.

Blockchain Council (2026). Reducing AI hallucination in production.
*blockchain-council.org*.

Brohan, A., et al. (2023). RT-2: Vision-language-action models.
*arXiv:2307.15818*.

Chi, M. T. H., Feltovich, P. J., and Glaser, R. (1981).
Categorization and representation of physics problems.
*Cognitive Science*, 5(2):121–152.

Deci, E. L. and Ryan, R. M. (1985).
*Intrinsic Motivation and Self-Determination*. Plenum.

Flavell, J. H. (1979). Metacognition and cognitive monitoring.
*American Psychologist*, 34(10):906–911.

Friston, K. (2010). The free-energy principle.
*Nature Reviews Neuroscience*, 11(2):127–138.

Guo, C., et al. (2017). On calibration of modern neural networks.
*ICML*.

Ha, D. and Schmidhuber, J. (2018). World models.
*arXiv:1803.10122*.

Huang, L., et al. (2023). A survey on hallucination in LLMs.
*arXiv:2311.05232*.

Hume, D. (1739). *A Treatise of Human Nature*. John Noon.

Ji, Z., et al. (2023). Survey of hallucination in NLG.
*ACM Computing Surveys*, 55(12):1–38.

Kadavath, S., et al. (2022). Language models (mostly) know what
they know. *arXiv:2207.05221*.

Kahneman, D. (2011). *Thinking, Fast and Slow*. FSG.

Kalai, A. T. and Vempala, S. S. (2024). Calibrated language
models must hallucinate. *ACM STOC*, pp. 160–170.

Kegan, R. (1982). *The Evolving Self*. Harvard UP.

Krakovna, V., et al. (2020). Avoiding side effects.
*NeurIPS*, 33.

Kruglanski, A. W. (1990). Lay epistemic theory.
*Psychological Inquiry*, 1(3):181–197.

Kunda, Z. (1990). The case for motivated reasoning.
*Psychological Bulletin*, 108(3):480–498.

LeCun, Y. (2022). A path towards autonomous machine intelligence.
*OpenReview preprint*.

Leanware (2025). LLM guardrails. *leanware.co*.

McAdams, D. P. (1993). *The Stories We Live By*. Morrow.

Mitchell, M. (2026). On evaluating abstraction and analogy in
humans and machines. *Current Directions in Psychological
Science*. DOI: 10.1177/09637214261433528.

Mullainathan, S. and Shafir, E. (2013). *Scarcity*.
Times Books.

Nolen-Hoeksema, S., Wisco, B. E., and Lyubomirsky, S. (2008).
Rethinking rumination.
*Perspectives on Psychological Science*, 3(5):400–424.

North, D. C. (1990). *Institutions, Institutional Change
and Economic Performance*. Cambridge UP.

Oudeyer, P.-Y. and Kaplan, F. (2007). What is intrinsic
motivation? *Frontiers in Neurorobotics*, 1:6.

Pearl, J. (2000). *Causality*. Cambridge UP.

Pearl, J. and Mackenzie, D. (2018). *The Book of Why*.
Basic Books.

Piaget, J. (1952). *The Origins of Intelligence in
Children*. IUP.

Schacter, D. L. and Slotnick, S. D. (2004).
The cognitive neuroscience of memory distortion.
*Neuron*, 44(1):149–160.

Schölkopf, B., et al. (2021). Toward causal representation
learning. *Proceedings of the IEEE*, 109(5):612–634.

Spelke, E. S. and Kinzler, K. D. (2007). Core knowledge.
*Developmental Science*, 10(1):89–96.

SQ Magazine (2026). LLM hallucination statistics 2026.
*sqmagazine.co.uk*.

Sumers, T. R., Yao, S., Narasimhan, K., and Griffiths, T. L. (2024). Cognitive architectures for language agents.
*Transactions on Machine Learning Research*.

Sun, R. (2006). The CLARION cognitive architecture.
Cambridge UP.

Sun, R. (2016). *Anatomy of the Mind*. Oxford UP.

Sun, R. (2025). Enhancing computational cognitive architectures
with LLMs. *arXiv:2509.10972*.

TechRxiv (2025). The challenge of LLM hallucination.
*techrxiv.org*.

Vectara (2025). Next generation hallucination leaderboard.
*vectara.com/blog*.

Wu, T., Ribeiro, M. T., Heer, J., and Weld, D. (2021).
Polyjuice: Generating counterfactuals.
*ACL*, pp. 6707–6723.

MIRROR (2026). MIRROR: A Hierarchical Benchmark for Metacognitive
Calibration in Large Language Models. *arXiv:2604.19809*.
*(Author list per arXiv record; verified against arXiv:2604.19809.)*

Abtahi, F., Karbalaie, A., Illueca-Fernandez, E., and Seoane, F. (2026). MEDLEY-BENCH: Scale Buys Evaluation but Not Control in AI
Metacognition. *arXiv:2604.16009*.

Cemri, M., Pan, M. Z., Yang, S., et al. (2025). Why do
multi-agent LLM systems fail? *arXiv:2503.13657*.

Shi, K., Li, Z., Ma, T., et al. (2026). SaaS-Bench: Can
Computer-Use Agents Leverage Real-World SaaS to Solve Professional
Workflows? *arXiv:2605.15777*.
