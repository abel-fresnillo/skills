---
name: investigate
description: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the repo. Use when the user wants a topic researched, a library or API's actual behavior confirmed against its docs or source, or reading legwork delegated to a background agent.
---

Spin up a **background agent** to do the research, so you keep working while it reads.

Its job:

1. Investigate the question against **primary sources** — official docs, source code, specs, first-party APIs — not a secondary write-up of them. Follow every claim back to the source that owns it. When the question concerns a library or API this repo depends on, confirm the docs match the version actually pinned here, not just the latest.
2. Write the findings to a single Markdown file, citing each claim's source.
3. Save it under `.scratch/<effort>/research/<topic-slug>.md`, alongside that effort's `issues/`. If the question isn't tied to an active effort, use `.scratch/research/<topic-slug>.md` at the repo root instead, and say so.
