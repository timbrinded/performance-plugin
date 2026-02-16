# performance-optimization

A Claude Code plugin that provides language-agnostic performance optimization guidance for C++, Rust, and TypeScript.

## Attribution

The content in this skill is distilled from Google's **[Abseil Performance Guide](https://abseil.io/fast/hints.html)** — specifically the *Performance Hints* page and the 25 *Fast Tips of the Week* articles (#7, #9, #21, #26, #39, #52, #53, #60, #62, #64, #70, #72, #74, #75, #79, #83, #87, #88, #90, #93, #94, #95, #97, #98, #99). All credit for the original ideas, techniques, case studies, and latency reference numbers belongs to the Abseil authors (Jeff Dean, Sanjay Ghemawat, Chris Kennelly, and contributors).

This plugin repackages that wisdom into a progressive-disclosure skill format suitable for Claude Code, with cross-language equivalents added for Rust and TypeScript.

## Installation

Add the marketplace in Claude Code:

```
/plugin marketplace add timbrinded/performance-plugin
```

Then install the plugin:

```
/plugin install performance-optimization@timbrinded-performance-plugin
```

Or use the interactive plugin manager (`/plugin`) and browse the **Discover** tab to find and install it.

## What it covers

| Reference file | Topic |
|----------------|-------|
| `philosophy.md` | The critical 3%, performance-aware design, back-of-envelope estimation, latency numbers |
| `measurement.md` | Profiling, microbenchmarking, hardware counters, measurement ROI |
| `techniques-algorithms.md` | Algorithmic complexity, data structure selection, bulk APIs, regex |
| `techniques-memory.md` | Compact structs, field layout, arenas, bit vectors, reducing indirections |
| `techniques-execution.md` | Fast paths, precomputation, deferred work, specialization, caching |
| `techniques-allocations.md` | Allocation reduction, copy avoidance, temporary reuse, object pooling |
| `optimization-process.md` | Project selection, rollout strategy, automation, estimation calibration |
| `language-equivalents.md` | C++ / Rust / TypeScript mapping table for all techniques |

## When to use this

**Good fit:**

- "This endpoint is slow, help me figure out why" — the skill walks through measure-first methodology, helps pick the right profiling tool, and suggests technique categories based on what the profile reveals.
- "I need to pick between a HashMap and a BTreeMap for this lookup table" — the algorithms reference has a data structure decision framework with language-specific recommendations.
- "Estimate whether this batch job can finish in under 10 minutes" — the philosophy reference has latency numbers and back-of-envelope estimation techniques to sanity-check feasibility before writing code.
- "I'm about to optimize this hot loop, what should I think about" — the process reference covers project selection, one-tradeoff-at-a-time rollouts, and reversibility thinking that prevents wasted effort.
- "Port this C++ optimization to Rust" — the language equivalents table maps specific types and patterns (`InlinedVector` → `SmallVec`, `flat_hash_map` → `hashbrown`, arena → `bumpalo`).

**Poor fit:**

- **You need a specific profiling tutorial.** The skill explains *what* to measure and *why*, but does not walk through tool-specific steps like "how to use `perf record` on this binary" or "how to read a Chrome DevTools flame chart." Use the tool's own documentation for that.
- **You need domain-specific optimization.** Database query tuning, GPU shader optimization, ML model inference, network protocol optimization — these have their own bodies of knowledge that this skill does not cover.
- **You are writing TypeScript and want memory layout control.** Roughly 20% of the techniques (cache line optimization, SoA/AoS, SIMD, compiler hints) do not apply to TypeScript at all. The skill marks these honestly as "N/A" but cannot compensate for the runtime not exposing those levers.
- **You want a linter or automated checker.** This is reference material for a thinking agent, not a static analysis tool. It will not flag performance issues in code unprompted.

## Known limitations

**Condensed source material.** The original Abseil content spans 25+ detailed articles with rich case studies, production anecdotes, and nuanced discussion. This skill distills that into ~9,000 words of reference material. Some depth and context from the originals is inevitably lost — particularly the specific Google-scale examples that motivate each technique. When a recommendation here seems surprising or under-justified, read the original article at [abseil.io/fast](https://abseil.io/fast/hints.html) for the full reasoning.

**Cross-language equivalents are best-effort.** The Abseil authors are C++ performance experts writing for C++ engineers. The Rust and TypeScript equivalents were added by translation, not by domain experts in those ecosystems. Most mappings are straightforward (`string_view` → `&str`, SwissTable → `hashbrown` which is literally the same algorithm), but edge cases or idiomatic alternatives may exist that are not captured here.

**Static snapshot.** The Abseil performance guide is actively maintained (some articles were updated as recently as late 2025). This plugin is a point-in-time snapshot that will drift from the source. If a recommendation seems outdated, check the original.

**Not tested in optimization workflows.** The skill has been structurally validated (correct frontmatter, progressive disclosure, writing style) but has not been pressure-tested in real optimization sessions. The decision tree routing and reference completeness may have gaps that only surface in practice.

**Methodology-heavy, implementation-light.** The strongest content is the *process* wisdom — how to think about optimization, when to measure, how to structure rollouts. The technique references cover *what* to do but are lighter on *how* to implement it step by step. This is intentional (implementation details vary by codebase) but means the skill works better as a thinking framework than as a cookbook.

## How it works

The skill triggers when you mention performance-related terms ("optimize", "make faster", "slow code", "cache misses", etc.). `SKILL.md` loads as a lean router (~930 words) with a decision tree that points to the appropriate reference file based on your problem. Reference files load on demand.

## Structure

```text
performance-skill/
  .claude-plugin/
    marketplace.json
  plugins/
    performance-optimization/
      .claude-plugin/
        plugin.json
      skills/
        performance/
          SKILL.md
          references/
            philosophy.md
            measurement.md
            techniques-algorithms.md
            techniques-memory.md
            techniques-execution.md
            techniques-allocations.md
            optimization-process.md
            language-equivalents.md
```

## License

The original Abseil content is published by Google under [its terms](https://abseil.io). This derivative plugin is provided as-is for personal use.
