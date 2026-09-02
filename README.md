# learn

An AI learning system built on two teaching principles, from [How I Use AI to Learn Things](https://www.youtube.com/watch?v=kzcI5F4tGiU): **unconditional truths first**, and **"how could I have discovered this?"**

Originally a [`pi`](https://github.com/earendil-works/pi) configuration ([amosblomqvist/learn](https://github.com/amosblomqvist/learn)); this is the same system ported to run natively on **[Claude Code](https://claude.com/claude-code)**, so it runs on your Claude subscription instead of a separately-billed API key.

## What's in it

- `.claude/skills/teach/` — the teaching philosophy and the probe → plan → teach process
- `.claude/skills/visualize/` — `/visualize <brief>`, run on demand: drops a correct, minimal visual into the lesson (`teach` will suggest it, but never runs it for you)
- `.claude/skills/md-log/` — `/md-log`, run on demand: distills the session into a running Obsidian review file
- `.claude/agents/researcher.md` — web researcher; verifies facts before they're taught
- `.claude/agents/mermaid-maker.md` — authors Mermaid diagrams, live-previewed in your browser via the `claude-mermaid` plugin
- `.claude/agents/svg-maker.md` — hand-authors SVG for spatial/geometric pictures Mermaid can't lay out
- `.claude/agents/structure-finder.md` — finds and verifies real chemistry/science structure images from the web (chair conformations, Newman projections, Lewis structures, ...) instead of drawing them

## Requirements

1. **[Claude Code](https://claude.com/claude-code)** — CLI, desktop app, or web — signed in with your Claude.ai subscription (Pro or Max). Usage runs against that subscription, not a separate API key.
2. **The `claude-mermaid` plugin**, for live-previewed Mermaid diagrams:
   ```
   /plugin marketplace add veelenga/claude-mermaid
   /plugin install claude-mermaid@claude-mermaid
   ```
3. **`rsvg-convert`** (preferred) or **ImageMagick** (`magick` on your `PATH`) — used by `svg-maker` and `structure-finder` to rasterize SVGs to PNG. Most systems have one already; ImageMagick (https://imagemagick.org) is the easier install if not.
4. **[Obsidian](https://obsidian.md)** (optional but recommended) — lesson logs are written as Obsidian notes: callouts for the teaching exchange and quiz Q&A, native `mermaid` rendering, and `![[...]]` image embeds all assume the project folder is (or is inside) an Obsidian vault.

## Install

Copy `.claude/agents/` and `.claude/skills/` from this project into the `.claude/` folder of wherever you want to learn — a fresh Obsidian vault works well. Claude Code picks up project skills and agents automatically; no build step, no `npm install`.

## Use it

Just ask, in Claude Code, inside that project:

> teach me \<whatever\>

That triggers the `teach` skill, which probes what you already know, proposes a plan, and teaches it node by node — dispatching `researcher` to verify anything it isn't sure of. It'll suggest a visual when one would clearly help, but never spends the tokens to make one without you asking.

Run `/visualize <brief>` any time you want a diagram or a found structure image dropped into the lesson, and `/md-log` any time you want a compact recap of the session — what was covered, what to review, what's next — appended to a standing `Review.md`, separate from the full per-lesson transcript the `teach` skill keeps as it goes.

## Note

The teaching philosophy in `.claude/skills/teach/SKILL.md` is written for one specific learner. Edit it to fit how you learn.
