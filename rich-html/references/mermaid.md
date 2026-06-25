# Mermaid diagrams

Mermaid is the main reason to reach for HTML over Markdown: real flowcharts, sequence diagrams, dependency graphs, and state charts, themed to match the deck.

## Loading

Add the CDN script in `<head>`. Pin a major version.

```html
<script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
```

This is the *only* external dependency either template needs, and only when diagrams are present. If a file has no diagrams, omit the script entirely so the file is fully offline.

## Dark theming

Initialize Mermaid with theme variables that match the GitHub-dark palette so diagrams blend in:

```js
mermaid.initialize({
  startOnLoad:false,                 // decks: false (see gotcha). documents: true is fine.
  securityLevel:'loose',
  theme:'base',
  themeVariables:{
    background:'#0a0e14', primaryColor:'#161b22', primaryBorderColor:'#3a4658',
    primaryTextColor:'#e6edf3', lineColor:'#6b7b8c', secondaryColor:'#0f1d28',
    tertiaryColor:'#11161d', fontSize:'17px',
    fontFamily:"-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,sans-serif"
  },
  flowchart:{ curve:'basis', padding:16, nodeSpacing:55, rankSpacing:60, useMaxWidth:true }
});
```

Color nodes per role with `classDef` inside the diagram:

```
flowchart TD
  LIST[Weather List]:::feat ==> API[Details API]:::api
  DET[Weather Details]:::feat ==> API
  classDef feat fill:#161b22,stroke:#3a4658,color:#e6edf3
  classDef api  fill:#0f1d28,stroke:#4ea1ff,color:#dbe9ff,stroke-width:2px
```

## The deck gotcha (important)

In a slide deck, a diagram inside a `display:none` slide measures a zero-size box and renders as a collapsed, empty SVG. So you cannot use `startOnLoad:true`. Instead, render each slide's Mermaid only once that slide becomes visible:

```js
const renderedDiagrams = new WeakSet();
async function renderActive(){
  const active = slides[i];
  if(!active) return;
  const nodes = [...active.querySelectorAll('.mermaid')].filter(n => !renderedDiagrams.has(n));
  if(!nodes.length) return;
  nodes.forEach(n => renderedDiagrams.add(n));   // render each node at most once
  try { await mermaid.run({ nodes }); }
  catch(e){ console.error('mermaid render failed', e); }
}
// call renderActive() from go(n), after the slide is made visible:
//   requestAnimationFrame(renderActive);
```

The `WeakSet` guard prevents re-rendering the same node when you page back to a slide. The deck template already wires this; keep it. In a document every diagram is visible, so `startOnLoad:true` (or a single `mermaid.run()` at load) is correct and simpler.

## Embedding a diagram

Put the Mermaid source as the text content of a `.mermaid` element. Do not HTML-escape the arrows.

```html
<div class="mermaid">
graph BT
  A[App] --> K[Keychain]
  A --> N[Networking]
</div>
```

In a deck, wrap it for sizing:

```html
<div class="diagram"><div class="mermaid"> ...source... </div></div>
```
```css
.diagram{background:#0a0e14;border:1px solid var(--border);border-radius:16px;padding:18px;
  display:flex;align-items:center;justify-content:center;min-height:38vh;max-height:62vh}
.diagram .mermaid svg{max-width:100%;max-height:56vh;height:auto}
```

## Which diagram type

- **`flowchart` / `graph`** - dependency graphs, decision flows, before/after architecture. Most common.
- **`sequenceDiagram`** - request flows across components (View to Service to Network).
- **`stateDiagram-v2`** - lifecycles and state machines.
- **`gantt` / `timeline`** - schedules and roadmaps.

Keep node labels short. Use `<br/>` for a second line. If a diagram has more than ~12 nodes, it is probably two diagrams.
