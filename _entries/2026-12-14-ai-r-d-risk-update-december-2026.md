---
title: "AI R&D Risk Update — December 2026"
date: 2026-12-14 08:30:42 +0700
section: Research Summary
section_slug: research-summary
description: "Anthropic report dated December 10, 2026"
audio: /audio/2026/12/ai-r-d-risk-update-december-2026.mp3
duration: "8 min 1 sec"
read_time: "6 min"
primary_source: https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf
signal:
  - "Main finding"
  - "What supports the threshold decision"
  - "Operational response"
---
**Anthropic report dated December 10, 2026**

## Main finding

Anthropic says its internal **Model 7 crosses the Responsible Scaling Policy (RSP) v3.4 threshold for “Automated R&D in key domains.”** This means AI-assisted research is substantially accelerating capability progress—not that models can replace its research workforce or autonomously build their successors.

The report is a targeted, off-cycle update to the **August 2026 Risk Report**, not a comprehensive risk assessment. It references the **Alignment Risk Update**, **We Must Pace the Frontier, Part 2**, **Frontier Safety Roadmap**, METR’s October assessment of Anthropic’s research acceleration, and several Claude system cards. Model 7 remains internal, with no public deployment planned.

## What supports the threshold decision

The RSP offers two routes: replacing the entire research staff at costs within a factor of five, or dramatically accelerating AI progress. Anthropic claims only the second. Its interpretation requires both overall progress and progress relative to a present-day, no-AI-assistance counterfactual to reach at least **2×**.

These measure different things: capability progress versus historical rates, and the contribution of AI assistance today. Neither is equivalent to doubling researcher productivity.

The principal quantitative evidence is the **Anthropic Epoch Capabilities Index (AECI)**:

- Estimated slope increase: **2.17×**, with a **95% confidence interval of 1.74×–2.67×**.
- Estimated trend break: around **October 2025**.
- Capability growth: approximately **15 to 33 AECI points annually**.
- Dataset: **500 versions of 206 benchmarks**, fitted using an item response theory model with a logistic link function.

The trend uses internal release dates and frontier-advancing models, including selected early snapshots. AECI incorporates internal evaluations and is not directly comparable with Epoch’s public ECI leaderboard.

Anthropic attributes the initial 2025 acceleration primarily to non-AI advances, but believes AI assistance increasingly sustained it during 2026. Researcher interviews describe faster implementation and experimentation making previously uneconomic ideas worth pursuing. September interviews were roughly consistent with typical speedups around **2× or more**. Human idea generation remained important.

The report also describes recent instances of models autonomously proposing, implementing, and validating production-worthy improvements. These remain a small contributor to overall progress. Exploratory teams of **10 agents** scored approximately **3–7 AECI points** above single agents on recent models; including teams raises the central slope-change estimate to **2.28×**.

Anthropic initially declared the threshold crossed based on expectations before Model 7 finished training. It now considers existing observations sufficient, with Model 7 its first individually designated “highly capable” model under the RSP.

## Operational response

Anthropic describes several concrete changes:

- **Frontier pretraining delay:** Its next major run moves from November 2026 to January 2027, a delay of at least six weeks, potentially longer. Smaller-scale research, experimental or sub-frontier pretraining, and post-training continue.
- **Staff transfers:** Dozens of technical employees have moved into alignment, security, monitoring, and safeguards; more than 100 additional transfers are underway, mostly full-time.
- **Risk approval gates:** Assessments preceded Model 7’s RL run and internal deployment. Responsible Scaling Officer approval is required for substantially more powerful training runs or deployments. Future assessments will extend to pretraining and external deployment.
- **Experimental waiting period:** Newly trained frontier-advancing models face a **14-day wait** before capabilities research, while safety work remains permitted. This did not apply to the models covered here and may change.
- **Independent evaluation:** A METR team has internal access roughly comparable to an employee assessing alignment and control risks.

Security architecture includes highly restricted clusters with additional network and access controls; all Model 7 internal deployments now use them. Anthropic reports fixing over **18,000 internal security issues**, tightening sensitive intellectual-property access, and replacing selected third-party dependencies with internally built software.

Alignment measures include more conservative RL-environment selection, sampled monitoring for reward hacking, red-teaming of monitoring pipelines, and assessment of major algorithmic advances for effects on alignment and monitorability. Internal-agent controls emphasize identification, sandboxing, restricted network access, and monitoring linked to human review.

## Roadmap and governance status

Anthropic reports completing **four of five threshold-related goals**. Security observability met its stated target: all 11 invariants were at least “Mostly in place,” and eight were “Fully or near-fully in place.”

Other results include an inference-verification prototype, text-output signing across nearly all first-party production deployments, and automated jailbreak discovery that matched or beat the best human submission across **24 question-classifier pairs**, winning 23. The Constitution goal was completed and retired in its current form.

Anthropic says it does **not** meet its ambitious industry-wide recommendations, including security roughly aligned with **RAND SL4**. It also says neither competitor-dependent commitment requiring stronger containment arguments currently applies. This off-cycle update itself does not trigger external-review obligations; significantly redacted future full reports covering Model 7 will.

## Risks, caveats, and evidence gaps

Anthropic changes its overall automated-R&D risk assessment from “low” to **“uncertain,”** chiefly because sophisticated actors could steal weights or research advances; it still judges current misalignment risk low, without the strong evidentiary argument it wants. The alignment-monitoring goal remains incomplete, particularly against strategic sabotage and tampering. Acceleration estimates are method-sensitive: retaining excluded early computer-use scores yields **1.78×**, while alternative link functions yield **1.1× or 4.0×**. Benchmark saturation, redacted evidence, uneven interviews, and an unobservable no-AI counterfactual limit attribution. Multi-agent estimates have especially wide uncertainty. Deliberate pacing also makes observed progress an unreliable measure of maximum technically possible acceleration.

**Next check:** Compare the forthcoming full risk report against the unresolved alignment-monitoring goal and January pretraining decision.

<details class="evidence-drawer" markdown="1">
<summary>Evidence note</summary>

The source registry contains one readable HTTP source. No private source fields are rendered.

</details>

## Sources

- [assets.claude.com](https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf)
