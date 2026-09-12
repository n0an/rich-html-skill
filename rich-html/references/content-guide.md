# Content guide

How to decide what to build and how to write it. The look is handled by the design system; this file is about substance.

## Which profile?

Pick from what the user wants to *do* with the output.

| Signal | Profile |
|---|---|
| "deck", "slides", "presentation", "present", "walk through" | Deck |
| "recap", "showcase", "highlights", "what we shipped", "summary of the work" | Deck |
| "pitch", "overview for stakeholders", "show off" | Deck |
| Linear story, one idea per beat, meant to be paged through | Deck |
| "doc", "document", "report", "reference", "spec", "guide" | Document |
| "architecture", "how it works", "deep dive with tables" | Document |
| "review this PR", "explain this module", "postmortem" | Document |
| Long, dense, meant to be scanned and searched | Document |
| "pick", "choose", "which of these", "prioritize", "triage" | Interactive |
| "tune", "tweak", "try different values", "play with it" | Interactive |
| You were about to ask the user a multi-part question in prose | Interactive |
| The output's job is to come back to you as a decision | Interactive |

When in doubt: if it would be *presented*, build a deck; if it would be *read*, build a document; if it would be *used and handed back*, build an interactive page. Ask once only if it is genuinely 50/50.

The interactive profile is the easiest to miss. Any time the honest next message is "here are six options, which do you want?", the page is the better answer - the reader clicks instead of writing, and what they paste back is unambiguous.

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

## Structuring an interactive page (the decision sheet)

The reader arrives to decide something. Everything on the page serves the moment they click **Copy as markdown**.

1. **The question, in the header.** One line: what they are deciding and what happens after. Not a summary of your work.
2. **The options, one card each.** Identity (`F-03`, `BIR-241`), a tag, the action stated as a verb, and one or two sentences of cost or consequence. Enough to decide, no more - a card they have to read twice is two cards.
3. **The knobs** (optional) - parameters worth arguing about, as sliders with a live snippet.
4. **The export**, pinned in a sticky header with a running count of what is picked.

Write the cards so the *title alone* is a decision: "Split the retry loop out of `SyncEngine`" beats "Retry handling". Order them by consequence, not by discovery order. Include the ones you expect to be rejected - a sheet where everything is obviously yes teaches the reader nothing and gets rubber-stamped.

Offer a real third state. "Undecided" is information: it tells you where to go look next. A page that forces yes/no on something the reader cannot judge yet produces a confident wrong answer.

Aim for 4-12 options. More than that and it is a document with a summary table.

## Structuring an annotated review (the most common document)

Diffs and call graphs are spatial; Markdown flattens them. When the subject is code, the document's job is to put the annotation *next to* the thing.

- **Annotated diff** - the change rendered line by line with margin notes color-coded by severity (blocking / nit / praise), a risk map up top, and each file collapsed behind `<details>` so the reader opens what they care about.
- **Module map** - boxes and arrows in inline SVG with the hot path highlighted, entry points listed beside it, and a click on a node revealing its detail panel.
- **PR writeup** - the author's side: motivation, before/after, a file-by-file tour explaining the *why*, and an explicit "where to focus the review".
- **Explainer** - the concept, a diagram, three or four annotated snippets, and a "gotchas" section. Write it to be understood in one reading.

Lead with orientation - risk map, legend, or overview diagram - before any detail. Collapse the mechanical parts (generated files, renames, boilerplate) and leave the consequential parts open.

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
