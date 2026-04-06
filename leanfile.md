---
name: leanfile
description: Guide for writing and optimizing CLAUDE.md files and project documentation structure for Claude Code performance. Use when creating a new CLAUDE.md for a project, when Claude Code keeps making the same mistake, when asked about CLAUDE.md best practices, or when refactoring existing project docs. Covers what to include, what to skip, how to split documentation across files for surgical context loading, stack-specific gotchas, and multi-project hygiene.
---

# CLAUDE.md Optimization Guide

Write CLAUDE.md files that fix real problems. Nothing else.

## Core Principle: Organic Over Generated

Skip `/init`. It produces a generic template you immediately have to prune. Instead, let Claude Code build context from the codebase and add rules only when something actually breaks. A CLAUDE.md written reactively to real mistakes beats a speculative one written upfront every time.

**For each line ask:** "Did Claude actually get this wrong without it?"

- If no → don't add it
- If Claude infers it correctly from the code → don't add it
- If it's a real gotcha you've already hit → add it

## What to Include

### Always Worth It

| Section                     | Example                                                                 |
| --------------------------- | ----------------------------------------------------------------------- |
| Stack identity              | "SvelteKit site on Cloudflare Pages, adapter-cloudflare, static output" |
| Non-default commands        | `wrangler deploy --env production`, `mix test --trace`                  |
| Client/project blast radius | "This repo manages live DNS — no speculative changes"                   |
| Non-obvious conventions     | "Route handlers go in src/lib/server, not +server.ts at root"           |
| Terminology                 | "DS = Disability Solutions, C22 = Catch22"                              |

### Include Only If Non-Standard

- Environment variable naming patterns
- Deployment targets (which Cloudflare account, which Pages project)
- File boundaries (e.g. "never touch wrangler.toml env bindings directly")

### Never Include

- General coding practices Claude already knows
- Patterns Claude can infer from existing code
- Aspirational rules for problems you haven't hit
- Lengthy explanations — one line or a command, not a paragraph
- Roadmaps, changelogs, or shipped feature history — that's project management, not Claude guidance. Put it in `ROADMAP.md`
- Environment variable listings — Claude can read `.env.example`. Only document non-obvious rules (e.g. "use `$env/static/public`, not `import.meta.env.PUBLIC_*` — Vite doesn't process vars in Cloudflare Workers")

## Stack-Specific Gotchas

### SvelteKit + Cloudflare Pages

- Specify adapter: `adapter-cloudflare` vs `adapter-static` changes what Claude assumes about routing
- Note SSR vs prerender mode if mixed — Claude will guess wrong otherwise
- Flag if `_headers` or `_redirects` files exist and are load-bearing

### Cloudflare Workers (Wrangler)

- Always note which env (`dev`, `staging`, `production`) deploys are scoped to
- If `wrangler.toml` has multiple environments, say so — Claude may collapse them
- Flag KV namespaces, D1 bindings, or R2 buckets that must not be renamed

### Elixir/Phoenix

- Note if umbrella app — context boundaries matter and Claude assumes flat by default
- Flag custom Ecto repo names if not `MyApp.Repo`
- If using LiveView, note if hooks or JS interop exists

### Go

- Flag module path if non-standard
- Note if using `air` or another hot-reload tool for dev commands

## Multi-Client / Multi-Project Hygiene

You run several distinct clients from the same machine. Bleed between projects is a real problem.

**Global `~/.claude/CLAUDE.md`**: Personal preferences only. Communication style, output format, nothing client-specific. If it mentions any client name or project, it's in the wrong file.

**Project root `./CLAUDE.md`**: One per repo, committed to git only if safe (no internal naming/client info on public repos). Scoped entirely to that project.

**Subdirectory `./subdir/CLAUDE.md`**: Use when a subdir has meaningfully different conventions — e.g. a `/workers` dir inside a monorepo that deploys separately.

Never duplicate rules across levels. If it's in `~/.claude/CLAUDE.md`, it doesn't go in the project file.

## Structure

```markdown
# Project Name

One-line: stack, host, client (if internal repo).

## Commands

- Dev: `command`
- Deploy: `command`
- Test: `command`

## Conventions

- [Only what Claude won't infer from the code]

## Boundaries

- [Sensitive files, live infra, client blast radius warnings]

## IMPORTANT

- [Real gotchas only — overuse kills the signal]
```

## When Length Is Justified

The under-40-lines target is a default, not a ceiling. A project with real accumulated gotchas earns a longer file. The test isn't length — it's whether every line maps to a mistake Claude would otherwise make confidently.

Sections that earn extra length:

- **Platform-specific traps** that work in dev but break silently in production (e.g. a locale switch mechanism that passes local tests but fails in a Cloudflare optimized build)
- **Intentional architectural tradeoffs** Claude might "helpfully" fix (e.g. a deliberately weak auth model that contradicts a core product constraint — document the tradeoff, not just the rule)
- **Silent failure modes** where the wrong approach produces no error (e.g. a proxy step that, if skipped, just shows broken images with no exception thrown)
- **Pinned dependency versions** where bumping causes non-obvious breakage with no clear error message

Prose is acceptable in these cases. A one-line bullet won't convey "this works in dev, breaks silently in production, here's exactly why and what not to revert to."

## When to Add a Rule

- Claude made the same mistake twice in this project → add a rule
- A file or command is non-obvious from the codebase → add it
- There's live infrastructure risk Claude doesn't know about → add it

**When to remove a rule:**

- Claude already does it correctly without the rule
- You added it speculatively and it's never fired
- The rule is now inferrable from refactored code

## End of Session: Rule Hygiene

Don't schedule periodic reviews. Use event-driven triggers instead.

**Add a rule when:** Claude got something wrong and you corrected it. Do it before closing the session, not later — you'll forget the specifics.

**Never auto-update CLAUDE.md from within a session.** Claude diagnosing its own mistakes and writing rules to fix them sounds useful and is actually how you get confident noise accumulation. Every rule must be a deliberate human decision.

Same applies to memory. Don't let Claude append to its own memory after a correction. You decide what's worth remembering.

## Context Hygiene

Long sessions accumulate dead weight. Two tools, different use cases:

**`/compact`**: Summarises the current session into a compressed context. Use when continuing work on the same coherent problem and the history (decisions made, files read, errors resolved) is still relevant to the next step. Don't use it to paper over a confused session — compaction summarises the confusion, it doesn't fix it.

**Fresh session**: Use when switching projects or clients, when the session has gone sideways and Claude is stuck, or when moving to a discrete unrelated task. If you'd open a new terminal tab for it, open a new Claude Code session too.

For multi-client work: fresh session between clients, always. Compact within a deep single-project session only.

## Checklist Before Committing

- [ ] Every line maps to a real mistake or real risk? (not line count — that's a proxy for this)
- [ ] No rules that duplicate what's inferrable from the codebase?
- [ ] Global vs project vs subdir split is clean?
- [ ] No client-identifying info in anything committed to a public repo?

## Anti-Patterns

| Don't                                     | Why                                                                      |
| ----------------------------------------- | ------------------------------------------------------------------------ |
| Run `/init` and keep the output           | Generates noise you pay for in ignored rules                             |
| Use line count as the only quality metric | A 150-line file of real gotchas beats a 20-line file of wishful thinking |
| Include roadmaps or shipped changelogs    | Project management, not Claude guidance — put it in `ROADMAP.md`         |
| List all env vars                         | Claude reads the codebase. Only document non-obvious env rules           |
| "Write clean code"                        | Claude knows this                                                        |
| Same rule in global + project file        | Wastes tokens, risks conflicts                                           |
| Rules for problems you haven't hit yet    | You're writing fiction                                                   |

## Documentation Architecture

CLAUDE.md is loaded every session. Everything else is loaded only when Claude explicitly reads it. Design accordingly.

### The Rule

**CLAUDE.md is an index and a gotcha register. docs/ is a reference library.**

CLAUDE.md tells Claude what the project is, how to run it, what not to break, and where to find detail. It does not contain the detail itself — that lives in `docs/` and is loaded surgically when relevant.

### File Roles

| File         | Audience                   | Loaded when                                                    |
| ------------ | -------------------------- | -------------------------------------------------------------- |
| `CLAUDE.md`  | Claude Code                | Every session, automatically                                   |
| `docs/*.md`  | Claude Code                | Only when touching that subsystem                              |
| `README.md`  | Humans                     | Setup, onboarding, product overview — Claude rarely needs this |
| `ROADMAP.md` | Humans + Claude on request | Not auto-loaded — Claude reads it when you ask                 |

### When to Create a docs/ File

Create a dedicated `docs/` file for a subsystem when **all three** of these are true:

- The subsystem has its own non-obvious conventions, gotchas, or do-not-revert decisions
- It's dense enough that loading it in full is cheaper than Claude guessing wrong
- Claude won't need it on every task — only when working in that area

Good candidates: complex auth flows, non-standard caching layers, i18n implementations with production-only failure modes, custom deployment pipelines, intricate DB trigger logic.

Bad candidates: standard CRUD routes, obvious component structure, anything inferrable from reading the code.

### Standard docs/ Structure

```
docs/
  architecture.md     # System design, data flow, module responsibilities
  [subsystem].md      # One file per complex subsystem (see candidates above)
CLAUDE.md             # Index + gotchas + pointers to docs/
README.md             # Human-facing: setup guide, product description
ROADMAP.md            # Human-facing: planned work, deferred items, shipped history
```

Only create files that will be read. An empty `docs/` directory is better than speculative files.

### What Goes in Each docs/ File

Each `docs/` file should open with a one-line scope statement so Claude knows immediately whether it's relevant. Then:

- Non-obvious conventions specific to this subsystem
- Do-not-revert decisions with the reason (not just the rule)
- Silent failure modes — things that break without throwing an error
- Known gotchas that are production-only or environment-specific

Do not duplicate content from CLAUDE.md. Do not include general background a developer could infer from reading the code.

### How CLAUDE.md References docs/

CLAUDE.md should tell Claude when to reach for a docs/ file:

```markdown
## IMPORTANT

- Photo proxying has 6 mandatory call sites — miss one and photos break silently. See docs/photo-system.md before touching photo code.
- Localization has a production-only failure mode. See docs/localization.md before touching i18n.
```

This way Claude loads the relevant doc when it needs it, not on every session.

### Refactoring Existing Docs

When running leanfile on an existing project with a bloated CLAUDE.md or README:

1. **Audit CLAUDE.md** — pull out anything that's subsystem-specific and dense enough to warrant its own file
2. **Audit README.md** — strip any content that's Claude guidance (move to CLAUDE.md or docs/), any roadmap content (move to ROADMAP.md), leaving only human-facing setup and product description
3. **Create docs/ files** for subsystems that meet all three criteria above
4. **Add pointers** in CLAUDE.md to the new docs/ files where relevant
5. **Do not create docs/ files speculatively** — only for content that already exists and is worth preserving

### New Project Setup

For a new project, create only:

- `CLAUDE.md` — stack identity, commands, any known gotchas from day one
- `README.md` — setup guide (humans need this immediately)
- `ROADMAP.md` — if you have planned work worth tracking

Add `docs/` files reactively as subsystems become complex enough to warrant them. Starting with an empty `docs/` directory and a note in CLAUDE.md ("add docs/ files here as subsystems become complex") is fine.

## Example: Minimal Effective CLAUDE.md (Cloudflare Worker)

```markdown
# DS Robots Worker

Cloudflare Worker. Overrides robots.txt on jobs.disabilitytalent.org via fetch intercept.

## Commands

- Dev: `wrangler dev`
- Deploy: `wrangler deploy` (targets production — confirm before running)

## Conventions

- Single worker file: src/index.js — no splitting
- robots.txt content is hardcoded, not fetched upstream

## IMPORTANT

- This is live on a client domain. No experimental changes without local test first.
- wrangler.toml bindings are not to be modified
```

~15 lines. Covers what Claude can't infer. Nothing speculative.

## Example: CLAUDE.md with docs/ Pointers (Complex SvelteKit App)

```markdown
# HangryMatch

SvelteKit + Supabase + Cloudflare Workers. Restaurant group voting app.

## Commands

- Dev: `npm run dev -- --host` (HTTPS required for geolocation)
- Build: `npm run build`
- Test: `npm run test` (Vitest, pinned at 4.0.18 — do not bump)
- Check: `npm run check` (expect 5 intentional state_referenced_locally warnings)

## Conventions

- Use $env/static/public not import.meta.env.PUBLIC\_\* — Vite doesn't process vars in Workers
- Session state via getters only — never destructure sess (breaks Svelte 5 reactivity)

## IMPORTANT

- Photo proxying has 6 mandatory call sites. Miss one = silent broken images. See docs/photo-system.md
- Localization has a production-only failure mode — {#key} works in dev, breaks on Cloudflare. See docs/localization.md
- Swipe gestures use native pointer events, not svelte-gestures (v5 API incompatible)

## Docs

- docs/architecture.md — data flow, realtime, session state machine
- docs/photo-system.md — R2 caching, proxy call sites, silent failure mode
- docs/localization.md — Paraglide setup, do-not-revert list
- docs/security.md — threat model, intentional tradeoffs, RLS state
```
