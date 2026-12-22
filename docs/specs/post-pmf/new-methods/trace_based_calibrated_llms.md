Here is the updated pitch with that section removed:

---

# Trace-Calibrated Reasoning

*Teaching AI agents to make their reasoning reflect what they actually know — and what they don't.*

### The problem

Today's reasoning models can produce sophisticated explanations while remaining unaware of how uncertain their conclusions are. They may confidently make unsupported assumptions, overlook missing information, or commit to implementation decisions with little evidence.

As AI agents take on increasingly complex tasks, knowing whether to trust their decisions becomes as important as their ability to execute them.

**Our hypothesis:** Reinforcement learning can teach models to make their reasoning traces implicitly reflect their actual uncertainty, without ever asking them to output confidence scores.

---

### The approach

We introduce two independent evaluators into the reinforcement learning process:

1. **Outcome Judge**
Evaluates the final artifact against a ground-truth expected artifact across multiple dimensions, producing scores for correctness, completeness, security, compatibility, maintainability, and more.
2. **Trace Evaluator**
Inspects the Implementor's entire execution trace: reasoning, context, tool calls, tool outputs, intermediate artifacts, and final results. Its only restriction is that it cannot access the ground-truth expected artifact.
It estimates how reliable the Implementor's decisions were across multiple dimensions, distinguishing between:
* **Acknowledged uncertainty:** The model identifies a specific uncertain assumption or decision and explains why it is uncertain.
* **Unacknowledged uncertainty:** The model makes decisions based on unsupported assumptions, missing evidence, or unresolved ambiguity without recognizing the risk.



Vague expressions of doubt do not count. Uncertainty must be grounded in specific technical decisions or missing evidence.

---

### Reinforcement learning

The Trace Evaluator's estimated confidence is compared against actual quality scores from the Outcome Judge. This creates an additional RL reward:

* **High confidence + correct result:** rewarded.
* **High confidence + incorrect result:** strongly penalized.
* **Low confidence + incorrect result:** receives a smaller overconfidence penalty.
* **Low confidence + correct result:** receives task-quality reward, without rewarding unnecessary uncertainty.

Proper scoring rules encourage calibrated confidence rather than blanket expressions of doubt. Over time, the Implementor learns to produce reasoning traces that expose the actual reliability and limitations of its decisions.

---

### Anticipated Failure Modes & Mitigations

Because RL aggressively optimizes any proxy signal, training a model to calibrate its own reasoning traces introduces specific failure modes. Our design addresses each directly:

* **Stylistic Reward Hacking (Co-adaptation):** A frozen Trace Evaluator can be gamed by an Implementor that learns linguistic cues for "structured epistemic humility"—dropping plausible-sounding caveats on every task to hedge against overconfidence penalties.
* *Mitigation:* Periodically recalibrate or co-train the Trace Evaluator on evolving Implementor traces, while validating calibration against a held-out evaluation judge that never participates in training.


* **Over-Hedging on Hard Tasks:** Under a steep penalty for *high confidence + incorrect*, the mathematically rational policy on difficult tasks with low base accuracy is to act hesitant everywhere. That reduces loss on paper but makes traces noisy and unhelpful for human reviewers.
* *Mitigation:* Pair proper scoring rules (e.g., Brier score or log loss) with task-level accuracy baselines and require uncertainty flags to cite a concrete decision, missing artifact, or unverified assumption before they count.


* **Trace Bloat and Test-Time Cost:** Rewarding grounded uncertainty incentivizes models to defensively justify every minor dependency, inflating token counts and burying real risks under paragraphs of boilerplate.
* *Mitigation:* Apply a token/verbosity penalty on reasoning traces and cap flagged risks to *material* decisions that could plausibly break correctness, security, or compatibility.



---

### Killer use case: Risk-aware autonomous PR merging

Imagine an engineering organization where AI agents implement features, open pull requests, and merge them autonomously.

For every PR, the system generates a multidimensional risk report covering correctness, security, data integrity, compatibility, performance, reliability, and maintainability. It combines the actual artifact evaluation with the calibrated reasoning trace to identify both known and overlooked risks.

**The merging policy:**

* **Automatically merge** when every critical risk dimension is below its predefined threshold.
* **Escalate to a human reviewer** whenever a dimension presents significant risk, highlighting the specific issue, supporting evidence, and unresolved assumptions.

Engineers no longer need to manually review every AI-generated PR. They focus on the changes that genuinely deserve scrutiny. The objective is not to eliminate human oversight, but to make it proportional to the actual risk of each change.

---

### Initial research direction

Start with coding agents performing complex, reproducible software engineering tasks. Use expected patches, version-controlled intermediate artifacts, automated tests, and independent evaluators to generate multidimensional outcome signals—initially isolating a single high-signal dimension (such as undocumented API behavior or missing specifications) before scaling to full multidimensional PR risk.

Compare three baselines on the same base model:

1. Standard RL (Outcome Judge only)
2. RL + verbalized scalar confidence (Brier score)
3. **Trace-Calibrated RL** (Trace Evaluator + Outcome Judge)

**Central research question:** Can RL teach models to produce reasoning traces from which an independent evaluator can reliably predict actual failures (AUROC/Brier score) without hurting task accuracy—turning the model's reasoning into a faithful, actionable indicator of decision reliability?
