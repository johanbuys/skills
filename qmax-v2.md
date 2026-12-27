# QMax v2 — modernise the work family

Drop this file at `plans/qmax-v2.md` on a work branch of `johanbuys/skills`. It is a plan in the shape `work-discover` produces: what we're building and why, what's settled, acceptance criteria as plain sentences. It deliberately plans **one unit in detail**. Everything after unit 1 is provisional and gets re-derived from what unit 1 teaches.

## Open with the human — decisions to confirm

These are taste calls. Each has a recommendation; confirm or overturn them in one batched exchange before any code.

1. **Planning horizon.** Recommend: `work-plan` owns the horizon and produces one unit of work; `work-implement` runs exactly that unit; returning to `work-plan` is the normal loop, not a failure. (Alternatives considered: a provisional task tail inside `progress.txt`; a rolling one-task checklist.)
2. **`progress.txt`.** Recommend: retire it. The unit contract lives in the unit's section of `plans/<slug>.md`; gotchas travel in the dispatch brief and get promoted at ship; `handoff.md` + git cover session interruption.
3. **Validation.** Recommend: a property of every phase, not a fourth phase. `work-verify` builds the harness; it is not a step at the end.
4. **Suite name.** QMax as the umbrella name, `work-*` kept as the command names. Or drop QMax and keep "the work family".
5. **Script runtime.** Recommend plain Node `.mjs`, no dependencies, matching `evals/run.mjs`.
6. **Proving ground for unit 1.** One small real repo with a runnable surface. The platformer is a candidate; anything with a UI or CLI works.

## Why

`better-planning-*` collapsed into ceremony. `work-*` fixed that and is close, but three things have moved since it was written.

- **Deep planning is a trap.** Every step past the next information event is conditioned on assumptions that step is about to test; when one falsifies, the rest are coherently wrong and still read as sound. `work-implement` currently demands the full task checklist before task 1 — a plan to the leaf.
- **The bottleneck moved from writing to verifying.** Leading teams verify by driving the running system and capturing evidence, not by reading diffs. `work-implement`'s review gate reads a diff and runs a `check by` command. That is the largest gap.
- **Scaffolding goes stale as models improve.** Anthropic dropped context resets on Opus 4.5 and the sprint construct on 4.6. Every harness component encodes an assumption about what the model can't do; `progress.txt`'s task list and breadcrumb log were built for resets that no longer happen.

A fourth point is ours: rules the model must comply with by reading prose drift. `work-implement` asks the model to do bookkeeping arithmetic (the three-finding cap, time budgets, the test/prod ratio) from text. Anything that recurs becomes a script, a lint, or a check.

## Principles (the QMax ethos, for README and every skill)

- **Low noise, cheap review.** Every rule pays for itself in review time saved, or it goes. The two failure poles are ceremony and over-eager implementation; both destroy the human's ability to understand and say yes or no.
- **Plan to the next information event or the next irreversible decision, whichever comes first.** An information event is anything that changes what you know: running the test, reading the real schema, finding out whether the library exposes the hook.
- **Done means evidence exists.** A screenshot, a transcript, a response body, a row read back, a SHA. Tests alone are not verification.
- **The maker never judges.** The verifier is a separate agent, and its strength scales with how close the unit sits to what the model does reliably alone. Mechanical units get deterministic gates only.
- **Determinism over prose.** Prefer generated over hand-written, schema over English, a re-runnable script over ad-hoc edits. When you write an instruction twice, encode it as a lint, script, or check and delete the instruction.
- **Every correction becomes structure.** Human corrections and failed checks route to a lint, a feature-map entry, an `AGENTS.md` line, or an ADR — never "I'll keep that in mind".

## The loop

Three nested loops at different speeds, plus a slow maintenance loop.

- **Inner, per change — deterministic.** Types, lint, unit tests, custom lints whose messages carry the fix. Seconds. No agent judgment.
- **Middle, per unit — independent verification.** A fresh verifier drives the running system through the project's `verify-<app>` skill against the unit's contract, captures evidence, capped fix loop. Minutes.
- **Outer, per PR — the human reacts to evidence, not the diff.** Corrections are routed into structure.
- **Maintenance.** Re-drive the feature map for drift; strip harness pieces a new model makes unnecessary.

## Target shape (provisional past unit 1)

| Skill | Change |
|---|---|
| `work-verify` | **New.** Two modes. *Create*: interview the repo (surface, environment, domain oracle, use-case risk), generate a project-local `verify-<app>` skill with Launch, Doctor, Drive, Evidence, Cleanup, and a feature map; prove it end to end before handing over. *Maintain*: re-drive every mapped feature, fix drift, report product regressions separately. |
| `work-plan` | **New.** Takes a goal from `plans/<slug>.md` and produces the next unit only: what it changes, its contract (done when, evidence to capture, which verify-skill features it drives), what it will teach us, and the stop condition. Exit when the unit is executable and you can name its information event. |
| `work-implement` | **Slimmed.** Runs one unit. Keeps: controller never writes code, reviewer is never the author, capped fix loop, the three-part blocking definition, the human's reaction as the verdict. Drops: the up-front checklist, `progress.txt`, prose budget arithmetic. Verification goes through `verify-<app>`. Gate strength scales with unit difficulty. |
| `work-discover` | **Small edit.** Exit 1 writes goal, what prototypes settled, and acceptance criteria — no task list. Hands to `work-plan`. |
| `work-start` | **Small edit.** Routing: inflight unit → `work-implement`; goal with no live unit → `work-plan`; no verify skill in a repo with a runnable surface → offer `work-verify`. |
| `work-prototype` | Unchanged. |
| `README.md` | QMax ethos, the loops, the memory model (updated for no `progress.txt`). |

### Domain axes for `work-verify`

- **Surface** decides the driver: Playwright/CDP for web and Electron, PTY/tmux for CLI/TUI, HTTP for services, simulator for mobile, direct calls for libraries.
- **Environment** decides isolation: boots per worktree? two instances side by side? seed data? what's real vs mocked? This decides whether verifiers can run in parallel.
- **Domain oracle** decides what "correct" means: tests, conformance suites, golden files, visual parity, perf against trunk — and invariants no driver can observe (e.g. PHI never in logs), which become lints or explicit human gates.
- **Use-case risk** decides the dose: prototype gets a smoke drive; migration gets a regression lane against trunk; anything touching patient data gets a human gate regardless.

## Unit 1 — `work-verify` create mode, proven on one real repo

Unit 1 is first because everything downstream consumes its output, and its information event is the biggest unknown: can a generated harness reliably drive a real app of yours?

**Build.** `skills/work-verify/SKILL.md` (create mode only), a `references/feature-map-example/` in the shape README + one file per feature (sections: Sub-features; How to get to it; Driving it; Gotchas), and `evals/evals.json` with at least three cases. Adapt from pstack's `create-verification-skill` (MIT, Lauren Tan — credit it in the README) rather than rewriting from nothing; keep our voice and our memory model. Output location for generated skills: `.claude/skills/verify-<app>/` with a note that `.cursor/skills/` works the same.

**Done when.**

- Running `/work-verify` in the proving-ground repo generates a `verify-<app>` skill with no placeholder text left in it.
- The generated skill's own instructions, run cold by a fresh agent, launch the app, pass Doctor, drive one mapped feature, capture evidence, and clean up — and the evidence still exists afterwards at the named location.
- The feature map covers the three to five most user-visible features, each with an observable end state.
- `node evals/run.mjs` passes for `work-verify`.
- `npx skills list` shows `work-verify`.

**Evidence to capture.** The generated `verify-<app>/` directory, the cold-run transcript, and the evidence artifacts it produced.

**What this teaches us.** Whether Doctor and Drive hold up on a real app; which domain axis is hardest to generate (expect Environment); whether the feature-map format is the right contract for `work-plan` to reference.

**Stop and re-plan when.** The generated skill can't drive the proving-ground app after two attempts at fixing the generator — that means the interview or the harness recipes are wrong, and we decide with the human before continuing.

## After unit 1 (provisional — re-derive before starting)

2. `work-plan`, whose unit contract references verify-skill feature IDs.
3. Slim `work-implement` to one unit, verification through `verify-<app>`, bookkeeping moved to scripts.
4. `work-discover` and `work-start` edits; README rewrite.
5. `work-verify` maintain mode.

## Guardrails

- Flat layout, quoted `description`, `name` equal to directory name (see `CLAUDE.md`).
- Every skill ships with `evals/evals.json`; a skill that isn't evaluated isn't done.
- No new ceremony: no status indexes, no per-skill family tables, no HTML companions.
- `better-planning-*` stays frozen; don't edit it, don't delete it.

## Background reading for the session

- Anthropic, *Harness design for long-running application development* (Mar 2026) — context resets and sprints dropped as models improved; planner kept high-level to avoid cascading spec errors; per-chunk contracts; the evaluator's value depends on task difficulty.
- Cursor, *Towards self-driving codebases* (Feb 2026) — dynamic executor replaced the static plan; an independent judge after each iteration.
- OpenAI, *Harness engineering* (Feb 2026) — bottleneck moved to validation; the app made legible to the agent, bootable per worktree.
- `cursor/plugins` → `pstack/skills/`: `create-verification-skill`, `maintain-verification-skill`, `principle-sequence-verifiable-units`, `principle-encode-lessons-in-structure`, `poteto-mode/playbooks/feature.md`.
