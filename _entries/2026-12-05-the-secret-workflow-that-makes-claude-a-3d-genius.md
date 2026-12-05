---
title: "The Secret Workflow That Makes Claude a 3D Genius"
date: 2026-12-05 09:30:59 +0700
section: Research Summary
section_slug: research-summary
description: "The video presents a six-step workflow for building detailed 3D assets with Claude Code, then adapting them into interactive websites."
audio: /audio/2026/12/the-secret-workflow-that-makes-claude-a-3d-genius.mp3
duration: "3 min 5 sec"
read_time: "4 min"
primary_source: https://www.youtube.com/watch?v=H5YzNSF2j0U
youtube_id: H5YzNSF2j0U
signal:
  - "The video presents a six-step workflow for building detailed 3D assets with Claude Code, then adapting them into interactive websites."
  - "Its central lesson is that measurable specifications, parallel builders, and independent verification—not one-shot prompting—drive quality."
  - "Establish references: Gather inspiration and generate concept-image galleries using Higgs Field MCP."
---
## Claude → Blender → Three.js workflow

The video presents a six-step workflow for building detailed 3D assets with Claude Code, then adapting them into interactive websites. Its central lesson is that **measurable specifications, parallel builders, and independent verification—not one-shot prompting—drive quality**.

### Workflow and architecture
1. **Establish references:** Gather inspiration and generate concept-image galleries using Higgs Field MCP. Favor designs that can be decomposed into measurable parts. The example develops a twin-engine, open-spine aircraft concept.
2. **Create a parts specification:** Generate flat views, then write `parts.json` with each section’s axial position, radii or dimensions in meters, material count, attachment relationships, and bounding envelope. Resolve conflicting views explicitly. A separate agent checks arithmetic, envelope fit, and overlap before construction.
3. **Build in parallel:** The presenter prefers Blender Python scripts over Blender MCP, describing them as faster. An orchestrator identified in the transcript as “Fable 5.2” directs six “Opus 5.5” sub-agents, each responsible for an engine section and corresponding Python file derived from `parts.json`.
4. **Verify independently:** Across the project, 28 “blind” judges use separate contexts to inspect code and geometry against the specification and compare screenshots with reference imagery. They identify intersections, floating components, and visual shortcomings, then send builders back for revisions.
5. **Render:** Add lighting, flames, and effects. Higgs Field MCP’s GPU picker and Blender Studio provide cloud resources when local hardware is insufficient or faster rendering is wanted.
6. **Adapt for browsers:** Reduce geometric complexity for Three.js rather than transferring the full Blender asset unchanged. The video compares roughly 3-million-triangle Blender geometry with a roughly 2-million-triangle heavy web version and a lighter alternative.

### Requirements and demonstrated result
The stated toolchain is Claude Code, **Blender 5.2**, a Blender skill package, Three.js, and Higgs Field MCP for image generation and cloud compute. The presenter also references a skill and GitHub repository for the web conversion, without identifying their URLs in the transcript.

The resulting fictional engine-company website combines a rendered Blender hero video and parallax with interactive Three.js zooming, section/blueprint/part views, an exploded engine, and selectable component information.

### Reported scale and cost
- **Per engine:** 252 parts and approximately 3 million triangles.
- **Full jet scene:** 6.7 million triangles, 650 objects, 109 materials.
- **Claude usage:** Estimated equivalent API cost of **$776**, or approximately **20% of weekly usage on Claude Max 20**.
- **Cloud compute:** Approximately **2,900 Higgs Field credits** overall; one rendering allocation used eight boxes for slightly over an hour at just under 700 credits, despite the presenter having a desktop 5090.

**Caveats:** These are presenter-reported results, not independent benchmarks. The transcript leaves model/tool naming uncertain, does not specify export formats or mesh-reduction techniques, and provides no browser frame-rate, load-time, or mobile measurements. Independent-context AI judging is useful feedback, not proof of geometric correctness or professional quality.

**Next check:** Compare the heavy and light Three.js variants’ measured browser performance and visual fidelity on target devices.

<details class="evidence-drawer" markdown="1">
<summary>Evidence note</summary>

The source registry contains one readable HTTP source. No private source fields are rendered.

</details>

## Sources

- [The Secret Workflow That Makes Claude a 3D Genius](https://www.youtube.com/watch?v=H5YzNSF2j0U)
