# Default token-efficient development

Apply this workflow before selecting other Blue Ocean references. It replaces the routine full-analysis, repeated QC/Debug and per-edit reporting requirements in those references. Apply the same scope and documentation timing when using supporting symbol/diagram/library skills; do not load them merely to maintain records. Explicit user requests and mandatory higher-priority/project checks still apply. Preserve UI proposal confirmation, existing authorization and accurate verification status.

## Analyze the affected code

- Start from the requested file, error location or owning class. Read the relevant declaration and implementation, then only the types/functions actually used from its direct includes (`using`/imports for C#), base classes and direct callers needed to understand the change. An include does not authorize reading its entire dependency tree.
- Use an existing symbol/diagram index as a locator. Verify promising entries against current source; do not rebuild the catalog or diagram before each edit. Keep affected paths/symbols in working context and consolidate persistent records at the documentation trigger below.
- Search named files/directories with literal `rg -n -F`, or locate files with `rg --files -g`. Prefer file names and bounded excerpts over whole-file dumps. Exclude generated/build/vendor output unless the error points there. Narrow or page truncated output instead of repeating the broad query.
- Expand one dependency/call edge at a time only when a concrete unresolved symbol, shared contract, error or changed interface requires it. Search references to that interface when necessary. Broader impact does not automatically require whole-repository analysis.
- Analyze the whole project only for an explicit whole-project request, a demonstrated cross-project impact that narrower searches cannot resolve, or an unavailable starting location after bounded discovery. State the reason once and stop expanding when the required contract is understood. Never infer symbol absence from a limited search.

## Correct from user Debug results

For ordinary implementation, inspect the changed diff for obvious mistakes once; do not automatically create a separate consistency review, independent QC agent, build, Debug run or regression suite on every edit. Deliver the patch with `implemented; user Debug pending` and a brief verification action. This is implementation completion, not verified product acceptance.

After the user runs Debug, use the returned error message, file/line and relevant stack/log excerpt as the next correction input. Ask only for missing evidence needed to locate the fault; omit full logs/source uploads when a short excerpt suffices. Group repeated diagnostics by root cause, fix the implicated class/direct contracts, then return the correction for the next user run. Do not perform speculative cleanup of unrelated warnings or repeat the same analysis without new evidence.

Run agent-side checks when the user requests them or an applicable higher-priority/project requirement demands them. Select the smallest check that answers that requirement; broaden only for new failures or changed shared behavior. Existing explicit acceptance contracts remain in force; do not silently remove harness gates, relabel failed checks as passed, or reset state. If a user asks to change an existing contract to deferred verification, preserve the evidence/history and revise that contract explicitly. No runtime evidence means runtime verification remains pending.

## Consolidate documentation at the end

During edits, keep only the facts needed to continue: target, changed paths/symbols, unresolved issue and next action. Reuse current context and `git diff`; do not repeatedly generate roadmaps, PM estimates/tables, architecture/symbol documents, progress ledgers, detailed explanations or identical completion summaries. Brief progress messages and necessary approval questions still apply. Preserve a small recovery note only when session handoff or loss of context requires it; never store raw transcripts as a substitute.

Consolidate affected documentation, task-management records and the final explanation once, immediately before an authorized GitHub push or when the user requests them. Use the final diff and actual user Debug results; update only affected records and retain unknown/pending verification. A push request does not imply a whole-project scan or test run. This timing rule does not authorize commit/push, and ordinary edits do not require a push. Do not defer a document edit that is itself the requested deliverable, required license/configuration changes, or records needed to operate an already-active harness.

## Avoid repeated context and coordination

- Load only the applicable reference section, in one working language. Do not load both translations or every supporting skill by default. Reuse unchanged source excerpts while their revision remains current; re-read affected portions after user/agent edits.
- Batch independent narrow reads/searches. Keep mutations and dependent queries sequential. Stop discovery once the location and contract needed for the patch are known.
- Prefer one agent for routine changes. Delegate only an independently useful bounded task whose expected saving outweighs duplicated context and coordination, within available authorization. Give that worker paths, relevant excerpts, a concrete output and stop condition; request findings/diff, not a repeated project narrative. Independent QC is conditional on an explicit verification task or existing required gate.
- Keep replies to changed behavior, verification state and next required action. Produce detailed rationale, alternatives, forecasts and token tables when requested or needed for a material decision. Never manufacture usage counters or claim a reduction percentage without comparable measurements.

## Evidence and measurement

The requested workflow policy above comes from the user. The following public sources inform the additional context-management techniques; they do not establish that deferring Debug improves correctness. Consult these sources only when researching/updating the policy, not on every project task. Checked 2026-11-10.

- [OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills): progressive disclosure loads skill metadata before instructions and supporting resources. Application here: small entrypoint, conditional references, no duplicate translation reads.
- [OpenAI: Prompting](https://learn.chatgpt.com/docs/prompting): supply task-relevant context, use the affected function/file and nearest caller, and specify the smallest relevant test suite. Application here: targeted source/error context and bounded checks when required.
- [OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching): reusable context can reduce repeated processing cost; compaction can reduce cache reuse. Application here: avoid unnecessary context churn, but never retain irrelevant text just for cache hits. API cache controls are not assumed available in the Codex client.

Compare like tasks using the provider's actual input, cached-input and output counters, tool/agent call counts and rework after user Debug. Cached input can be a subset of input: do not add it twice. Keep total processed volume, uncached input/output and billed cost distinct; a high cache ratio does not prove low total use. Include later correction work in any savings comparison. Without comparable telemetry, report savings as unmeasured.
