---
title: "Hermes Agent 1.0 + Qwen 4: Match Made in Heaven (Hermes' Biggest Update)"
date: 2026-12-10 19:42:03 +0700
section: Research Summary
section_slug: research-summary
description: "The video presents Hermes Agent 1.0 with Qwen 4 as a fast local automation stack: Qwen supplies reasoning, while Hermes adds file access, command execution, web research, persistent memory, reusable skills, scheduled “routines,” and..."
read_time: "5 min"
primary_source: https://www.youtube.com/watch?v=ooJ7-I9b210
youtube_id: ooJ7-I9b210
signal:
  - "The video presents Hermes Agent 1.0 with Qwen 4 as a fast local automation stack: Qwen supplies reasoning, while Hermes adds file access, command execution, web research, persistent memory, reusable skills, scheduled “routines,” and Telegram access."
  - "Hermes is described as free, open-source software from Nous Research that supports local models, cloud models, and separate expert profiles."
  - "Leaves beta, with roughly 3,300 bugs and requests closed since the previous major release."
---
## Overview
The video presents **Hermes Agent 1.0 with Qwen 4** as a fast local automation stack: Qwen supplies reasoning, while Hermes adds file access, command execution, web research, persistent memory, reusable skills, scheduled “routines,” and Telegram access. Hermes is described as free, open-source software from Nous Research that supports local models, cloud models, and separate expert profiles.

## What changes in Hermes 1.0
- Leaves beta, with roughly **3,300 bugs and requests closed** since the previous major release.
- Introduces a left-sidebar interface, optional classic layout, and startup with the computer by default.
- Routines produce notifications and replyable results; the presenter says the **inbox is available only in classic layout**.
- Simplifies onboarding and includes a free trial of Nous’s model.
- Adds automatic cloud-machine discovery, easier cloud migration, and optional access from a cloud agent to local files.
- Claims smarter caching saves approximately **15% on cloud-model bills** and reduces request overhead by about **2,600 tokens**.

## Hardware and runtime details
| Runtime | Video’s stated requirements and guidance |
|---|---|
| **Splash, Mac** | M3 or newer, **32 GB RAM**, macOS **26.4+**. Qwen 4 download is about **32 GB**, with approximately **23 GB** runtime memory; an SSD-resident lookup table and smaller helper model support acceleration. Context is selected according to available memory. `splash hermes` creates the Hermes profile. |
| **oMLX, Mac** | Presented as an alternative for M1/M2 or machines with **24 GB RAM or less**. The video specifies an **MTP** model variant, **lightning MTP** enabled, and **SSD n-gram offload** enabled. Hermes connects through a custom endpoint using **chat completions** mode. |
| **Strata, PC** | Build choices are **compact** for 12 GB GPU memory, **balance** for 24 GB, and **ultra** for 32 GB. **drafting** should show **MTP**; Nvidia also offers **DFlash**. AMD and Intel packages are mentioned. `strata connect hermes --write` configures integration; `strata connect hermes --check` tests it. |
| **Hosted Hermes** | The sponsored Hostinger example uses **VM 2**, two processors and **6 GB RAM**. It has no GPU for local Qwen 4 inference and instead uses cloud-model credits or a connected subscription. |

## Performance and configuration
On the presenter’s **MacBook Pro M5 Max**, Qwen 4 reportedly reaches approximately **170 tokens/second without acceleration**, **360 tokens/second on code with Splash**, and **230 tokens/second inside Hermes with tools enabled**. Speculative drafting guesses multiple tokens for verification together; predictable code benefits most. PC MTP reportedly improves speed by up to **1.5×**.

Important settings described in the video:
- **Context window:** at least **64,000 tokens**, ideally **128K+**, in the Mac discussion; the PC section instead calls **128000** the minimum.
- **Thinking effort:** Hermes **medium** maps to Qwen 4 **high** through Splash. The presenter favors **extra high** with sufficient thinking budget.
- **Reply limit:** separate from context capacity; Splash reportedly defaults to **32,000 tokens**, while the presenter suggests **128,000+** to avoid truncating long reasoning.
- **Looping:** the video attributes warnings about **low** thinking effort to Qwen’s model card. It suggests **high** or **extra high**, with a **presence penalty of 1** if repetition persists, not higher.
- **Cloud fallback:** leaving **fallback model** empty avoids a configured cloud fallback.
- **Availability:** Splash reportedly releases the model after **10 minutes** idle; **idle release off** keeps it loaded at the expense of memory. Local routines still depend on the computer remaining awake.
- **Approvals:** the presenter emphasizes approvals for unfamiliar models and notes that unattended routines cannot rely on someone answering prompts.

## Demonstrated uses
Examples include remembering business pricing across chats, organizing eight PDF invoices into four client folders with totals, saving that workflow as a Markdown skill plus a script, reusing it on new invoices, researching booking-tool prices, and creating linked weekday news briefings. **DuckDuckGo** is described as the default free search option; **Firecrawl** is an alternative requiring an API key.

## Caveats
This is a **sponsored tutorial with presenter-reported tests**, not an independently validated benchmark. It references the **Artificial Analysis Intelligence Index**, **Qwen’s model card**, and **Strata’s guide**, but provides no inspectable benchmark methodology or exact model build in the transcript. Context-minimum guidance is inconsistent; knowledge accuracy is acknowledged as weaker than agentic performance. Claims of zero cost, complete locality, and repeatable skill quality need qualification when web tools, cloud fallbacks, subscriptions, or autonomous file operations are involved.

**Next check:** Compare the exact Qwen 4 build and runtime requirements with Bumblebee’s hardware and existing Control API integration.

<details class="evidence-drawer" markdown="1">
<summary>Evidence note</summary>

The source registry contains one readable HTTP source. No private source fields are rendered.

</details>

## Sources

- [Hermes Agent 1.0 + Qwen 4: Match Made in Heaven (Hermes' Biggest Update)](https://www.youtube.com/watch?v=ooJ7-I9b210)
