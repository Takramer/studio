# studio

A Claude Code plugin that takes a new project from a one-paragraph idea to a verified, previewable result with a team of specialist agents: research, creative direction, brand, product and UX, frontend, backend and security. A producer runs them in order, routes their questions, holds the gates, and hands you one finished result.

**For** designers and small teams starting something new: a product, a brand, a site, an app. Not for a tweak to an existing project, and not for rebuilding a site that already exists (use [deep-redesign](https://github.com/Takramer/deep-redesign) for that).

**Install** (Claude Code):

```
/plugin marketplace add Takramer/studio
/plugin install studio@studio
```

**Use** it in plain words:

> Studio: a booking site for a two-chair barber shop in Charlotte. Classic, a little loud, nothing that looks like a template.

MIT licence. Other ways to install are [below](#install).

## How it runs

Six phases. The team talks through files in `.studio/`, so nothing important lives only in chat, and a fresh session can resume from the folder alone.

```mermaid
flowchart TD
  A["1. Discover<br/>research · product jobs · stack feasibility"] --> B["2. Direction<br/>two or three rendered routes"]
  B --> G{"Gate A<br/>you pick from what you see"}
  G --> C["3. System<br/>brand + tokens · IA, states, copy, wireframes ·<br/>API contract · threat model"]
  C --> D["4. Build<br/>frontend · backend, each a lane<br/>in its own worktree"]
  D --> E["5. Verify, in order, on the merged result<br/>scripts in three browsers · ui-qa ·<br/>taste, code and security review"]
  E -->|fixes, three rounds at most| D
  E --> F["6. Final<br/>preview deploy, draft PR, one report"]
```

1. **Discover.** The researcher maps the audience, five to eight competitors and what the category looks like, so the team knows what to avoid. Product writes the users, jobs and core flows. For an app, backend picks a stack in plain words with its monthly cost.
2. **Direction.** The creative director renders two or three routes as boards: type specimen, palette, a real hero with real copy, two components, a motion note. You pick one, or say "run to done" and it takes its own recommendation.
3. **System.** Brand builds the mark, the kit and `tokens.json`. Product writes every screen, every state and the real copy, with grey-box wireframes. Backend writes the API contract and migrations; security writes the threat model before any of it is built.
4. **Build.** Frontend and backend each work in their own worktree and branch, with a commit after each step that passes its checks. Frontend builds from the tokens, wireframes and contract (mocked until the backend lands). Backend builds what the contract promises. The producer checks what each lane touched, merges them, and for an app swaps the mocks for the real backend with one end-to-end run of the core flow.
5. **Verify.** On the merged result, in order, each step only once the last passes: every QA script in Chromium, WebKit and Firefox; then `ui-qa` at 390, 768 and 1440 (geometry, contrast by APCA and WCAG 2.2 AA, keyboard only and layout shift); then a taste review against the chosen route, code review and security review together. The reviewers are fresh agents that never saw the builder's notes, and they cost the most, so they never look at a build the scripts still fail. When the `brand` skill built the identity, its checker runs too. Findings go to their owners; three rounds at most.
6. **Final.** A preview deploy, never production, a draft PR once you say so, and one report: what was built, how each part was checked, what was assumed, what is left.

## The team

| Agent | Owns | Model |
|---|---|---|
| `studio-researcher` | `research.md`: audience, competitors, references, the category default to avoid | Sonnet |
| `studio-creative-director` | `direction.md`: routes, the recommendation, the rules every agent follows; the final taste review | Fable |
| `studio-brand` | `brand/` and `tokens.json`: mark, lockups, kit, sample assets | Opus |
| `studio-product` | `product.md` and `wireframes/`: IA, every screen and state, real copy | Opus |
| `studio-frontend` | The UI, with motion, accessibility and layouts designed at 390, 768 and 1440 | Opus |
| `studio-backend` | `api.md`, schema, auth and payments, each choice explained in plain words | Opus |
| `studio-security` | `threats.md` before the build, then a review of the real code | Opus |
| `ui-qa` | Fresh-eyes visual QA: measured checks, then screenshots at three widths | Opus |

Each agent file sets its own model and effort. The producer moves an agent up to Fable when it is stuck after a round, and down to low effort for reruns.

## Two contracts and an inbox

- **`tokens.json`** (brand → frontend): colour, type, space, radius, motion, named by role (`text-muted`, `border-hairline`), never by value.
- **`api.md`** (backend → frontend): every endpoint or table the UI touches, with request and response shapes, plus one types file both sides import, so a type check catches drift.
- **`inbox.md`**: `Q7 | from studio-frontend | to studio-backend | open | Does /orders return totals in cents?` The asker keeps working; the producer routes the answer.
- **`decisions.md`**: every real choice, with why and the alternative not taken. It's how you audit the run afterwards.

Every agent ends with one status line: `DONE`, `DONE_WITH_NOTES`, `BLOCKED: Q<n>` or `NEEDS_OWNER`. The last is only for the hard list: spending money, production, sending or posting, deleting data, secrets.

## Branches and lanes

The producer starts each project with a `.gitignore` and a pre-commit secret scan, then one project branch that every lane merges into. In the build, frontend and backend each get a worktree and branch, and an ownership map in `board.md` says which folders each owns. The `.studio/` files live only in the main checkout, so a question in `inbox.md` reaches every lane. Before a lane merges, the producer lists the files it touched and any new escape hatch (`eslint-disable`, `data-optical`), so a lane can't pass by editing the check it is failing. A lane that fails the same check three rounds running stops and hands back at its last green commit. No agent edits `CLAUDE.md`, `.claude/` or agent files during a run, and a new package needs a line in `decisions.md` saying why a few lines of code would not do.

The full habits and the words for them are in deep-redesign's `references/engineering.md`.

## A shared vocabulary

`skills/studio/vocabulary.md` names about 230 things a senior design team looks for, each in one plain line with the rule it implies, and says which role reaches for which part. Product writes each screen's states as a small state machine with **liveness** (every wait ends) and **deadlock freedom** (every state has a way out). Frontend builds **hover intent** with a short **coyote time**, **pointer cancellation** and **interruptible** motion. Backend makes retried writes **idempotent** and says how views converge. QA refuses a **vacuously true** pass: a check that found nothing to check has not passed. A finding that names its term tells its owner which fix to reach for.

## With the brand skill

If a `brand` skill is installed in `~/.claude/skills/brand/` (a separate download, not bundled here), the team uses it:

- The creative director uses its type specimen and OKLCH colour engine to choose each route's face and colour against the competitors.
- Gate A also asks which image model to use for the brand pictures.
- `studio-brand` runs its build, check, blind test and judge on the chosen route, and turns its `brand.json` and `tokens.css` into the team's `tokens.json`. You get a brand board and a guidelines PDF with the site.
- Verify runs its checker again after the build, so the app does not drift from the brand.

Without it, `studio-brand` builds the mark and kit by hand.

## House taste

`skills/studio/taste.md` holds the defaults the creative director, brand and frontend agents design to: a grid you can feel, optical alignment over the numbers, few type sizes, one accent used as a marker, one curve and one duration, real content, and a list of what makes a page look generated. **Edit it to your own taste.** A project's own direction always wins over it.

## What ships in the bundle

```
.claude-plugin/       plugin and marketplace manifests
agents/               the seven studio agents and ui-qa
skills/studio/
  SKILL.md            the producer's playbook: size check, setup, phases, gates, pacing
  taste.md            house taste, the defaults every design agent reads
  vocabulary.md       the shared vocabulary, by role
  launch-check.md     attacks to run and checks before anyone pays
  templates/          brief, direction, board, inbox, decisions
```

## Install

### Claude Code, as a plugin

```
/plugin marketplace add Takramer/studio
/plugin install studio@studio
```

### Claude Code, by hand

```bash
git clone https://github.com/Takramer/studio.git
cp -R studio/skills/studio ~/.claude/skills/
cp studio/agents/*.md ~/.claude/agents/
```

### It leans on

- **[deep-redesign](https://github.com/Takramer/deep-redesign)** for the QA scripts (`align.mjs`, `widths.mjs`, `contrast.mjs`, `keyboard.mjs`, `layout-shift.mjs`) and the contrast and craft pass references that `ui-qa` and the frontend use before they say done. `contrast.mjs`, `layout-shift.mjs` and `references/engineering.md` need a deep-redesign version from 17 December 2026 or later. Install it and run `npm install && npx playwright install` once in its `scripts/` folder.
- A **code review** agent or command for the verify phase (Claude Code's `/code-review` works).
- **[gitleaks](https://github.com/gitleaks/gitleaks)** for the pre-commit secret scan in each new project.

The agent files name other skills and MCP servers they reach for when they are installed (Figma, Playwright, Supabase, Cloudflare, Vercel and others). None is required.

## What it won't do

It won't deploy to production, push or open a PR, send or post anything, spend money, or write to a live payment account. Those wait for your yes, listed as open items in the final report. It builds payments in test mode only.

## Credits and licence

**studio** (the playbook, agents, taste, vocabulary and templates): Thomas Kramer, made with Claude. MIT, see [LICENSE](LICENSE).

Use it, change it, ship it. If it helps, I'd like to see what you made.
