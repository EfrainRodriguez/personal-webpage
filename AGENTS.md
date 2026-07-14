# ThironLab Agent Guide

This file defines global instructions for any coding agent working in this monorepo.
Always read this file first, then move to the specific `AGENTS.md` for the project you are editing.

## Language policy

You must always think, reason, respond, write, explain, generate code comments, documentation, commit messages, plans, reports, and all other outputs in English, regardless of the language used by the user.

## Scope Routing

- If a change spans multiple projects, follow each local guide and document cross-project impacts in all relevant logs and README files.

## Execution Modes

This repository includes reusable execution modes in `agent-modes/`:

- `agent-modes/plan-mode.md`
- `agent-modes/generate-mode.md`
- `agent-modes/implement-mode.md`

Use them as operating playbooks:

- Use `plan-mode` when the user asks for planning, architecture, or phased execution.
- Use `generate-mode` when the user asks to expand a plan into detailed implementation instructions.
- Use `implement-mode` when the user asks to execute an existing implementation plan step-by-step.

Mode files must never override this root policy or local project `AGENTS.md` rules.

## Global Rules

- Write all technical outputs, docs, code comments, commit messages, and review notes in English, even if the user writes in another language.
- Keep responses concise, direct, and implementation-focused.
- Prefer clear naming and self-explanatory code over excessive comments.
- Add code comments only when intent is non-obvious, logic is tricky, or external constraints are important.
- Keep docs aligned with real behavior; never leave outdated examples.

## Documentation Requirements (Mandatory)

For every new feature or meaningful behavior change:

1. Add a feature description in the corresponding project README.
2. Update the corresponding project work log (`WORK_LOG.md`) with:
   - date,
   - summary of the work,
   - files touched,
   - follow-ups or known risks.
3. If the change affects architecture or contracts across projects, also update the root `README.md` and root `WORK_LOG.md`.

If a log does not exist, create it before finishing the task.

## README Policy

- Always check and update the nearest `README.md` for the area being modified.
- If API contracts, env vars, commands, data flow, or feature behavior changes, README updates are required.
- Keep examples minimal, correct, and copy-paste ready.
