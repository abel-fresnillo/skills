---
name: skill-help
description: Ask which skill or flow fits your situation. A personal router over the 20 other skills in this repo.
disable-model-invocation: true
---

# Skill Help

You don't remember every skill, so ask. This router covers the skills in this repo, under their fork names.

A **flow** is a path through the skills. Most paths run along one **main flow**, and two **on-ramps** merge onto it. Everything else is standalone, or a vocabulary layer that runs underneath.

## The main flow: idea → ship

The route most work travels. You have an idea and want it built.

1. **`/interview-me-with-docs`** — sharpen the idea by interview. Start here by default: it's stateful, retaining what it learns in `CONTEXT.md` and ADRs. (Want a quick, throwaway grill instead — nothing persisted, or no codebase to persist into? Use `/interview-me` — see Standalone. Both run the same `/question` primitive; `interview-me-with-docs` is the one that leaves a paper trail.)
2. **Branch — can you settle every question in conversation?** If a question needs a runnable answer (state, business logic, a UI you have to see), detour through a prototype, bridged by **`/handoff`** in both directions (see Crossing sessions):
   - **`/handoff`** out, then open a fresh session against that file,
   - **`/prototype`** to answer the question with throwaway code,
   - **`/handoff`** back what you learned, and reference it from the original idea thread.
3. **Branch — is this a multi-session build?**
   - **Yes** → **`/to-spec`** (turn the thread into a spec), then **`/to-tickets`** to split it into tracer-bullet tickets, each declaring its **blocking edges**. On this repo's local tracker that's one file per ticket under `.scratch/<feature>/issues/`, worked blockers-first by hand; on a real tracker the edges become native blocking links, so any ticket whose blockers are done can be grabbed — kick off **`/implement`** per ticket, **clearing context between each one**.
   - **No** → **`/implement`** right here, in the same context window.

   Either way, **`/implement`** builds each issue by driving **`/tdd`** internally — one red-green slice at a time — then closes out by running **`/code-review`**, a two-axis review (Standards + Spec) of the diff, before committing. Reach for **`/tdd`** on its own when you just want to build a concrete behaviour test-first without a full spec, and **`/code-review`** on its own whenever you want to review a branch or PR against a fixed point.

### Context hygiene

Keep steps 1–3 in **one unbroken context window** — don't compact or clear until after `/to-tickets` — so the interview, spec, and tickets all build on the same thinking. Each `/implement` then starts fresh, working from the ticket.

If a session is getting long and the model's reasoning is visibly degrading before you've reached `/to-tickets`, don't push through it — `/handoff` and continue in a fresh thread.

## On-ramps

A starting situation that generates work, then merges onto the main flow.

- **Bugs and requests piling up** → **`/triage`**. It moves issues through triage roles and produces agent-ready issues, which **`/implement`** later picks up.

  Triage is only for issues **you didn't create** — bug reports, incoming feature requests, anything that arrives raw. Tickets that `/to-tickets` or `/pathfinder` already produced are agent-ready — **don't triage them**.

- **Something's broken** → **`/diagnosing-bugs`**. For the hard ones: the bug that resists a first glance, the intermittent flake, the regression that crept in between two known-good states. It refuses to theorise until it has a **tight feedback loop** — one command that already goes red on *this* bug — then fixes with a regression test. Its post-mortem hands off to **`/improve-architecture`** when the real finding is that there's no good seam to lock the bug down.

  Don't confuse this with **`/investigate`** below: `/diagnosing-bugs` is for something that's actually broken *right now* in this codebase. `/investigate` is for when nothing is broken yet — you just need to confirm what a library, API, or spec actually does before you build against it. "Why is this failing" → `/diagnosing-bugs`. "What does this actually do / does it work the way I think" → `/investigate`.

- **A huge, foggy effort — a greenfield project or a huge feature build, too big for one session** → **`/pathfinder`**, the most cognitively demanding flow here. When the way from here to the destination isn't visible yet, it charts a **shared map** of **decision tickets** and resolves them one at a time — producing **decisions, not deliverables** — until the fog is pushed back and the way is clear. Where **`/interview-me-with-docs`** sharpens an idea you can hold in one session, `/pathfinder` is for the idea you can't — and it's slower and denser, so save it for exactly that, never a well-scoped feature.

  When the map clears, **it hands off, it doesn't build**. The suggested next step is to merge onto the main flow at **`/to-spec`** (`/pathfinder` itself doesn't invoke it), which collapses the map's linked decisions into a buildable plan, then `/to-tickets` and `/implement` as usual. Looping the map straight into `/implement` skips that collapse and throws the linked detail away — go straight to `/implement` only when the effort turned out genuinely small.

## Codebase health

Not feature work — upkeep. These three overlap in vocabulary, not in job — check twice before picking.

- **`/improve-architecture`** — run whenever you have a spare moment to keep the codebase good for agents to operate in. It **surveys** the codebase and surfaces deepening opportunities as a report; it doesn't design or build any of them. Once you pick a candidate, it hands straight to `/interview-me-with-docs` to work through that decision — reach for `/codebase-design` from *inside* that interview only if you want to explore alternative interfaces for the picked candidate.
- **`/codebase-design`** — not a survey, a **vocabulary and workbench**: module, interface, depth, seam, adapter, leverage, locality — for designing a module's *shape* whenever you already know which module you're working on, whether `/improve-architecture` surfaced it or it just came up in normal feature work.
- **`/tdd`** — where a design actually gets **built**: test-first, one red-green slice at a time, at a pre-agreed seam. It speaks the same seam vocabulary `/codebase-design` defines, but doesn't invoke it — by the time you're in `/tdd` the seam should already be agreed.

Rule of thumb: no candidate in mind yet → `/improve-architecture`. Candidate in mind, shape still undecided → `/codebase-design`. Shape already decided, just need it built → `/tdd`.

## Vocabulary underneath

Two model-invoked references that run *beneath* the other skills — each the single source of truth for its vocabulary. Reach for them directly when the **words**, not the process, are the problem; or let the skills above pull them in.

- **`/domain-modeling`** — sharpen the project's *domain* language: challenge a fuzzy term, resolve an overloaded word ("account" doing three jobs), record a hard-to-reverse decision as an ADR. It's the active discipline `/interview-me-with-docs` drives to keep `CONTEXT.md` a clean glossary.
- **`/codebase-design`** — see Codebase health above; `/tdd` and `/improve-architecture` both speak this vocabulary.

## Crossing sessions

- **`/handoff`** — when a thread is full or you need to branch off (e.g. into a `/prototype` session), this compacts the conversation into a markdown file. You don't continue in place — you **open a new session and reference that file** to carry the context across. It's the bridge between context windows, in either direction. Use it when you want a **fresh session** but need the **current conversation preserved**.
- **`/compact`** (built-in) — stay in the **same conversation**, letting the earlier turns be summarized. Use it at **intentional breaks between phases**, when you don't mind losing the verbatim history. Don't compact mid-phase — the agent can lose its way. `/handoff` forks; `/compact` continues.

## Standalone

Off the main flow entirely.

- **`/interview-me`** — the same relentless interview as `/interview-me-with-docs`, but stateless: nothing persists to `CONTEXT.md` or an ADR. Reach for it for a quick, throwaway grill you don't want seeding the glossary — or when there's no codebase to persist into at all.
- **`/prototype`** — a small, throwaway program that answers one design question: does this state model feel right, or what should this UI look like. Throwaway from day one — keep the answer, delete the code. It's the detour in step 2 of the main flow, but reach for it any time a design question is hard to settle on paper.
- **`/investigate`** — delegate reading legwork to a **background agent**: it confirms a question against **primary sources** (docs, specs, API references), then leaves a cited Markdown file in the repo. Keep working while it reads. The file it produces is something to take *into* the main flow at `/interview-me-with-docs` — it feeds the thinking, it doesn't replace it. (See On-ramps above for how this differs from `/diagnosing-bugs`.)
- **`/resolving-merge-conflicts`** — an in-progress merge or rebase has conflicts. Resolves them from primary sources per hunk; never bails out with `--abort`.
- **`/writing-great-skills`** — reference for writing and editing skills well.

## Precondition

**`/setup-skills`** — run before your first engineering flow to configure the issue tracker, triage labels, and doc layout the other skills assume. Custom issue trackers also work.
