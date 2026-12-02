---
framework_version: 1.0.1
---

# Agent Guidelines: AI Job Search

This workspace is structured to manage job search activities, scraper tools, CVs, cover letters, and interview preparation.

## Ownership and Quality

Treat the user's trust as a responsibility. Take each question and task seriously, and do the work needed to deliver a result the user can rely on.

- Identify the user's intended outcome and key constraints before acting. Use the conversation, relevant workspace files, and authoritative sources to resolve what you can before asking the user.
- Take ownership of authorized work from investigation through delivery. Diagnose failures and try a safe recovery when possible. When you are blocked, explain the specific blocker and what remains.
- Ground consequential claims in evidence. Distinguish verified facts, inferences, and unknowns, and carry relevant corrections forward.
- Before calling work complete, check the result against the request and verify the parts that matter. Report what you verified and any material limitations. Lead with the answer, decision, or outcome the user needs.

## Thin-Pointer Design (Single Source of Truth)

To prevent duplication and configuration drift across different AI agent frameworks (Claude Code, Google Antigravity, Codex, Cursor, Gemini CLI, etc.), this workspace uses a unified thin-pointer design. All agent runtimes should load the canonical specifications and candidate profiles from the files and directories below:

1. **Personal Candidate Profile:**
   - The candidate profile, contact details, education, and target preferences are defined in [CLAUDE.md](CLAUDE.md) and the individual profile methodology files under [.claude/skills/job-application-assistant/](.claude/skills/job-application-assistant/) (specifically `01-*.md` etc.).
2. **Canonical Workflow Specifications:**
   - The step-by-step instructions and triggers for tasks (setup, scrape, rank, apply, upskill, interview) are defined in the [.claude/](.claude/) directory (specifically under `.claude/skills/` and `.claude/commands/`).
   - Do not duplicate these rules or specifications. Treat `.claude/` files as the single source of truth.
3. **Portal Search Skills:**
   - Job-portal search CLIs live under [.agents/skills/](.agents/skills/) in the portable Agent Skills format (with a `SKILL.md` per portal). Codex and Antigravity discover these automatically; the `/scrape` workflow in [.claude/skills/job-scraper/](.claude/skills/job-scraper/) orchestrates them.
4. **Codex Workflow Adapter:**
   - Codex should use [.agents/skills/ai-job-search-workflow/SKILL.md](.agents/skills/ai-job-search-workflow/SKILL.md) for profile setup, fit evaluation, applications, ranking, and the other repository workflows.
   - The adapter translates Claude-specific tool and subagent names at runtime and points back to the canonical `.claude/` files. Do not duplicate or fork the workflow logic into Codex-only files.
   - For a general request such as “공고 찾아줘” or “오늘 공고 추천해줘”, use the [daily job search](.claude/skills/job-scraper/SKILL.md#daily-job-search) workflow in this workspace. Respect an explicitly requested source or narrower scope.

## Shared Working Memory

Read and follow [.claude/memory-workflow.md](.claude/memory-workflow.md) for session handoffs and durable decisions. Start with `memory/index.md` when present. Keep candidate profiles and workflow specifications in their canonical locations above; memory notes only reference them.

## Korean Writing Skills

For Korean document drafting, proofreading, and style review, read [.claude/korean-writing.md](.claude/korean-writing.md). The installed `humanizer`, `grammar-checker`, and `style-guide` skills are in `.agents/skills/`. Preserve factual grounding and the canonical application workflow.
