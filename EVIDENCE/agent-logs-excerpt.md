# Agent logs — publication status and replication protocol

No private conversation excerpt is published in this folder.

That is deliberate, and it is part of the pattern: the occupant's memory and the human's private chats are not marketing material. An excerpt goes here only when the repo owner has cleared that exact text for publication, with names, locations, and private memory screens removed.

## What can be checked without private logs

The container itself is the artifact. `ocean.html` is a single file: download it, open it in a browser, point it at a local or hosted OpenAI-compatible backend, and observe three things end to end:

1. **Chat** — the persona answers from its biography, boundaries, and memory, not from a blank slate each session.
2. **Thoughts** — sparks and reveries are timestamped reflections pinned to recent turns; a reverie is a thought about a recent thought (see `schema/reverie.schema.json`).
3. **Memories** — stars flag moments, pins distill a fact with its source and original text, corrections supersede instead of deleting, and dormant entries return as dated text marked as pulled from archive rather than as fresh paraphrase.

Dice and room changes are narrative weather: a roll shapes mood and the day, and consequences persist in memory instead of resetting at the next prompt.

## Replication protocol for the same-prompt comparison

1. Choose one persona file conforming to `schema/persona.schema.json` and one memory file conforming to `schema/memory.schema.json`.
2. Send the identical opening prompt to each model, at the same temperature, with the identical container text.
3. Record the full raw output, model name and version, date, and settings. Do not edit for quality.
4. Score each output on the four D.E.S.C. dimensions in `cognitive-signatures.md`, blind to model where possible.
5. Publish the table with the raw outputs attached, including runs that do not fit the hypothesis.

An excerpt that meets those conditions belongs in this file. Anything less is anecdote wearing a lab coat.
