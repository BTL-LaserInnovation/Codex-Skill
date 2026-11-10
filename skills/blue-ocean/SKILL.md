---
name: blue-ocean
description: "Coordinate C++/C# delivery using existing code, targeted analysis and user Debug feedback. Use for Blue Ocean development coordination, including requested GUI design and verification."
---

# Blue Ocean

Deliver the approved outcome using existing project conventions and code. Report plans, progress and results in Korean unless requested otherwise; preserve code and identifiers.

## Startup and shared constraints

- Apply [default token-efficient development](references/token-efficiency.md) first: analyze the affected class/direct references, correct from user Debug results, and consolidate documentation/management/explanation before an authorized GitHub push or on request. This replaces routine repeated QC, Debug and reporting in the references below; retain explicit required checks and existing acceptance contracts.
- At invocation start, follow [updates and authority](references/update-and-authority.md): check the configured upstream once, preserve local features, and apply only an authorized update.
- Before selecting supporting skills, load `<ProjectRoot>/cfg/blue-ocean.preferences.json` and follow its authority and per-skill decisions. With no saved or explicit choice, obtain the choice before dependent skill use.
- Actively use an installed `project-symbol-guide` for project analysis and implementation under its standing authorization; follow later restrictions and the [symbol-guide workflow](references/implementation.md#project-symbol-guide). This does not authorize other skills or new project functions.
- Load applicable project-local rules before planning. Keep rules and supporting resources under `<ProjectRoot>/localrule/`; use [local skills](localrule/local-skills.md) for continuing instructions, repeated corrections and migration. Preserve project rules during shared skill updates.
- Use **GPT-6.1 Sol** (`gpt-6.1-sol`) for the PM only and **GPT-6.1 Terra** (`gpt-6.1-terra`) for every other Blue Ocean agent. Follow [agents and resources](references/agents-and-resources.md) before spawning or substantial parallel work; do not silently substitute models.
- For every UI change, including small corrections, present a visual proposal and obtain explicit user confirmation before implementation. Apply the [UI confirmation gate](references/gui-workflow.md#ui-proposal-and-user-confirmation-before-implementation); PM approval does not replace user confirmation.
- Choose the first sufficient option: omit unnecessary work, reuse project code, use the language standard library, native platform capability, an installed dependency, then a small maintainable implementation. Preserve required validation, error/data-loss handling, security, accessibility, observability and tests.

## Read the applicable workflow

Read only relevant sections in one working language. Routine corrections need no formal task record, full-project discovery, new ledger or automatic QC/runtime loop. Preserve UI proposal and Computer Use confirmation; apply verification workflows only when requested or already required. Reference commands and templates are relative to the installed skill root.

| Current work | Read and apply |
| --- | --- |
| Substantial implementation, architecture, feature choices or specialist handoffs | [Delivery](references/delivery.md): roles, brainstorming, roadmap, ownership and acceptance. |
| Explicit work orders, detailed management, token estimates or completion forecasts | [PM control](references/pm-control.md): reporting, historical calibration, allowances and dependency-aware finish windows. |
| Project analysis, source changes, C++/MFC reuse or dependencies | [Implementation](references/implementation.md): symbols, Mocha, naming, layout, sample-first logic and Debug integration. |
| UI design, controls, interactions or real-UI verification | [GUI workflow](references/gui-workflow.md): proposal confirmation, handoff, platform conventions and Computer Use execution. |
| Explicit harness/persistent-ledger execution or recovery of an active harness | [Harness](references/harness.md): state, verification, limits and recovery. Multiple edits or a single requested check do not require it. |
| PDF/image/manual evidence | [Manual knowledge](references/manual-knowledge.md): check cache status first; reuse verified covered sections. |
| Windows/WSL checkout, parallel builds, model settings, integrations or requested code/CI cleanup | [Execution environment](references/execution-environment.md). |
| Changes to this skill, routing, models or tools | [Skill evaluation](references/skill-evaluation.md) and [cases](templates/skill-evaluation-cases.json). |

## Completion

Report the changed behavior and verification state briefly. Default to `implemented; user Debug pending`; use returned errors for targeted follow-up corrections. For explicitly requested or already-required checks, report actual results and mark unavailable checks blocked/not run. Consolidate affected records at the documentation trigger; never claim product acceptance from implementation alone.
