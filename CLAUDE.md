# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a **Claude Code Agent Skill** (not a buildable code project). It teaches Claude to generate structured algorithm-competition editorials (题解) for ICPC/OI/Codeforces/AtCoder/洛谷/蓝桥杯 problems. There is no build system, test framework, linter, or CI — every file is Markdown or JSON. "Working in this repo" means editing the skill's instruction files; CLAUDE.md covers *maintaining the skill*, while `SKILL.md` covers *the skill's behavior* (don't duplicate editorial-writing guidance here).

## Skill architecture (the big picture)

The skill's behavior is split across three files that must stay consistent with each other:

- **`SKILL.md`** — the entry point the harness loads when the skill triggers. Its YAML frontmatter controls runtime behavior: `description` governs when the skill is auto-invoked, `context` declares relevant file types (`*.cpp`/`*.py`/`*.md`), `user-invocable: true` enables `/<name>`. The body defines the mandatory 9-section output structure, the mandatory code-review protocol, and the multi-version decision table. This is the authoritative spec.
- **`references/editorial-template.md`** — the concrete fillable template with `{{...}}` placeholders, referenced as a resource by SKILL.md. It mirrors the 9-section structure, with HTML comments encoding *when* each conditional sub-section appears.
- **`examples/`** — worked editorials the skill is told to read to absorb the user's writing style and tone. These are the de-facto style reference; SKILL.md's "写作风格约束" must stay consistent with how the examples are actually written.

`_user_meta.json` is harness-managed bookkeeping (install source, modification flag) — do not hand-edit it as part of skill changes.

## Critical cross-file invariant

The **multi-version code handling decision table** (scenes A1/A2/B/C/D, defining what goes in §7 Bug分析 / §8 主代码 / §9 替代版本 based on whether the user's code is buggy, AC-able-but-buggy, uniquely valuable, overly complex, or absent) lives in SKILL.md's "多版本代码处理" section. The template in `references/editorial-template.md` has two conditional sub-sections whose HTML-comment guards must match that table exactly:

- `### Bug 分析` (under §7) — guarded "仅场景 A1/A2"
- `### 替代版本` (under §9) — guarded "仅场景 A1/A2/B/C"

**If you add/rename/relabel a scene in SKILL.md's table, update both guard comments in the template.** Editing one file without the other silently breaks the skill — e.g., a scene exists in the table but the template never emits the section it promises, or vice versa. Note also the ordering rule in SKILL.md: within §9, 补充说明 comes before 替代版本.

## Editing guidelines

- The **9-section output order is strict** and is referenced in four places (the `description` frontmatter, the "输出结构" body, the output self-check list, and the template headings). Keep all four in sync when restructuring.
- SKILL.md forbids fabricating metadata (links, time/memory limits) — unknowns use 「待补充」. Preserve this constraint in any edit; the template reinforces it.
- The **code-review protocol is mandatory** before writing §8 code whenever the user provides code, regardless of claimed AC status (scenes A1/A2). Don't relax this in edits.
- When adjusting writing-style rules, check at least one example in `examples/` still conforms — examples are the user's curated style samples and should not contradict the stated constraints.

## Enriching §9 (optional, opportunistic)

The environment exposes problem-bank knowledge-graph MCP tools (`mcp__cpgraph__*`: `search_problems`, `cross_concept_search`, `single_concept_expand`, `get_chunks`, etc.). When the skill runs and §9「补充说明」would benefit — finding classic-problem variants, related problems, or a concept's canonical name — these tools can supply grounded candidates instead of guessing. Not required for every editorial; use when §9 is weak and the topic maps to a known algorithm/data-structure concept.
