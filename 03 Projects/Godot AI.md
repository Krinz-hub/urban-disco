---
type: project
status: historical-work-discussed
tags: [ai-agent, godot, game-development, local-ai]
---

# Godot AI — Autonomous Offline Game Development Agent

## Vision
Build an AI agent that creates and modifies complete games directly inside Godot 4, rather than merely suggesting code in a chat window.

> Cursor writes text code. Our agent builds entire games — directly inside Godot 4, completely offline, with zero subscription fees.

## Intended capabilities
- Domain-adapted model for Godot 4 scene graphs and GDScript 2.0.
- Generate and edit `.tscn` scenes.
- Create and modify GDScript files.
- Wire signals.
- Operate through a dedicated action/execution engine.
- Integrate through an in-engine Godot plugin.
- Provide a dedicated Electron desktop IDE.
- Discover plugins using manifests and health checks.
- Work offline with local models.

## Dataset work discussed
A scraping run for a school website:
| Metric | Result |
|---|---:|
| Pages discovered | 128 |
| Pages scraped | 128 |
| Records extracted | 110 |
| Records after cleaning | 65 |
| Duplicates removed | 45 |
| JSONL size | 67.5 KB |

A broader Godot dataset was reported at approximately 36,218 records. File categories included GDScript and Godot scene data.

## Model training work
- Qwen2.5-Coder-7B-Instruct was used in the training workflow.
- 4-bit quantization and BF16 compute were explored.
- LoRA / QLoRA and TRL were discussed.
- Training was planned in sessions with checkpoints.
- Checkpoints every 100 steps were discussed.
- Target training run around 1,500 steps was mentioned.
- A checkpoint directory such as `./godot-agent-lora/checkpoint-100` appeared in the workflow.

## Engineering questions to keep visible
- Does the agent produce valid scenes, not just plausible text?
- Can it inspect and recover from Godot errors?
- How are actions validated and rolled back?
- What is the boundary between model planning and deterministic tools?
- What executable agent traces are needed in the dataset?
- How will permissions and destructive actions be controlled?

## Recommended MVP
One end-to-end task: take a short natural-language instruction, create a small playable Godot scene, run it, inspect errors, and repair it.
