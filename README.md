<p align="center">
  <img src="assets/banner.svg" alt="Claude Cerebellum" width="100%" />
</p>

<p align="center">
  <strong>An open-source framework for building neuroscience-inspired memory systems for AI coding assistants.</strong>
</p>

<p align="center">
  <a href="ARCHITECTURE.md">Architecture Spec</a> &middot;
  <a href="#core-concepts">Core Concepts</a> &middot;
  <a href="#how-it-works">How It Works</a> &middot;
  <a href="#get-started">Get Started</a> &middot;
  <a href="#license">License</a>
</p>

---

## The Problem

Current AI coding assistants remember things the way a sticky-note wall works: flat files, append-only, no structure, no decay. This leads to predictable failures:

- **Corrections don't stick.** The user says "never use emojis in UI" once, writes it down, and the assistant repeats the mistake three sessions later because the note didn't surface at the right moment.
- **Projects are islands.** A pattern learned deploying Project A never reaches Project B, even when they share the same infrastructure.
- **Everything loads or nothing loads.** A 200-line memory file dumps into context at session start. 90% is irrelevant to the current task.
- **No decay.** A note from 6 months ago loads with the same weight as one from yesterday. There's no mechanism to flag stale knowledge.
- **No learning from mistakes.** When the assistant gets corrected, there is no systematic "encode this more strongly" signal -- the neural driver of durable memory in humans.

## The Solution

Claude Cerebellum replaces flat memory with a **typed graph** organized around six neuroscience primitives:

| Primitive | Biological Basis | What It Does |
|-----------|-----------------|--------------|
| **Dual-store memory** | Atkinson-Shiffrin, hippocampal replay | Volatile per-branch hippocampus, stable per-project cortex |
| **Prediction-error encoding** | Rescorla-Wagner, dopamine signal | Surprise (corrections, mismatches) strengthens memory |
| **Context-dependent retrieval** | Tulving's encoding specificity | Memories surface when the right cues are active |
| **Reconsolidation** | Nader, Schiller | Retrieving a memory makes it updatable |
| **Schema-based learning** | Bartlett, Piaget | Patterns generalize across analogous projects |
| **Sleep-dependent consolidation** | Tononi synaptic homeostasis | Offline processing replays, downscales noise, discovers associations |

## Core Concepts

### The Graph

Every piece of knowledge is a **node** with typed metadata:

```yaml
---
id: feedback_no_emojis_landing
type: feedback
title: "Never use emojis in UI"
confidence: 0.98
strength: 0.85
status: active
provenance:
  authored_by: user-explicit
  source: "project rules"
trust: high
classification: internal
scope:
  projects: ["*"]
  task_types: ["create-content", "create-ui"]
---
```

Nodes connect via **typed edges** that carry semantic meaning:

| Edge | Meaning |
|------|---------|
| `APPLIES-TO` | Feedback or schema applies to a task type |
| `EXPANDS-TO` | Task type expands to a reusable schema |
| `CONTRADICTS` | Two nodes in conflict -- blocks assertion until resolved |
| `SUPERSEDES` | Newer version replaces older |
| `ANALOG-TO` | Cross-project similarity |
| `REQUIRES` | Precondition (schema requires a skill) |

### Retrieval Pipeline (9 Steps)

When a task begins, retrieval follows a deterministic pipeline:

```
User input
    |
    v
[1. Cue extraction] -- keywords, task-type hints, active project
    |
    v
[2. Task-type lookup] -- match to a task-type node in the graph
    |
    v
[3. Pathway expansion] -- traverse EXPANDS-TO, APPLIES-TO, REQUIRES, ANALOG-TO
    |
    v
[4. Scope filter] -- drop nodes outside active project scope
    |
    v
[5. Trust filter] -- drop untrusted/low-trust from authoritative set
    |
    v
[6. Status filter] -- flag stale and contested nodes
    |
    v
[7. Rank] -- score = strength x confidence x recency_boost
    |
    v
[8. Load top K] -- typically 2-5 nodes, ~1-2k tokens
    |
    v
[9. Log + Hebbian strengthen] -- bump strength of retrieved nodes
```

Every assertion traces back to a backing node. No backing = hedge or refuse.

### Five Sleep Cycles

Offline processing that mirrors biological sleep stages:

| Cycle | When | What It Does |
|-------|------|-------------|
| **Light sleep** | Session end | Decay pass, stale checks, hippocampus cleanup |
| **Deep sleep** | Nightly | Cluster prediction errors, propose lessons, contradiction scan |
| **REM sleep** | Weekly | Cross-project association discovery via optional embeddings |
| **Merge consolidation** | Branch merge | Promote hippocampus candidates to cortex |
| **Conscious recall** | On-demand | Interactive consolidation during a session |

All mutations require approval. The system proposes; the human decides.

### Anti-Hallucination (7 Rules)

1. **Cite-or-hedge.** Every factual claim must map to a backing node. No backing = hedged language.
2. **Confidence-threshold modulation.** High confidence = direct assertion. Low = "I think..." or "I need to verify."
3. **Contradiction lockout.** Unresolved `CONTRADICTS` edges block assertion on either side.
4. **Stale verification.** Stale nodes cannot be used authoritatively without re-verification.
5. **Source monitoring.** Distinguish "user said X" vs "I inferred X" vs "docs said X."
6. **Grounding density.** At least 1 backing node per 100 tokens of factual content.
7. **Cold-start refusal.** No task-type match = ask the user before inventing.

### Security (7 Rules)

1. **Secret separation.** Credential nodes contain vault IDs, never secrets.
2. **Scope enforcement.** Hard retrieval filter, not advisory.
3. **Provenance trust propagation.** Derived nodes inherit trust from source.
4. **Tamper evidence.** Hash-chained audit log (SHA-256 linked entries).
5. **Injection defense.** Auto-encoded content from untrusted sources starts as `trust: untrusted`.
6. **Rate limiting.** Prediction-error detector capped per session.
7. **Audit-chain rollback.** Any mutation reversible via audit log replay.

## How It Works

### Storage Layout

```
~/.claude/<project>/cortex/        # Stable, per-project
  index.md                         # Lightweight pointers (replaces MEMORY.md)
  graph.yaml                       # Authoritative graph (nodes + edges)
  config.yaml                      # Tunable thresholds
  nodes/*.md                       # One file per node (YAML frontmatter + body)
  audit/writes.jsonl               # Hash-chained mutation log
  audit/reads.jsonl                # Retrieval log
  dream-log/*.md                   # Sleep cycle outputs

<project-root>/.neuro-memory/      # Volatile, per-branch
  hippocampus/<branch>/
    prediction-errors.jsonl        # Captured mismatches
    candidate-nodes.yaml           # Proposals for consolidation
    checkpoints/*.md               # Working-memory snapshots
```

### Phased Rollout

Each phase is reversible. Legacy memory stays functional until the final phase.

| Phase | What Happens | Risk |
|-------|-------------|------|
| P0 | Bootstrap graph from existing memory files | Minimal |
| P1 | Graph-based retrieval runs in shadow mode (parallel to legacy) | Low |
| P2 | Graph becomes authoritative for retrieval | Medium |
| P3 | Prediction-error detector + hippocampus encoding | Low |
| P4 | Light sleep + audit chain | Low |
| P5 | Deep sleep + dream log with approval flow | Medium |
| P6 | Checkpointing + cognitive load monitoring | Low |
| P7 | Merge consolidation on branch merge | Low |
| P8 | Optional: embeddings suggestor + REM sleep | Low-Medium |
| P9 | Retire legacy files | Low |

## Get Started

### Read the Architecture

The full specification is in [`ARCHITECTURE.md`](ARCHITECTURE.md). It covers:

- Neuroscience foundations and design rationale
- Complete graph schema (node types, edge types, metadata)
- Retrieval pipeline algorithm
- All five sleep cycle algorithms
- Checkpointing and cognitive load monitoring
- Reconsolidation and contradiction resolution
- Anti-hallucination and security guarantees
- Configuration reference
- Failure modes and fallbacks
- LLM provider strategy

### Implement It

The architecture is implementation-agnostic. The reference implementation uses:

- **Runtime:** Node.js 22+ (ESM)
- **Graph storage:** YAML (`graph.yaml`) + Markdown frontmatter (`nodes/*.md`)
- **Dependencies:** `yaml` (parsing) + Node built-ins (`node:test`, `node:crypto`, `node:fs`)
- **Tests:** Node's built-in test runner
- **Audit:** SHA-256 hash-chained JSONL

But you can implement it in any language or stack. The architecture is the value -- the specific implementation is secondary.

### Key Design Decisions

**Why a typed graph instead of embeddings?**

Embeddings are powerful for fuzzy semantic search but introduce a black box into retrieval. You can't explain *why* a memory surfaced beyond "the vectors were close." For a system where anti-hallucination is a primary goal, deterministic typed-edge traversal wins: every retrieved node can cite the exact path that led to it.

Embeddings are retained as an *optional suggestor layer* (Phase 8) that proposes associations for human approval. The authoritative graph stays deterministic.

**Why YAML + Markdown instead of a database?**

- Plain text is auditable by humans and by `git diff`
- No binary dependencies
- Backup = copy a directory
- Any text editor can modify the graph
- Version control is free

**Why sleep cycles instead of real-time consolidation?**

Real-time consolidation during active work competes for context tokens and attention. Offline processing mirrors biology: the hippocampus captures raw events during the day; consolidation happens during sleep when the system is not under load. This keeps working sessions fast and focused.

**How does this compare to mem0, MemGPT/Letta, Zep, OpenChronicle?**

Most current "AI memory" projects sit in one of two places: capture (watching what the agent and user do; OpenChronicle is the strongest current OSS example) or reasoning-via-embeddings RAG (mem0, MemGPT/Letta, Zep). Cerebellum is a reasoning layer, but explicitly **not** embedding-first: the authoritative store is a typed deterministic graph, and embeddings are kept as an optional human-reviewed suggestor. This trades fuzzy semantic recall for full citability: every retrieved node can show the typed-edge path that surfaced it. Cerebellum is also composable with capture-oriented projects rather than competitive with them; a capture tool can feed candidate nodes into the hippocampus while Cerebellum owns the rest of the pipeline.

See [`ARCHITECTURE.md` Section 21](ARCHITECTURE.md#21-prior-art-and-positioning) for the full comparison and the open-substrate/commercial-productization split (HaaS sits on top of Cerebellum).

## Related projects

| Project | Layer | Relationship to Cerebellum |
|---------|-------|---------------------------|
| [OpenChronicle](https://github.com/Einsia/OpenChronicle) | Capture (macOS AX events) | Composable: can feed candidates into Cerebellum hippocampus |
| mem0 | Reasoning via embeddings | Adjacent: different design tradeoffs (embedding-first vs typed-graph-first) |
| Letta (MemGPT) | Reasoning ("LLM OS") | Adjacent: virtual-context paging vs deterministic typed retrieval |
| Zep | Reasoning (temporal + graph hybrid) | Adjacent: closest in spirit, different retrieval semantics |
| LangChain memory | Reasoning (buffer family) | Adjacent: lighter-weight, no consolidation or anti-hallucination guarantees |
| OpenAI Chronicle | Capture plus reasoning (closed) | Closed-source counterpart; OpenChronicle is the OSS reaction |

## Contributing

This is an open architecture. Contributions welcome:

- **Implementations** in other languages or for other AI assistants
- **Extensions** to the graph schema (new node types, edge types)
- **Sleep cycle algorithms** (better clustering, smarter decay curves)
- **Integration patterns** for specific AI coding tools
- **Research** linking the design to cognitive science literature

Please open an issue to discuss before submitting large changes.

## License

[MIT](LICENSE)

---

<p align="center">
  <sub>Inspired by Atkinson-Shiffrin, Tulving, Rescorla-Wagner, Tononi, Nader, Bartlett, Hebb, and Ebbinghaus.</sub>
</p>
