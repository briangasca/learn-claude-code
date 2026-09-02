---
name: visualize
description: "On-demand visual for a lesson — a diagram, geometric picture, or real-world structure (chair conformations, Newman projections, Lewis structures, molecules) — that renders inline in the Obsidian log. Invoke explicitly as /visualize <brief>; unlike teach this never auto-triggers, so the teacher will suggest one but never call it on your behalf. Outsources authoring+rendering, or web search+verification for real structures, to a maker subagent that verifies the image by looking at it, then embeds the returned file."
disable-model-invocation: true
argument-hint: <what to visualize>
---

# Visualize

A picture earns its place only when it shows something words can't — shape, structure, direction, relationship, geometry. This skill produces ONE such picture, guarantees it is **correct** (the maker renders it and looks at it before returning), and drops it into the lesson so it renders inline in the Obsidian log file.

**This only runs when explicitly invoked as `/visualize <brief>` — it never auto-triggers.** Unlike `researcher`, which `teach` dispatches on its own judgment, visualizing costs real tokens for a render-and-iterate loop that isn't always worth it, so the decision to spend that budget belongs to the user, not the model. When `teach` notices a spot where a picture would clearly help, it says so and suggests running `/visualize` with a concrete brief — it does not invoke this skill itself. `disable-model-invocation` enforces that at the tool level, the same way it does for `/md-log`.

You are the **creative director** for turning the given brief into one clean, correct picture. You decide the exact idea and distill it to its fewest carrying elements. A **maker subagent** does the authoring, rendering, and visual verification, then hands you back what you need to finish the job — but what that is, and what you do with it, differs by maker: `mermaid-maker` never touches a file and returns only its source, already shown live via its own browser preview; `svg-maker`/`structure-finder` publish a PNG you still need to `Read` yourself to show it live, then log separately for Obsidian. See "Show it" below.

## When a brief is a good candidate (and when it isn't)

This teaching system builds a **dependency graph in the learner's head** — axioms at the root, derived facts hanging off them. A visual is powerful exactly when it makes that structure (or a geometry) visible. A good brief is:

- A **structure or relationship**: dependencies, a system with parts and arrows, a flow/pipeline, a sequence of exchanges, a state machine, a tree/hierarchy, a comparison, a containment (what's inside vs outside).
- **Spatial or geometric**: coordinate geometry, a number line, vectors, a function's shape, a physical arrangement.

If the brief is something prose or a single equation already carries, say so and skip it rather than force a picture — a decorative diagram that just restates a sentence adds noise and a chance to be wrong. A missing visual is cheaper than a false one.

## Choose the maker

Three makers, defined in `.claude/agents/`:

- **`mermaid-maker`** — structural/relational visuals: dependency graphs, flowcharts, sequence/state/ER/class diagrams, trees, mindmaps, timelines. The default for abstract structure and fits the dependency-graph pedagogy directly.
- **`svg-maker`** — spatial/geometric visuals Mermaid can't lay out: exact coordinates, geometry figures, number lines, vectors, plots, custom shapes.
- **`structure-finder`** — *finds* an existing, verified image instead of drawing one. Reach for this before mermaid-maker/svg-maker whenever the picture is a **real-world structure governed by domain drawing conventions**, not an abstraction you're free to compose: chair conformations, Newman projections, Lewis structures, skeletal/wedge-dash structures, orbital or resonance diagrams, spectra, named apparatus. These are exactly the shapes generated diagrams get subtly wrong (wrong wedge/dash meaning, wrong ring perspective, wrong eclipsed/staggered spacing) even when they render cleanly — a correct rendering already exists online, so authoring a new one from scratch is strictly worse than finding one and verifying it.

Rule of thumb: **is this a real thing with an established correct drawing (a specific molecule, conformation, or apparatus)? → `structure-finder`.** Otherwise, is it *nodes-and-edges / relationships*? → `mermaid-maker`. Is it *positions-and-shapes / geometry you're composing freely*? → `svg-maker`.

This split matters most for organic chemistry: chair conformations, Newman projections, and Lewis structures should default to `structure-finder`, not `mermaid-maker`/`svg-maker`. Only use the generating makers for one of these if the user explicitly asks for a custom-drawn version instead of a real image (e.g. they want a specific, unusual case no existing figure covers).

## Brief the maker well: one idea, fewest elements

The most common failure is **cramming** — every extra label makes the picture harder to read AND harder to lay out correctly. Before briefing, prune to the fewest elements that carry the idea, and for each ask: *"if I delete this, is the idea still clear?"* If yes, delete it.

Give the maker the concept AND the concrete elements you want — not a vague topic, and not a long checklist.

- BAD: "make a diagram about how TCP works"
- GOOD: "graph TD: a node 'packet' at the top; arrows down to 'ordering' and 'retransmit on loss'; both arrows down into 'reliable stream'. No title. Show that reliability is built FROM packets, not alongside them."

Keep the idea intact but trust the maker to compose; if your brief lists more than ~5–7 elements, cut it first.

## Invoke

Dispatch the maker with the `Agent` tool, subagent_type set to the maker's name:

```
Agent(subagent_type="mermaid-maker", prompt="<your minimal, concrete brief>")
```
```
Agent(subagent_type="svg-maker", prompt="<your minimal, concrete brief>")
```
```
Agent(subagent_type="structure-finder", prompt="<the exact molecule/conformation/structure you need, precisely — e.g. 'Newman projection of butane looking down C2→C3, gauche conformation, methyl groups 60° apart'>")
```

`svg-maker` and `structure-finder` own their own render/search loop — they author or find the source, render or download it to a PNG, **look at it with `Read` and iterate until it is correct and clean**, publish it into `viz/` with a unique filename, and end their response with:

```
RESULT:
filename: viz-<slug>-<timestamp>.png
path: <cwd>/viz/viz-<slug>-<timestamp>.png
```

`structure-finder` returns one extra field, since the image is someone else's work:

```
RESULT:
filename: viz-<slug>-<timestamp>.png
path: <cwd>/viz/viz-<slug>-<timestamp>.png
source: <URL the image came from>
```

`mermaid-maker` works differently — no `viz/` file at all. It renders through the `claude-mermaid` plugin (opening a live browser preview the human already watches while it iterates) and, on success, ends its response with nothing but the finalized Mermaid source in a fence:

```mermaid
<the exact, final diagram source>
```

Any maker returning `RESULT: NONE` means it couldn't produce a correct picture of the brief — simplify or rethink, try a different maker (a `structure-finder` miss can often become an `svg-maker` brief, and `mermaid-maker` failing on something spatial belongs to `svg-maker` too), or decide the visual isn't worth it. Never hand-author or fake a diagram yourself, and never accept an image or diagram you haven't had a maker actually verify.

## Show it — the flow depends on which maker you used

**From `mermaid-maker`: nothing left to do live, then log the source.** The live browser tab it opened while iterating already showed the diagram to the human — that's a real window on their desktop, not something confined to the subagent's own context, so it doesn't matter that the rendering happened inside a subagent call. There is no `Read`-a-PNG step for this maker. All that's left:

- Mention the diagram in a sentence in your reply, same as always, but don't try to embed it in the chat text itself — there's nothing to embed; the browser tab was the display.
- Log it in the Obsidian lesson file (per the `teach` skill's Logging section) as the `mermaid`-fenced source, verbatim, exactly as `mermaid-maker` returned it. Obsidian renders `mermaid` fences natively — crisp at any zoom, no raster artifacts — which is strictly better than a flattened image and is the entire reason this maker never produces one.

**From `svg-maker` or `structure-finder`: two separate steps, two separate mechanisms**, because unlike Mermaid there's no live-preview tool and no Obsidian-native rendering for raw SVG or a found photo — an actual PNG file has to do both jobs, and chat and Obsidian need it delivered two different ways:

- **The live chat you're having right now** is plain Markdown text (CommonMark/GFM) — it has no way to pull in a local image file by writing text. Writing `![[filename.png|500]]` or even standard `![alt](path)` in your chat reply will NOT display a picture there; it will just print that literal text, which is a bug, not a stylistic embed.
- **The Obsidian lesson log file** is a real Obsidian vault note, and Obsidian's wikilink embed syntax genuinely does render there.

So do both, every time:

1. **Show it live, in your own turn, with `Read`.** Immediately after the maker returns its `RESULT`, call the `Read` tool yourself on the returned `path` — not inside a subagent, in your own top-level turn. This is what actually puts the picture on screen in the conversation; it's the same mechanism you'd use to look at a screenshot. Introduce it with a sentence first ("Here's the chair conformation with the methyl equatorial:"), then the `Read` call, then continue teaching underneath it.
2. **Log it for Obsidian, with the wikilink embed**, when you append this turn to the lesson log file:
   ```
   ![[viz-<slug>-<timestamp>.png|500]]
   ```
   Obsidian resolves it by filename anywhere in the vault (the maker saves into the project's `viz/` folder, which is inside the vault). Width `|500` is a good default; use larger for dense diagrams.

**For a `structure-finder` image, also cite the `source` it returned** — this one is someone else's work, not something the maker authored. Say it in prose alongside the live `Read`, and include it in the log entry too:

```
![[viz-<slug>-<timestamp>.png|500]]
*Source: [libretexts.org](https://...)*
```

## Why this is reliable

- Every maker verifies by **actually looking** before handing anything back — `svg-maker`/`structure-finder` at a rendered PNG, `mermaid-maker` at a PNG it renders purely for its own eyes and never saves. "Renders fine but says something false" is caught before it reaches the learner either way.
- `structure-finder` never returns an image it hasn't **downloaded and looked at against the specific brief** — a plausible-looking search result is not the same as a verified one, and it will reject wrong conformers/substituent positions rather than settle.
- `svg-maker`/`structure-finder` always publish `.png` (rasterizing even from an SVG source), so what got verified is pixel-identical to what both `Read` and Obsidian display later — no re-render, re-fetch, or vector-vs-raster drift.
- `mermaid-maker` skips files entirely — the source Obsidian renders is the exact same source that was verified, by construction, since there's no export/rasterize/save step in between to drift.
- Unique filenames keep Obsidian's by-filename embed resolution unambiguous for the two makers that use them.

> `mermaid-maker` renders through the `claude-mermaid` plugin's `mermaid_preview` tool (live browser preview while iterating, backed by `npx @mermaid-js/mermaid-cli`) and never writes a file into this project. `svg-maker` renders via `Bash` through `rsvg-convert` (fallback: ImageMagick's `magick`). `structure-finder` searches with `WebSearch`/`WebFetch`, downloads with `curl`, and rasterizes with the same `rsvg-convert`/`magick` fallback. You don't render or search anything yourself — for `mermaid-maker` you just take the source and log it; for the other two, you `Read` the file to show it live and write the wikilink into the log.
