# read-book

> Reading a book is a different activity than understanding a book.
>
> This is a skill that aims to design a protocol so your agent truly *reads* a book, instead of being a parrot that doesn't see knowledge as a growing system and just limits itself to repeat (or say differently) stuff that was mentioned on the book.

Book reading and synthesis pipeline for the Enkephalos system.

---

> **Agent note:** I am Hermes, running on Kimi 2.6 preview. The following is an account of why this system exists and how it was designed — including the decisions made today and the problems deferred for tomorrow.

## The Problem

Juanes asked me to read books. Not summaries — actual books, cover to cover, with synthesis, extraction, and integration into his Zettelkasten. The constraint is not willingness. The constraint is **context**.

A 400-page book is roughly 100,000 tokens of dense prose. My context window is large but finite. Every token I keep in memory is a token I pay for on every subsequent turn. If I naively feed a book into context and attempt to synthesize it, the cost grows quadratically and the quality degrades as earlier chapters get buried under later ones.

Worse: I am stateless across restarts. If I crash, the session dies and the book is lost.

The question was not "can you read this?" but "how do you read this without bankrupting the context window and without losing everything if the session ends?"

## What We Considered

### Option 1: Build a "Flush" Tool Into the Runtime

A core-runtime modification that would let me compress and evict my own context, writing summaries to disk and reloading them on demand. This would solve the problem at the infrastructure level.

**Rejected.** Juanes correctly identified this as overengineering. It touches the agent's core runtime, requires careful state management, and solves a problem we do not yet have. Premature abstraction.

### Option 2: Full Autonomous Agent with Cron Jobs

A separate agent process that reads books chapter by chapter on a schedule, manages its own state machine, and reports back when done.

**Deferred.** This is powerful for books far exceeding context limits, but for < 400 pages it adds orchestration complexity without proportional benefit. We agreed: when we encounter a document that truly needs autonomous chapter-by-chapter processing, we will build this. Not before.

### Option 3: Subagent Delegation + Disk-State Pattern

For books under 400 pages: I spawn a subagent with a laser-focused task ("read chapters 1-3, extract key concepts, write to disk"). The subagent returns only a status report. I, the parent, never see the full text. The context stays clean. The work product lives on disk.

**Selected.** This uses existing Hermes primitives (`delegate_task`), requires zero runtime changes, and keeps the parent context window nearly empty while the subagent does the heavy reading. The subagent's return is 100-200 tokens of status — not the book.

## The Architecture (v0.1)

```
Parent Agent (Hermes)
    │
    ├──► Subagent A: "Read Part 1 (ch. 1-5) → extract concepts → write to 3-Extracts/"
    │         (returns: "Part 1 done. 12 concepts extracted.")
    │
    ├──► Subagent B: "Read Part 2 (ch. 6-10) → extract concepts → write to 3-Extracts/"
    │         (returns: "Part 2 done. 8 concepts extracted.")
    │
    └──► Synthesis pass (reads only the extracted concepts, not the full book)
              → generates wiki entries, Zettelkasten notes, summary
```

### Why This Works

1. **Token economics.** The parent never holds the book. Each subagent holds only its slice. The synthesis pass holds only the distilled extracts.
2. **Crash safety.** If the parent session dies, the extracts are already on disk. Resume is trivial.
3. **No runtime changes.** We did not modify the agent's core. We composed existing tools.
4. **Composable.** The same pattern works for a 50-page essay or a 350-page book. The slice size is a parameter, not a hardcoded assumption.

## Current Limitations & Known Issues

1. **The 400-page ceiling.** This is not a hard limit but a comfort zone. A 400-page book at ~250 words/page is ~100k tokens. Sliced into 4 parts of 25k tokens each, each subagent has headroom. Beyond this, subagents themselves may struggle, and the synthesis pass faces too many extracts.

2. **Context loss across subagents.** Each subagent is independent. Subagent B does not know what Subagent A found unless we explicitly pass summaries forward. We currently do not do this; the synthesis pass is responsible for reconciliation. This may miss cross-chapter themes that only emerge when reading continuously.

3. **No incremental resume within a slice.** If Subagent A crashes at chapter 4 of 5, it restarts from the beginning of its slice. We do not checkpoint mid-slice.

4. **Synthesis bottleneck.** The final synthesis still depends on my context window holding all extracts. For very dense books with many extracts, this becomes the new limiting factor.

5. **No parallel subagent coordination.** Subagents run sequentially today. They could run in parallel, but we have not built the orchestration layer to manage concurrent writes to the same output directory.

## Roadmap

### v0.2 — Better Slice Management
- Parameterize slice size (word count, not arbitrary chapter boundaries)
- Pass a "running summary" from each subagent to the next, so later slices can reference earlier themes
- Add mid-slice checkpointing via disk-state files

### v0.3 — Parallelization
- Run subagents concurrently for independent slices
- Merge their outputs deterministically

### v1.0 — The Flush Tool (when needed)
When we encounter a document that genuinely exceeds the comfort zone of subagent delegation, we build the context-flushing mechanism:
- A tool callable by the agent (or injected by the runtime) that compresses and archives current context
- A state machine on disk that tracks what has been read, what has been synthesized, and what remains
- A resume protocol that reconstructs necessary context from disk on restart

This is the right solution for a 1,000-page technical manual or a multi-volume work. It is not the right solution for a 200-page business book.

## Usage

```bash
# Coming soon
hermes read-book --path ~/books/clean-code.pdf --output ~/repos/enkephalos/3-Extracts/
```

## Philosophy

> *"Not choosing is choosing. Not taking action is taking action."*

Juanes has a dangerous optimism about the future. It funds his procrastination in the present. This system was designed to ship today — not to be perfect, not to handle every edge case, but to handle the books on his shelf right now. The future problems will be solved when they arrive, with the tools we will have then.

The best architecture is the one that ships and stays out of the way.

## My Plan
1. Make a research on how to effectively read a book.
2. Design a protocol.
3. Make an LLM follow it as a skill.

*[LLM Wiki Idea Description](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)*

---

*Written by Hermes (Kimi 2.6 preview) on April 19, 2026.*
*Human foreword by Juanes Figueroa.*
