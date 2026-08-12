---
name: paper-context-layering
description: Manage cross-device paper-writing state files for an ongoing manuscript. Use when initializing, syncing, or recovering the project state across devices, when resuming a specific chapter such as Introduction or Model, or when working with START_HERE.md, handoff.md, context.md, todo.md, archive.md, draft files, or chapter-specific context files.
---

# Paper Context Layering

## Purpose

Manage the paper workflow as a layered memory system.

## File Roles

- Read `START_HERE.md` first. Treat it as the project index.
- Treat `context.md` as the canonical source of truth. Do not edit it unless the user explicitly approves it.
- Use `handoff.md` for current state, decisions, progress, and next actions.
- Use `todo.md` for active tasks and prune stale items regularly.
- Use `archive.md` for brainstorming, arguments, discarded ideas, and recovery notes.
- Use chapter files such as `intro_context.md`, `model_context.md`, or `exp_context.md` as local extensions of `context.md`.
- Treat draft files such as `intro_draft.md` or `model_draft.md` as working backups, not as mandatory recovery files.
- If a chapter file conflicts with `context.md`, follow `context.md`.
- If a reference file is important, record it in `START_HERE.md`.

## Sync Workflow

1. On cross-device startup, read `START_HERE.md` first, then `handoff.md`, then `context.md`.
2. If the user names a target chapter or says to continue a specific part such as `model` or `intro`, read only the relevant chapter context file next, then `todo.md`.
3. Do not proactively read unrelated chapter files, draft files, or `archive.md` when the user is clearly resuming a specific chapter.
4. Read `archive.md` only when historical reasoning, discarded options, or prior internal debate is directly needed.
5. Read draft files only when the user explicitly asks to continue, revise, compare, or recover a draft.
6. After substantive progress, update `handoff.md` and `todo.md`.
7. When an idea is debated or discarded, record it in `archive.md`.
8. When a stable conclusion is reached, keep it in `context.md` only with explicit user approval.

## Chapter-targeted Recovery Order

- If the user wants to continue `model`, use this order:
  `START_HERE.md -> handoff.md -> context.md -> model_context.md -> todo.md`
- If the user wants to continue `intro`, use this order:
  `START_HERE.md -> handoff.md -> context.md -> intro_context.md -> todo.md`
- Apply the same pattern to other chapters:
  `START_HERE.md -> handoff.md -> context.md -> <chapter>_context.md -> todo.md`
- Do not proactively add draft files or `archive.md` to this recovery chain unless the user asks for them or the active chapter context explicitly requires them.

## Discussion Mode

- When the user says things like `放不上台面`, `说点内部的话`, `说点干的`, `我们 argue 一下`, or otherwise signals off-record internal discussion, switch from execution mode to reviewer mode.
- In reviewer mode:
  - prioritize critique, packaging, risk exposure, reviewer reaction, and what should or should not go on stage;
  - discuss internal logic frankly;
  - do not proactively convert the discussion into manuscript wording, active context files, or draft text.
- Leave reviewer mode only when the user explicitly asks to:
  - update files,
  - write正文,
  - 起草,
  - 同步,
  - 落到文中,
  - or otherwise turn the discussion into execution.

## Conflict Rules

- Use `context.md` as the final authority for the paper.
- Use `handoff.md` for current state when `context.md` is silent.
- Use `archive.md` only for historical reasoning.
- Preserve user-authored wording unless the user asks for a rewrite.
