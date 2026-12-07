---
title: "Introducing MedGemma 2: our most advanced open model for healthcare"
date: 2026-12-07 09:14:13 +0700
section: Research Summary
section_slug: research-summary
description: "This is a product announcement by Daniel Golden Engineering Manager, Google Research . It announces the release of MedGemma 2, described as Google's most advanced open model for health AI developers, built on Gemma 4."
audio: /audio/2026/12/introducing-medgemma-2-our-most-advanced-open-model-for-healthcare.mp3
duration: "3 min 27 sec"
read_time: "3 min"
primary_source: https://blog.google/innovation-and-ai/technology/health/medgemma-2/
signal:
  - "This is a product announcement by Daniel Golden Engineering Manager, Google Research ."
  - "It announces the release of MedGemma 2, described as Google's most advanced open model for health AI developers, built on Gemma 4."
  - "MedGemma 2 26B MoE : Mixture-of-Experts architecture activating only 4B parameters during inference."
---
## MedGemma 2 Release Announcement — December 3, 2026

This is a product announcement by Daniel Golden (Engineering Manager, Google Research). It announces the release of MedGemma 2, described as Google's most advanced open model for health AI developers, built on Gemma 4.

**Model variants and architecture:**
- **MedGemma 2 26B (MoE):** Mixture-of-Experts architecture activating only 4B parameters during inference. Targets server and local hosting with reasoning, summarization, imaging, and tool-use capabilities.
- **MedGemma 2 E4B:** Optimized for on-device deployment (phones, tablets, laptops) with low memory footprint for fully offline mobile use at the point of care.

**Native tool-use capabilities:**
- Query and reason over electronic health records via FHIR.
- Generate code for evaluating clinical scores based on institutional guidelines, runnable in the developer's own secure environment.
- Search medical literature (e.g., PubMed) or hospital care protocols and cite source passages for clinician verification.
- Recognize when additional information is needed and call appropriate tools.

**Distribution:** Available on Hugging Face, LiteRT-LM, llama.cpp, Ollama, Unsloth, MLX, and other third-party ecosystems. Google Cloud customers can deploy via the Gemini platform. LiteRT-LM checkpoints for E4B are on Hugging Face.

**Context cited:** The announcement references the original MedGemma release in 2025, over 10 million downloads and 1,000+ derivative models in the intervening period, and a foundational research paper published in Nature Medicine. It names real-world deployments: Jacaranda Health's PROMPTS platform in Tanzania (two-way SMS maternal health guidance in local languages) and AIIMS New Delhi (outpatient triage and dermatology screening applications).

**Key caveats:** The announcement is designed for clinician oversight — applications built on MedGemma 2 are intended to assist clinicians, not replace them. Every health system has its own guidelines, languages, hardware limits, and privacy rules, so developers must adapt and validate tools for their specific clinical setting. The post does not detail benchmark results, training data composition, or safety evaluations beyond referencing the Nature Medicine paper.

<details class="evidence-drawer" markdown="1">
<summary>Evidence note</summary>

The source registry contains one readable HTTP source. No private source fields are rendered.

</details>

## Sources

- [Introducing MedGemma 2: our most advanced open model for healthcare](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
