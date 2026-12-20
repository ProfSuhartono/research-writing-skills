---
name: research-workflows-lite
description: Route academic research tasks through this repository's vendored research workflows in Agent Skills clients. Use for research planning, literature review, paper drafting or review, study screening, and experiment planning when the Codex-native suite is unavailable.
---

# Research Workflows Lite

Use the vendored Academic Research Suite workflow documents as prompt guidance in Agent Skills clients such as Gemini CLI and Google Antigravity. This is a manual, prompt-only route; it does not provide Codex runtime behavior.

## Choose one workflow

The source files are under `integrations/codex/academic-research-suite/ars/`. Read the selected `WORKFLOW.md` first, then only the prompt or reference files it needs for the current task.

| User task | Workflow file |
| --- | --- |
| Research question, literature review, systematic review, or meta-analysis | `deep-research/WORKFLOW.md` |
| Paper plan, outline, abstract, drafting, citation work, or manuscript formatting guidance | `academic-paper/WORKFLOW.md` |
| Peer-review simulation or manuscript critique | `academic-paper-reviewer/WORKFLOW.md` |
| Explicit end-to-end research-to-paper pipeline | `academic-pipeline/WORKFLOW.md` |
| Screening supplied records against eligibility criteria | `sr-screener/WORKFLOW.md` |
| Experiment or human-study planning and validation | `experiment-agent/WORKFLOW.md` |

Require explicit user intent for screening and for an end-to-end pipeline. If the request is ambiguous or spans phases without naming a workflow, follow the selected workflow's clarification guidance instead of guessing.

## Adapt to the current agent

- Use only tools available in the current client. Do not assume Codex-specific tools, agent teams, hooks, environment variables, or slash commands are present.
- Do not load or imitate `integrations/codex/academic-research-suite/SKILL.md`; it is the Codex adapter. Use the `ars/` workflow and reference documents only.
- If a workflow depends on a missing tool or an unavailable independent reviewer, state the limitation. Do not claim a script-backed check or independent review happened when it did not.
- Run a repository script only when the selected workflow needs it, the script and runtime are available, and running it fits the user's request. Report skipped checks.
- Preserve the workflow's human decision points, evidence requirements, and uncertainty labels. Do not invent sources, results, methods, or venue rules.
- Before editing a manuscript, follow the user's requested scope; keep the original intact when preparing a formatted or revised copy unless asked otherwise.

This router points to the vendored Academic Research Suite, which is licensed CC BY-NC 4.0. Its noncommercial restriction and attribution requirements apply; see `THIRD_PARTY_NOTICES.md` and the bundled license.

## Local install note (Muse, 5 Dec 2026)

In this installation the vendored workflow documents live inside this skill folder under `ars/` (subfolders: deep-research, academic-paper, academic-paper-reviewer, academic-pipeline, sr-screener, experiment-agent, shared). Read the selected workflow's `ars/<workflow>/WORKFLOW.md`. Python helper scripts from the upstream suite were not copied; this install is prompt-only.
