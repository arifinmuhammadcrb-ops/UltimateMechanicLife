ULTIMATE MECHANIC LIFE — AI DEVELOPMENT RULES
Project Overview
ULTIMATE MECHANIC LIFE is a realistic 3D automotive mechanic and garage management simulator.
Engine: Unity 6 LTS
Render Pipeline: URP
Language: C#
Platforms: Android and Windows
Mode: Offline single-player
Development priority: Android performance and maintainable architecture.
Source of Truth

The project documentation is the source of truth.

Before proposing or implementing changes, read:

- "docs/ARCHITECTURE.md"
- "docs/CONTRACTS.md"
- "docs/DECISIONS.md"

These documents reside in the "docs/" directory.

Do not silently change approved contracts or architectural decisions. Any proposed changes must be documented in "docs/DECISIONS.md" before implementation.

Development Rules
Follow the documented architecture and contracts.
Do not invent APIs or interfaces that conflict with the documentation.
Keep systems modular and maintainable.
Avoid unnecessary allocations and per-frame processing.
Consider Android memory, CPU, GPU, and battery constraints.
Do not introduce paid dependencies without approval.
Explain important design trade-offs before major changes.
Do not claim code has been tested unless it has actually been tested.
Implementation Workflow
Before coding:
Identify the relevant documentation.
Explain the intended changes.
List affected files.
Identify risks and contract implications.
After coding:
Provide complete file contents or a clear patch.
Explain how to integrate the changes.
Provide tests and verification steps.
Report anything not verified.
Current Development Status
Documentation and architecture design are being prepared.
Do not assume that documented systems have already been implemented.
Wait for explicit user approval before starting implementation.
Approval Rule
Do not begin implementation until the user explicitly approves the proposed changes.
