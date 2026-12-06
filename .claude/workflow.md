# Workflow config — Dev-Nika-Workflow

Project config for the Dev-Nika-Workflow plugin. Every Dev-Nika-Workflow skill reads this file first. Keep the section headings as they are; the skills look them up by name. Write "none" for a section that does not apply instead of deleting it.

This repository is the plugin's own source. Here the Markdown under `plugins/**` is the product: skill, agent, reference and template files are treated as code, not docs.

## Project

- Name: Dev-Nika-Workflow
- One-line description: A Claude Code plugin (and its marketplace) that runs a role-separated development workflow — lead, planner, implementer, reviewer, QA — for teams using Claude Code sessions.
- Main checkout path: C:/Zulfan Ahmadi/Code Project/dev-flow
- Instruction files sessions must also read: README.md, ADOPT.md, plugins/dev-nika-workflow/README.md

## Languages

- Docs (plans, reviews, decision records, status files): English
- Chat with the user: English
- User-facing UI copy: English (skill text, README, the wording of skill prompts and reports)
- Technical identifiers (tables, columns, types, endpoints): English (skill names, frontmatter fields, file names)
- Glossary of locked domain terms: none (role names and statuses are defined in plugins/dev-nika-workflow/references/workflow-rules.md)

## Branches

- Integration branch: main
- Main branch: main
- Worktree dir: .claude/worktrees/
- Branch pattern for implementer: claude/plan-NNN-slug
- Branch pattern for reviewer: claude/review-NNN-rK
- Docs-only paths (a branch touching only these may be fast-forwarded by a session): docs/**
- Build/merge notes: README.md, ADOPT.md and everything under plugins/** and .claude-plugin/** are product files, not docs-only; branches touching them are merged by the user.

## Docs locations

Write "none" for any the project does not have; the skills skip the matching step.

- Plans dir: docs/plans/
- Reviews dir: docs/reviews/
- Plan template: plugin default (plugins/dev-nika-workflow/templates/plan-template.md)
- Review template: plugin default (plugins/dev-nika-workflow/templates/review-template.md)
- Decision record (ADR) index: docs/decisions/README.md
- Decision record dir and naming: docs/decisions/ADR-NNN-slug.md
- Requirements (PRD) location: none (requirements live in each plan)
- Contract files the implementer must not edit: plugins/dev-nika-workflow/references/workflow-rules.md, plugins/dev-nika-workflow/templates/*.md, plugins/dev-nika-workflow/.claude-plugin/plugin.json, .claude-plugin/marketplace.json — except where the plan lists the exact change as a contract change written by the planner
- Feature catalog: none
- Current status: none
- Lessons learned: none
- Other docs the implementer may update: README.md, ADOPT.md, plugins/dev-nika-workflow/README.md (as the plan requires)
- Docs map / reading routes: none

## Converted documents

- Storage: next to the original, same name with .md
- Converter: pandoc for DOCX; pdftotext for text PDFs (markitdown is not installed)
- Install note: markitdown if needed: `uv tool install markitdown`

## Risk tier A

A plan is tier A if it touches any of these. Everything else is tier B (or C for typo/one-file/docs fixes).

- Permission rules: workflow rules 1, 8 and 12, the user-only status of implement and qa, merge/push limits, "never start a session on your own", and any wording that grants or widens what a session may do
- Any change to plugins/dev-nika-workflow/references/workflow-rules.md
- Manifests and versioning: plugin.json, marketplace.json, and skill/agent frontmatter (names, descriptions, allowed tools, model, invocation settings)
- The code-scout agent (its tools and model) and anything about Secret paths handling

## Models

| Tier | Planner | Implementer | Reviewer |
|---|---|---|---|
| A | Opus | Opus | Opus, with security-review + code-review |
| B | Opus | Opus | Opus, short review |
| C | — | Sonnet | not required |

## Commands

Run from: repo root
Package manager: none (Markdown and JSON only)

- Install: none
- Dev server(s): none
- Lint: `claude plugin validate . --strict` (marketplace) and `claude plugin validate plugins/dev-nika-workflow --strict --profile directory` (plugin)
- Type-check: n/a
- Test (all): smoke test — see § E2E environment
- Test (focused file): smoke test of the changed skill only
- Build: none
- Other gates: consistency read-through — every rule the change touches is checked in workflow-rules.md and in each skill, template and README that restates it

Gate order for implementer and QA: validate (both, strict) → consistency read-through → smoke test

## Test isolation

- Test database rule: n/a
- Per-plan test database for implementer: n/a
- Per-review test database for reviewer: n/a
- Other test conventions sessions must know: smoke tests load the plugin from the session's own worktree with `--plugin-dir`, never from the installed marketplace copy, so the change under test is the one that runs.

## E2E environment

- Shared dev environment the E2E slot protects: none — each smoke test uses its own throwaway sample project
- Reset command (the only reset sessions may run, and only while holding the E2E slot): none
- Run mode for E2E: create a fresh scratch sample project in the session's scratchpad (`git init`, one commit), then run `claude --plugin-dir <worktree>/plugins/dev-nika-workflow` there and invoke the changed skill; delete the scratch project afterwards
- Where the E2E slot queue is recorded: none (no E2E slot needed)
- Test data rule: synthetic sample projects only; never point a smoke test at a real project of the user

## Browser and manual QA

- Browser for E2E: none
- Known browser limits: none
- Steps that always need the user (mark "Needs manual verification", never "Passed"): starting a session card or typing a user-only skill command (implement, qa) — anything that depends on the user's own click or permission prompt; behavior in the Claude desktop app UI
- Where the shared Needs manual verification list lives: in each plan's QA results (no shared status file)

## Demo setup runbook

1. Create a scratch sample project in the session's scratchpad: `git init`, add a README, commit.
2. For skills that need a config, copy plugins/dev-nika-workflow/templates/workflow-config.template.md to `.claude/workflow.md` in the sample project and fill it with synthetic values (or let the config interview create it).
3. Run `claude --plugin-dir <worktree>/plugins/dev-nika-workflow` in the sample project and invoke the changed skill.
4. Accounts and roles: none; one local user.

## Non-negotiable rules

Project rules that every role must follow and the reviewer must check. Each line is a rule a finding can cite.

1. Every behavior change bumps the version in plugin.json (semver) and updates the README in the same commit.
2. Skills, rules, references and templates stay project-agnostic: no project-specific value appears in them; such values belong in the config template as placeholders.
3. Rules and skills stay consistent: a change to workflow-rules.md is mirrored in every skill, template and README that restates it, and vice versa; no two files contradict each other.
4. `claude plugin validate` passes with `--strict` for both the marketplace and the plugin (`--profile directory`) before every hand-off.

## Forbidden actions

Actions no session may take in this project, in addition to the plugin's rules (no push, no merge of code branches, no implementation without per-plan permission).

- Never add a new skill, agent, hook or MCP server to the plugin without a decision record.
- Never make implement or qa model-invocable, or weaken rules 1, 8 or 12, without a tier A plan the user approved.
- Never edit .claude-plugin/marketplace.json except in a release plan.
- Never change LICENSE files or plugins/dev-nika-workflow/.claude-plugin/icon.png.

## Secret paths

Paths no session or subagent may read or quote (it may say a file exists, never its content). The code-scout subagent reads this list.

- .env and .env.* (none exist today)
- any local settings files such as .claude/settings.local.json

## Area-specific reading

| Area | Read first |
|---|---|
| UI | none (the plugin has no UI) |
| Security-sensitive (tier A) | plugins/dev-nika-workflow/references/workflow-rules.md § 2 and § 3, and the frontmatter of every skill and agent the change touches |
| Database | none |

## Review checklist additions

Project-specific checks the reviewer adds to its manual pass.

- Every rule restated in a skill matches workflow-rules.md word for word in meaning; no skill grants more than the rules allow.
- Skill and agent frontmatter: names, descriptions and invocation settings match the README's role table.
- plugin.json version bumped and the README describes the change.
- No project-specific values leaked into skills, references or templates.
- Cross-references (rule numbers, section names, template paths, config section names) still resolve after the change.

## Supporting skills

- Extra skills to propose: `anthropic-skills:skill-creator` — planner and implementer — when a plan adds or substantially rewrites a skill, for its description and triggering checks
- Skills never to use in this project: none beyond workflow rules § 5

## External implementer

- Other agent that may hold the implementer role when the user assigns a plan: none
