---
title: "Seedance Goes VR & ByteDance Drops a Vision Pro Killer!"
date: 2026-12-03 08:18:10 +0700
section: Research Summary
section_slug: research-summary
description: "Hardware: Pico Space Pro VR headset, formerly Project Swan"
audio: /audio/2026/12/seedance-goes-vr-bytedance-drops-a-vision-pro-killer.mp3
duration: "4 min 19 sec"
read_time: "3 min"
primary_source: https://www.youtube.com/watch?v=sFlaQb9MKao
youtube_id: sFlaQb9MKao
signal:
  - "Product Overview"
  - "Hardware Architecture & Specifications"
  - "AI Model Architecture: Seance Space"
---
## Product Overview
* **Hardware:** Pico Space Pro (VR headset, formerly Project Swan)
* **AI Model:** Seance Space (VR video generation model, built on Cance 2.5)
* **Developer:** Bite Dance
* **Status:** Launched in China; FCC certified; overseas release scheduled for 2027 (rumored late Q1)

## Hardware Architecture & Specifications
* **Weight Distribution:** 264g (~0.58 lb) total. Battery and dual processors relocated to an external "pocket puck" connected via a 100 Gbps fiber optic cable. Only displays, lenses, and cameras remain on the headset.
* **Display:** Micro OLED panels at 3,840x3,520 pixels per eye (27.3M total pixels). 105° field of view.
* **Compute:** Snapdragon Elite chip + custom Luna processor housed in the puck. Target latency: &lt;10ms.
* **Sensors & Tracking:** 13 sensors, 12 cameras, LiDAR scanner. 1ms eye-tracked autofocus.
* **Pass-Through:** ~8ms latency (real-world passthrough via cameras).
* **OS & Software:** Pico OS 6. Includes Linux subsystem and Bite Dance's coding agent for "spatial vibe coding." Supports uncompressed DisplayPort, PC VR, multi-3D app multitasking, and 3-screen Mac/PC virtual desktop. Full face tracking verified in VRChat.

## AI Model Architecture: Seance Space
* **Base Model:** Cance 2.5 (50 references, 32nd generation).
* **Data Policy:** Hard no-distillation rule. Zero synthetic AI data in training set. Budget estimated in tens of millions USD.
* **Output Resolution:** 180° VR video with true left-right stereoscopic 3D at 8K per eye (~16K equivalent pixel density).
* **Rendering Pipeline:** 
  * Generates a 14,000x400x7,200 stereo master.
  * Uses foveated projection: maintains 100% pixel density at gaze point; compresses peripheral edges 2:1 vertically.
  * Processes ~50% less data outside the foveal region to accommodate mobile Snapdragon decoding.
* **Experience Type:** Passive 3D VR video. Not a real-time interactive world model.

## Software Ecosystem & Licensing
* **Consumer App:** Pico Story (voice-prompted 3D world generation, room scanning/morphing).
* **Creator App:** Pico Story Studio (desktop, node-based canvas, multi-user omni mode).
* **IP Strategy:** Strict licensing enforcement. Showcased Steven Chow's *King of Comedy* under official agreement. Announced deals for *Black Mirror*, *Project Hail Mary*, *The Three Body Problem*, *Dungeons & Dragons*, and *Planet Earth 3*.

## Pricing & Availability
* **China Launch:** ~$2,400 USD retail (~$2,000 USD intro sale including controllers, belt chip, accessories). Sold out day one.
* **US/Global:** No official US release date. FCC passed. Overseas rollout targeted for 2027.
* **Supply Chain:** Meta's new VR glasses reportedly manufactured at the same Goertek facility using identical microLED screens.

## Operational Notes & Risks
* **Hardware Constraints:** External puck requires significant pocket space; fiber optic tether limits untethered mobility.
* **AI Limitations:** Seance Space generates pre-rendered passive video; does not support real-time

<details class="evidence-drawer" markdown="1">
<summary>Evidence note</summary>

The source registry contains one readable HTTP source. No private source fields are rendered.

</details>

## Sources

- [Seedance Goes VR & ByteDance Drops a Vision Pro Killer!](https://www.youtube.com/watch?v=sFlaQb9MKao)
