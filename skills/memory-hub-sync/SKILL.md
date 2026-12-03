---
name: memory-hub-sync
description: Cross-AI knowledge base protocol and Markdown handoff generator for Shawn's Google Drive AI_Memory_Hub. Use when he asks to save chat takeaways to AI_Memory_Hub or Drive, write a handoff note for Gemini/Claude/ChatGPT/Codex, sync or audit memory files across AIs, or format an iPhone-friendly Markdown memory block. Not for plain remember/forget requests aimed at Claude's own built-in memory.
metadata:
  source: Gemini draft 2026-12-03, AI_Memory_Hub/06_跨AI技能库_Skills
  hub-folder: 00_跨AI协作协议
---

# Memory Hub Sync

## Summary

Manage cross-AI memory persistence and handoff notes aligned with the user's Google Drive AI_Memory_Hub architecture, ensuring model neutrality, strict status tagging, security boundaries, and iPhone-friendly copy-paste formatting.

## When to Use

- Save or distill key decisions, preferences, or task progress from a chat into a standardized Markdown document (`YYYY-MM-DD_主题_来源模型.md`) for AI_Memory_Hub.
- Prepare a cross-AI handoff brief so Claude, ChatGPT, or Codex can pick up a multi-step project without repeating context.
- Audit existing memory files for duplicates, outdated facts, or cross-model conflicts before user-approved updates.
- Format reusable prompts, instructions, or memory entries for clean single-block copying on mobile devices.

## Trigger Boundaries

| Request | Goes to |
|---|---|
| "存到 Memory Hub / 写个交接给 Codex / 整理成 Drive 里的 md" | **memory-hub-sync** |
| "记住 X / 忘掉 Y / 你记得我什么" with no mention of Drive or other AIs | Claude's own built-in memory - not this skill |
| Importing another assistant's memory export into Claude's memory | **import-memory** |
| Mechanics of creating or editing a Google Doc/Sheet/Slides file | **google-workspace** - this skill decides *what and where*, that one decides *how* |
| A new Claude doc/report the user wants to keep in Claude | **docs** |

If a request fits both this skill and Claude's own memory (e.g. "remember this and also put it in the Hub"), do both, and keep the two separate: Claude's memory follows its own privacy rules regardless of what this skill allows.

## Steps

1. **Enforce model neutrality and data ownership:** Treat Google Drive AI_Memory_Hub as the single source of truth owned by the user. Never declare any single AI as the permanent primary model or overwrite another model's verified conclusions without user confirmation.
2. **Route content to the four-tier lifecycle structure:**
   - Enduring personal rules and constraints → `00_核心记忆` candidates, marked `[待核实]` until approved.
   - Active project milestones → `01_当前任务`.
   - Standalone plans or deep dives → `YYYY-MM-DD_主题_来源模型.md` under the relevant domain folder (01 to 05).
   - Transient insights → `90_随手记录与灵感/YYYY-MM_随手记录`; superseded items → `99_历史归档`.
3. **Apply strict status tags and evidence labels:** Tag every memory entry with `[已确认]`, `[待核实]`, or `[已修正]`. Clearly separate verified facts from estimates or model suggestions.
4. **Format for iPhone copy-paste:** Output handoff notes and memory blocks as clean, contiguous Markdown blocks without blank lines between list items or decorative dividers, so the user can select and copy them cleanly on iOS.
5. **Enforce confidentiality red lines:** Strip out unannounced Worldpay internal product docs, real merchant data (真实商户数据), production configs, API keys, passwords, and personal ID or account numbers before writing or sharing.

## Gotchas

- Never silently delete or overwrite existing entries recorded by another AI; flag conflicts explicitly for user resolution.
- Never promote unverified AI suggestions directly to `[已确认]` core memory without explicit user sign-off.
- Cloud connectors (Claude's Drive connector included) can usually only edit files they created; when an existing Hub file can't be edited, write a clean standalone dated `.md` alongside it and tell the user which file needs a manual merge.
- Google Docs converts a pasted `---` frontmatter fence into a horizontal rule and `name:` lines into headings. When a Hub file is meant to become a SKILL.md, store it as a plain `.md`/`.txt` upload, or repair the frontmatter when syncing to xyt3588/skills.
