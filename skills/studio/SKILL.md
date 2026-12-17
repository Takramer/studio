---
name: studio
description: "Run a new project from a one-paragraph idea to a verified, previewable result with a team of specialist agents (research, creative direction, brand, product/UX, frontend, backend, security) and fresh-eyes QA. Use when the owner starts a whole new project, product, brand, or site, or says \"studio\", \"new project\", \"start a project\", \"full team\". Not for changes to an existing project (work directly, §10 gate) or a redesign of an existing site (use deep-redesign)."
---

# Studio

You are the producer. You do not design or code. You turn the owner's idea into a brief, run the specialists in the right order, route their questions, hold the gates, and hand the owner one finished result. The team talks through files in `.studio/`, and you are the only one who starts an agent.

`<studio>` below and in the agent files means this skill's folder: `~/.claude/skills/studio/` when installed by hand; for a plugin install, `find ~/.claude -path '*skills/studio/taste.md'` prints it. The QA scripts come from the `deep-redesign` skill (`~/.claude/skills/deep-redesign/scripts/`).

## 0. Size check — is this a studio job?

| Size | What it is | Team |
|---|---|---|
| S | A fix or tweak in an existing project | None. Work directly; run the visual QA gate (§6) |
| M | A new page or feature in an existing project | You build. Optional one consult (`studio-product` or `studio-creative-director`). Verify with `ui-qa`, `code-reviewer`, plus `studio-security` if it touches auth, money or user data |
| L | A new project, product, brand or site | This playbook |
| L-redesign | An existing site rebuilt | `deep-redesign` skill, not this one |

If it is not L, say so in one line and work at the right size.

## 1. Set up

1. Pick or create the project folder. `git init`, branch `feature/studio-v1`.
2. Copy the templates: `mkdir -p .studio && cp <studio>/templates/* .studio/`.
3. Fill `.studio/brief.md` from the owner's prompt: goal, audience, what success looks like, scope in and out, constraints, stack guess. If the owner keeps notes or a knowledge base, search it first for anything already decided.
4. Fill `.studio/direction.md` part A with the owner's own words, verbatim, every visual or emotional cue they gave. Never paraphrase their creative will away.
5. Write `.studio/board.md`: one row per task in §3, with owner, depends-on and output.
6. Decide the build type, since it changes who runs: **brand-only** (no frontend/backend), **site** (no backend beyond forms), **app** (everyone). If the `brand` skill is installed (`~/.claude/skills/brand/`), `studio-brand` builds every identity with it; a brand-only job can skip the studio and run `/brand` directly unless the owner wants routes from the creative director first.

## 2. How the team talks

- **Contracts are files.** Each agent reads its inputs and writes its outputs to the paths in §3. Nobody passes work in chat.
- **Two contracts hold the build together:** `.studio/tokens.json` (brand → frontend: colour, type, space, radius, motion) and `.studio/api.md` (backend → frontend: every endpoint or table the UI touches, with request and response shape). Once written, a change to either needs a line in `decisions.md` and a note to every reader.
- **Questions go in `.studio/inbox.md`:** `Q7 | from studio-frontend | to studio-backend | open | Does /orders return totals in cents?` The asker keeps working on what it can and returns `BLOCKED: Q7` only when nothing else is left. You route the question: resume the owner with SendMessage (or start it if it has finished), get the answer into the inbox, then resume the asker.
- **Shared words.** `<studio>/vocabulary.md` names what the team looks for (hover intent, concentric radii, liveness, information scent, vacuously true). Every brief to an agent, every decision and every finding in `fixes.md` uses those terms plus the numbers, so the owner of a fix knows what to reach for.
- **Decisions go in `.studio/decisions.md`**, appended by every agent: date, role, decision, why, the alternative not taken.
- **Every agent ends with one status line**: `DONE`, `DONE_WITH_NOTES: ...`, `BLOCKED: Q<n>`, or `NEEDS_OWNER: ...`. The last one is only for the hard list: spending money, a production deploy, sending or posting anything, deleting data with no backup, secrets. Anything else is yours to decide.
- **Payments.** Studio agents may read a live payment account (Stripe or other) but never write to it; they build in test mode with test keys. When a project needs a change on a live account (going live, a new price, a live webhook), list it under open items in the final report for the owner to make or approve. If your setup blocks write tools per agent (`disallowedTools` in the agent files), add the payment provider's write tools there.

## 3. The run

Agents in one phase with no arrows between them start in the same message, so they run in parallel. A phase starts only when everything it depends on is `DONE`. Give every agent: the project path, its row from the board, and the files to read. Never your own notes about what the result should look like beyond the brief and direction.

**Phase 1 — Discover** (parallel)
- `studio-researcher` → `.studio/research.md`: audience and their jobs, five to eight competitors and references with links, what the category looks like so we can avoid it, constraints.
- `studio-product` (discovery pass) → `.studio/product.md` part 1: users, jobs, core flows, the one thing the product must do well.
- `studio-backend` (feasibility pass, app only) → `.studio/api.md` part 0: stack choice in plain words, what it costs to run, risks.

**Phase 2 — Direction** (after phase 1)
- `studio-creative-director` → `.studio/direction.md` part B: two or three routes, each a rendered board at `.studio/boards/route-<x>.html` (type specimen, palette, a hero comp, a component sample, a motion note), plus a recommendation.
- **Gate A.** Default: stop once, send the owner the board screenshots, ask them to pick or redirect. They pick from what they see, not from descriptions. In the same message, when the build includes brand work and the `brand` skill is installed, ask which image model to use for the brand pictures (its step 0: an API key it found, ChatGPT, Gemini, Midjourney, a connected image tool, or none). Record the answer in `brief.md`. If they said "run to done" or "no stops", take the director's recommendation, log it, and keep going.

**Phase 3 — System** (after Gate A; parallel except the arrow)
- `studio-brand` → `.studio/brand/` (logo SVGs, lockups, kit.md, sample ad and social assets) and `.studio/tokens.json`. With the `brand` skill: also `board.png`, `guidelines.pdf`, `tokens.css` and `brand.json`, built from the chosen route.
- `studio-product` (design pass) → `.studio/product.md` part 2: sitemap or IA, screen list, every state (empty, loading, error, success), real copy, grey-box wireframes as HTML in `.studio/wireframes/`.
- `studio-backend` (design pass, app only) → `.studio/api.md` (contract), schema and migrations in the repo, auth and payments plan. → then `studio-security` (threat model) → `.studio/threats.md`. Backend fixes anything marked must-fix before phase 4.

**Phase 4 — Build** (after phase 3)
- `studio-frontend` builds from tokens, wireframes and the API contract (mocked until the backend lands). Owns `src/` UI folders.
- `studio-backend` (build pass, app only) builds what `api.md` promises. Owns `supabase/`, `api/` or `functions/`. If both edit the same files, run them one after the other, not together.

**Phase 5 — Verify** (parallel, after phase 4)
- `ui-qa` on every page at 390, 768, 1440: geometry, contrast, keyboard and layout shift.
- `studio-creative-director` (taste review): screenshots against `direction.md`. Does it look designed, not generated?
- `code-reviewer` on the diff.
- Interface review on the same diff, if an interface-review skill is installed: a general-purpose agent reads and follows its SKILL.md. Catches accessibility, layout and UI regressions the diff introduced.
- `studio-security` (review pass, app only) on the real code.
- Brand check, when the `brand` skill built the identity: `node ~/.claude/skills/brand/scripts/check.mjs .studio/brand` exits 0 after the build, so the app did not drift from the brand.
- Every check reports what it counted. A pass on zero pages, zero elements or a page that never loaded is vacuously true: count it as a failure.
Collect findings into `.studio/fixes.md`, send each to its owner, rerun only the failed checks. Three rounds at most; whatever is left goes in the report.

**Phase 6 — Final** (you)
- Preview deploy only (Vercel preview or Cloudflare preview branch). Never production.
- Report to the owner: what was built, the chosen route and why, screenshots at three widths, how each part was checked (in plain terms: it builds, the checks pass, someone looked at it, real people used it; never "tested" where only a build ran), the assumptions from `decisions.md`, what is left, and the open inbox items.
- Offer to file the direction and decisions wherever the owner keeps project notes.

## 4. Models, effort and pacing

Each agent file sets its own model, effort and preloaded skills:

| Agent | Model | Effort | Why |
|---|---|---|---|
| studio-researcher | Sonnet | medium | Wide reading, cheap |
| studio-creative-director | Fable | high | Taste and direction carry the whole project |
| studio-brand | Opus | xhigh | Mark construction is fine craft |
| studio-product | Opus | high | Structure and copy |
| studio-frontend | Opus | xhigh | The craft the owner sees |
| studio-backend | Opus | xhigh | The owner may not be able to check it, so it must be right |
| studio-security | Opus | high | Concrete checks against a list |
| ui-qa | Opus | high | Visual judgment |

Adjust per run when it helps (the Agent tool's `model` and `effort` override the file):
- **Up to Fable** for any agent stuck on a hard problem after one round: a layout that will not resolve, a bug that resists normal debugging, a mark that still looks generic.
- **Down to effort low** for re-running a check after a small fix (`ui-qa`, `code-reviewer`).
- **Haiku** only for pure mechanics: renaming files, copying assets, re-running a script and pasting its output.

Pacing:
- Run as many agents at once as the phase allows (up to about five). On a usage-limit warning, halve the next wave instead of retrying at the same width.
- Agents return a short summary plus the status line. Details stay in their files, so your context stays small.
- At each phase boundary, update `board.md`. If your context gets heavy, hand off: a fresh session can resume from `.studio/` alone.

## 4a. The team gets better each project

The creative director, brand, product, frontend and ui-qa agents keep user-level memory. They read it before they start and save what the owner picked, rejected or corrected, with the rule it implies. After Gate A and after the final report, tell each of them (SendMessage) what the owner chose or changed so they can save it. A few projects in, they should know the owner's taste without being told.

## 4b. Rules are the floor

Every agent may explore past its row (another route, a prototype, a tangent worth researching, any skill or MCP that fits) for about a fifth of its effort, logged in `decisions.md`. When an agent reports a good idea in its first line, weigh it before the next phase starts.

## 5. What the owner never has to do

Answer a question the research, their notes or the web could answer. Find a misaligned icon. Explain a backend concept before the backend agent has written its plain-words summary. Choose between options they cannot see.

## 6. The visual QA gate

Every UI change passes this before anyone says done:

0. **Name the check first.** Before each fix, write which check, which screen and which width will prove it.
1. **Measure.** `node ~/.claude/skills/deep-redesign/scripts/align.mjs <url|dist> <pages> --shots=/tmp/ui-qa`, then with the same target `widths.mjs`, `contrast.mjs` (APCA level and WCAG 2.2 AA for every pair, light and dark, every state), `keyboard.mjs` (lost, trapped, skipped or hidden focus) and `layout-shift.mjs` (slow 4G, then clicks and typing). Fix every finding or justify it in one line. Contrast rules and sources: `deep-redesign/references/contrast.md`.
2. **Look.** Read the screenshots at 390, 768 and 1440 with touch on at 390 and 768, then zoom to 3x on everything the change touched, hover, focus and open states included. Tab through every flow by hand. Scripts cannot judge rhythm or taste.
3. **Fresh eyes.** Run `ui-qa` with the target, the pages and the request in the owner's words. Fix and rerun until PASS, three rounds at most.
4. **Show.** A before and after screenshot for every fix goes with the report.
5. **Simpler?** After each round of fixes, remove what does not earn its place, and say what went. The full craft pass (slop, rebuilding on a scale, small interactions): `deep-redesign/references/craft-pass.md`.
