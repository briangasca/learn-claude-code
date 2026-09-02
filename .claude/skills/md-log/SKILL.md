---
name: md-log
description: On-demand session recap — distills this session's important parts (what was covered, what to review, what's next) into a standing Obsidian markdown review file. Invoke explicitly as /md-log [filename]; like visualize, and unlike teach, this never auto-triggers.
disable-model-invocation: true
argument-hint: [filename]
---

# md-log

Produces a **distilled recap**, not a transcript. This is different from — and complementary to — the `teach` skill's own Logging section, which already mirrors every turn verbatim into a `LessonN.md` file as the session happens. Run `/md-log` yourself whenever you want a compact summary of what happened: at the end of a session, before switching topics, or any time you want a "where did we leave off" note. It never runs on its own — that's the point of `disable-model-invocation`.

## Target file

A single, evolving markdown file — default `Review.md` in the project root (the Obsidian vault root), or the filename passed as `$0` if given, e.g. `/md-log OrgoReview.md`. If it doesn't exist, create it. If it does, **read it first, then append** a new dated section — don't overwrite. This file is meant to accumulate a session-by-session study guide across the whole course, not just reflect the latest session.

## Source material

Prefer distilling from the session's own lesson log over re-deriving from the raw conversation:

1. **First, just check this conversation's own context** — the `teach` skill's Logging section asks the user for the lesson filename at the start of the session (it never searches the vault for it), so that filename is almost always already sitting earlier in this same conversation. Reuse it directly; this costs nothing.
2. **Only if that's genuinely not available** (e.g. `/md-log` is being run in a fresh session, or after context was cleared) — ask the user which lesson file to distill, the same way `teach` does. Do NOT glob or read across the vault to guess it; a vault with multiple subjects (e.g. an organic-chemistry folder alongside a CS one) makes guessing both expensive and likely wrong.
3. Once you have the filename: if it exists, `Read` that one file and distill FROM it — it's already filtered to reading-relevant content (teaching prose, quiz Q&A, visuals), with tool-call noise already excluded. If no lesson log exists at all for this session, fall back to distilling directly from the conversation so far.

## What to write

Append a new section, headed with today's date:

```
## Session recap — <YYYY-MM-DD>

### What we covered
<3-8 bullets: the topics/concepts taught this session, in the order taught. Name the actual unconditional truths and derived steps established, not a vague topic label.>

### What to review
- [ ] <a quiz miss, a misconception caught, an "I don't know", or anything that didn't fully land — be specific about WHAT was wrong, not just "review X". Written as an Obsidian task list so items are checkable off once resolved.>

<If a strand was fully solid all session (no misses, edge confirmed), don't manufacture a review item for it — an empty "What to review" section is a genuinely good sign; say so rather than padding it.>

### Visuals from this session
- ![[viz-<slug>-<timestamp>.png|300]] — <one-line caption of what it shows>

<Omit this whole section if no visuals were made this session.>

### What's next
<2-5 bullets: the natural continuation point — the next node(s) on the dependency map that weren't reached, prerequisite gaps still open, or a concrete suggested next topic. This is what should orient the next session in ten seconds of reading.>
```

## Guidelines

- **Distill, don't transcribe.** If you're copying whole sentences out of the lesson log, you're not summarizing — compress each topic to the claim itself, not the explanation that built up to it.
- **Be specific in "what to review."** "Review CIP priority rules" is nearly useless as a note to future-you. "Missed the tie-break rule for two identical first atoms — defaulted to counting total atoms instead of comparing attached-atom sets position-by-position" is something you can actually act on next session.
- **Caption visuals, don't re-embed them large.** The point of this file is to stay skimmable across many sessions; a small thumbnail plus a one-line caption is enough — open the lesson log or the vault directly for the full-size image.
- **This is a standing reference, not a diary.** Keep old sessions' sections intact (never delete past entries), but feel free to note in a new entry that an old "what to review" item is now resolved, rather than leaving it looking perpetually open.
