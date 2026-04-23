# Daily Reflection Tree

A deterministic end-of-day reflection tool. No LLM at runtime. Same answers → same path → same reflection. Every time.

## Structure

```
/tree/
  reflection-tree.json    ← Full tree data (37 nodes)
  tree-diagram.md         ← Mermaid flowchart of all branches

/agent/
  index.html              ← Self-contained web agent (open in browser, no server needed)

/transcripts/
  persona-1-victor-transcript.md    ← Victor / Contributing / Altrocentric path
  persona-2-victim-transcript.md    ← Victim / Entitled / Self-Centric path

write-up.md               ← Design rationale (2 pages)
README.md                 ← This file
```

## Running the Agent

**No installation required.** The agent is a single HTML file.

```bash
open agent/index.html
# or: double-click it in your file manager
```

Works in any modern browser. No dependencies, no build step, no API calls.

## Reading the Tree

The tree is defined in `tree/reflection-tree.json`. Each node has:

| Field | Description |
|-------|-------------|
| `id` | Unique identifier |
| `parentId` | Parent node (builds hierarchy) |
| `type` | `start`, `question`, `decision`, `reflection`, `bridge`, `summary`, `end` |
| `text` | Displayed text. `{A0_OPEN}` interpolates earlier answers |
| `options` | Fixed choices for question nodes (array in JSON) |
| `routing` | Decision logic for decision nodes |
| `signals` | Per-option signal tags: `axis1:internal`, `axis2:contribution`, etc. |
| `signal` | Signal emitted by reflection nodes |
| `next` / `target` | Jump target for reflections and bridges |

### Signal Tallying

As the employee answers, signals accumulate:

```
axis1: { internal: N, external: M }
axis2: { contribution: N, entitlement: M }
axis3: { altrocentric: N, selfcentric: M }
```

Decision nodes route based on the current dominant signal (higher count wins; ties go to the first key).

### Interpolation

Any `{NODE_ID}` in text is replaced at render time with the employee's earlier answer for that node.

Example: `You said "{A0_OPEN}"` → `You said "Draining"`

## Tree Stats

| Metric | Count |
|--------|-------|
| Total nodes | 37 |
| Question nodes | 11 |
| Decision nodes | 11 |
| Reflection nodes | 7 |
| Bridge nodes | 5 |
| Summary nodes | 1 |
| Start / End nodes | 2 |
| Axes covered | 3 (Locus, Orientation, Radius) |
| Possible unique paths | 12 |
| Options per question | 4–5 |

## The Three Axes

| Axis | Spectrum | Psychology |
|------|----------|------------|
| 1 — Locus | Victim ↔ Victor | Rotter (1954) Locus of Control; Dweck (2006) Growth Mindset |
| 2 — Orientation | Entitlement ↔ Contribution | Campbell et al. (2004) Psychological Entitlement; Organ (1988) OCB |
| 3 — Radius | Self-Centric ↔ Altrocentric | Maslow (1969) Self-Transcendence; Batson (2011) Perspective-Taking |

## Design Principles

- **No moralizing.** The tree reframes, it doesn't grade. Someone on the "victim" end leaves with self-awareness, not shame.
- **No free text.** Every question has predefined, equally plausible options. The hard work was writing options that genuinely capture the spectrum.
- **No LLM at runtime.** All intelligence is encoded in the structure. The summaries are template strings selected by signal tallies.
- **Axes flow as one conversation.** Each bridge explicitly connects the insight from the previous axis to the opening of the next.
