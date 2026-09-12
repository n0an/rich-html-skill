# Inline SVG diagrams

Mermaid writes the diagram for you. Inline SVG lets you *say more in it* - and costs nothing at load. Both belong in the skill; pick per diagram.

## Mermaid or SVG?

| The diagram is... | Use |
|---|---|
| A graph you would rather not lay out by hand (10+ nodes, dependency tree) | Mermaid |
| A sequence across components | Mermaid |
| A state machine or lifecycle | Mermaid |
| Annotated - labeled edges, sub-labels inside nodes, a highlighted hot path | **SVG** |
| Illustration with no graph structure (a figure for an explainer) | **SVG** |
| In a file that must work offline with zero network | **SVG** |
| In a deck slide and you would rather not think about the render gotcha | **SVG** |

Rough rule: **Mermaid for structure, SVG for annotation.** If you find yourself fighting Mermaid to put a word on an edge or a second line inside a node, stop and draw it.

SVG also removes the CDN `<script>`, so the file is genuinely self-contained, and it renders inside a `display:none` slide without the zero-size collapse Mermaid suffers (`references/mermaid.md`).

## Skeleton

```html
<svg class="flow" viewBox="0 0 620 920" role="img" aria-label="Deploy pipeline">
  <defs>
    <!-- one marker per arrow color; markers do not inherit the path's stroke -->
    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5"
            markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--muted)"/>
    </marker>
    <marker id="arrow-rose" viewBox="0 0 10 10" refX="9" refY="5"
            markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--rose)"/>
    </marker>
  </defs>

  <!-- edges first, so nodes paint over the line ends -->
  <path class="edge" d="M310,56 L310,92"/>
  <path class="edge fail" d="M268,294 C190,294 150,294 150,212"/>
  <text class="lbl" x="138" y="260">fail → status</text>

  <!-- nodes -->
  <g class="node" data-k="ci">
    <rect x="210" y="92" width="200" height="48"/>
    <text x="310" y="112" text-anchor="middle">CI · lint + typecheck</text>
    <text class="sub" x="310" y="128" text-anchor="middle">~2 min · ci.yml</text>
  </g>
</svg>
```

```css
.flow{width:100%;height:auto;max-width:100%}
.flow .edge{fill:none;stroke:var(--muted);stroke-width:1.5;marker-end:url(#arrow)}
.flow .edge.fail{stroke:var(--rose);marker-end:url(#arrow-rose);stroke-dasharray:4 3}
.flow .edge.win{stroke:var(--green)}
.flow .node rect,.flow .node path{fill:var(--surface);stroke:var(--border);stroke-width:1.5;rx:8}
.flow .node text{fill:var(--ink);font-size:13px;font-family:inherit}
.flow .node .sub{fill:var(--muted);font-size:11px}
.flow .lbl{fill:var(--muted);font-size:11px}
.flow .node.hot rect{stroke:var(--accent);stroke-width:2.5}
.flow .node.term rect{rx:22}          /* pill = start/end */
```

Because the CSS lives in the page, the diagram re-themes with the rest of the file. Use the same `--surface` / `--border` / `--ink` tokens as everything else and it will never look pasted in.

## Laying it out by hand

There is no auto-layout, so impose your own grid or it will drift.

- **Snap to 8.** Every x, y, width, height a multiple of 8. Misalignment is the only thing that makes a hand-drawn diagram look hand-drawn.
- **One column, fixed width.** Pick a node width (160-200) and a center x (say 310 in a 620 viewBox); every node in the main path shares them. Vertical rhythm: 48-tall nodes, 36 of gap, so each step is +84.
- **Branch to fixed lanes.** Side nodes sit at x = 60 or x = 440, never wherever. Two lanes is plenty.
- **Size the viewBox to the content**, then let CSS scale it: `width:100%;height:auto`. Never set pixel width/height attributes on the `<svg>`.
- **Cap it at ~12 nodes.** Past that, hand-layout stops paying and it is either two diagrams or a Mermaid graph.

## The annotations that justify the choice

These are why you reached for SVG - use at least one, or use Mermaid instead.

- **Labels on edges.** A `<text class="lbl">` beside the path: `pass`, `retry ×3`, `canary fails`. Put failure labels in `--rose` so the unhappy path reads instantly.
- **Sub-labels inside nodes.** A second `<text class="sub">` 16px below the main one carrying timing, file name, or owner: `~6 min · 3 shards`.
- **A highlighted path.** Add `.hot` to the nodes and edges on the path you are explaining; everything else stays hairline. This is the whole point of a module map.
- **Shape as meaning.** `rx:22` pill for terminals, a `<path>` diamond for gates, dashed stroke for async. Keep one meaning per shape across the file and add a legend (`document-format.md`).
- **Decoration is not annotation.** Gradients and shadows add nothing; a word on an edge adds everything.

## Curves and arrowheads

Straight runs are `L`. For a branch that leaves and returns, a cubic reads far better than an elbow:

```
<path class="edge fail" d="M352,570 C470,570 470,690 392,720"/>
```

Pull the control points out perpendicular to the start and end, roughly half the gap. Two per edge, no more.

Arrowheads: `refX="9"` on a 10-wide viewBox puts the tip at the path end; `orient="auto-start-reverse"` keeps it pointing the right way whichever direction you drew. Markers ignore the path's stroke color, so define one `<marker>` per color you use - three is normally enough (neutral, fail, win).

## Making it interactive

The `data-k` on each `<g>` is the hook. Hover to surface detail, click to pair the node with its explanation elsewhere on the page - this is what a module map or an annotated flowchart is for.

```css
.flow .node{cursor:pointer}
.flow .node:hover rect{stroke:var(--accent)}
```
```js
svg.querySelectorAll('.node').forEach(function (g) {
  g.addEventListener('click', function () {
    document.querySelectorAll('.detail').forEach(function (d) {
      d.hidden = d.dataset.k !== g.dataset.k;
    });
  });
});
```

Keep the detail panels rendered and readable with JS off; the click only filters them.

## Illustration sheets

For an explainer figure with no graph structure, the same discipline applies minus the nodes: one `viewBox`, tokens for fill and stroke, `<text>` labels at 11-13px, and a caption underneath in `--muted`. Lay several small figures out in the standard `.grid` and you have a figure sheet - a thing Mermaid cannot produce at all.

## Gotchas

- **`<text>` ignores your page font** unless you set `font-family:inherit` in the CSS. Set it once on `.flow text`.
- **Vertical centering is manual.** `y` is the baseline, not the middle: for a 48-tall node at `y=92`, the single-line baseline is ~`y+26`. Use `dominant-baseline:middle` only if you check it in Safari.
- **`rx` as a CSS property** is fine in current browsers; if you must support something old, put `rx="8"` on the `<rect>` instead.
- **Escape `&` and `<`** in label text, same as any HTML.
- **Give the `<svg>` a `role="img"` and `aria-label`** - it is the only thing a screen reader gets.
