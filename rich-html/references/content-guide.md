# Content guide

How to decide what to build and how to write it. The look is handled by the design system; this file is about substance.

## Deck or document?

Pick the profile from what the user wants to *do* with the output.

| Signal | Profile |
|---|---|
| "deck", "slides", "presentation", "present", "walk through" | Deck |
| "recap", "showcase", "highlights", "what we shipped", "summary of the work" | Deck |
| "pitch", "overview for stakeholders", "show off" | Deck |
| "doc", "document", "report", "reference", "spec", "guide" | Document |
| "architecture", "how it works", "deep dive with tables" | Document |
| Long, dense, meant to be scanned and searched | Document |
| Linear story, one idea per beat, meant to be paged through | Deck |

When in doubt: if it would be *presented*, build a deck; if it would be *read*, build a document. Ask once only if it is genuinely 50/50.

## Structuring a "completed work" showcase (the most common deck)

This is the default ask: "make an HTML deck of what we did." A strong arc:

1. **Title** - the headline outcome in one line, plus a short subtitle of what this is. Add a meta row: outcome, verdict, date.
2. **The headline** - the single most important result, backed by 2-4 cards with concrete proof (PR number, tests passing, what shipped).
3. **What changed / what users get** - the substance, as bullets or cards. Be specific.
4. **How it works** (optional) - a Mermaid flow or sequence diagram if there is a pipeline worth showing.
5. **The hard part** (optional) - the investigation, the trap, the decision. Real engineering stories have tension; show it.
6. **Takeaways** - 3-4 cards of what this means or what was learned.
7. **Closing** - restate the outcome with receipts (PR on main, tests green, etc.).

Aim for 6-12 slides. One idea per slide. If a slide has two ideas, split it.

## Structuring an agent / research-loop recap

A distinct flavor of deck: the morning review of an autonomous or long-running session (a research loop, a sweep of experiments, an overnight build). The reader wants the truth fast, the artifacts in hand, and a decision to make. This is where download buttons earn their keep.

A strong arc:

1. **Where we are** - the goal, elapsed time, and a blunt one-line verdict (on track / slipping / failed).
2. **Key wins** - what actually moved, with numbers. How far did the baseline get pushed?
3. **What did not work** - failed branches, dead ends, and why. Do not hide these; they are the point.
4. **Honest reflection** - the hard questions, answered candidly:
   - Are we actually approaching the goal, or plateauing?
   - Is the validation / reward badly formulated? Are we reward hacking?
   - What was the most unexpected thing we hit?
5. **The artifacts** - download buttons for the best experiments, result files, and logs so the reader can inspect them directly (`references/design-system.md`).
6. **Proposals** - concrete next moves: reformulate validation, change the search, freeze a baseline, stop.

Tone: a sharp colleague reporting back, not a hype reel. The value is candor plus clickable receipts. When the deck links to artifacts, serve it on a local port so the buttons work in the browser (see SKILL.md Output).

## Structuring a document (architecture / report)

1. **Title + subtitle** - what this documents and the one-line framing.
2. **Orientation** - a legend, an ASCII or Mermaid overview, or a "layers" diagram so the reader has a map before details.
3. **Body sections** - one `<h2>` per topic. Mix prose, tables, diagrams, and callout notes. Tables are excellent for catalogues (modules, providers, options).
4. **Rules / principles** - numbered list of the invariants the structure enforces.
5. **Quick reference** - a "if you want to X, do Y" table at the end pays for itself.

## Writing that lands

- **Lead with the result, not the journey.** "Shipped on-device LLM text processing" beats "We explored several options."
- **Use real numbers.** "28 commits, 18 tests green, PR #356" is credible; "lots of work" is not.
- **Short lines.** A deck bullet is one breath. A card paragraph is 1-2 sentences.
- **Bold the nouns that matter** inside a line so it skims. Keep the rest muted.
- **Color carries meaning:** green = shipped / win, amber = caution / cost, rose-red = killed / risk, violet / teal / blue = neutral accent. Be consistent within one file.
- **Callout notes** (the bordered boxes) are for the one insight per section you want remembered. Do not overuse them.
- **Cut chrome you will not fill.** An empty card or a placeholder pill reads as unfinished. Delete unused components.

## Honesty

Report what actually happened. If something was reverted, parked, or failed, say so - a deck that shows a clean revert with reasoning is more credible than one that pretends everything merged. Do not invent metrics; if you do not have a number, describe the outcome qualitatively instead.
