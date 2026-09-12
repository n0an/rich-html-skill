# Document format

Anatomy of the scrolling document. Start from `assets/document-template.html`; this explains the pieces.

## Skeleton

```html
<body>
  <div class="container">
    <h1>VivaDicta - Module Architecture</h1>
    <div class="subtitle">Layered Swift Package modules and dependency direction.</div>

    <h2>Section title</h2>
    <div class="panel"> ... </div>

    <h2>Another section</h2>
    <table> ... </table>
  </div>
</body>
```

- A centered `.container` (max-width ~1100px) holds everything; the body has comfortable padding.
- `<h2>` opens each section with a bottom hairline border. `<h3>` for sub-points.
- No slide machinery - it is a normal page that scrolls. Reads fine with JS disabled (except Mermaid diagrams, which need the CDN script).

```css
.container{max-width:1100px;margin:0 auto}
h2{font-size:1.4rem;margin:48px 0 16px;border-bottom:1px solid var(--border);padding-bottom:8px}
.panel{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:20px;margin:16px 0}
```

## Sticky table of contents

The blog-post argument for HTML over Markdown is that a long document stays *navigable*. A 2,000-word page with no way to jump is a Markdown file with nicer fonts. Past roughly four sections, add a sticky sub-nav.

```html
<nav class="toc">
  <a href="#risk">Risk map</a>
  <a href="#files">Files</a>
  <a href="#rollout">Rollout</a>
</nav>
...
<h2 id="risk">Risk map</h2>
```
```css
.toc{position:sticky;top:0;z-index:10;display:flex;gap:18px;flex-wrap:wrap;
  margin:0 -32px 28px;padding:13px 32px;
  background:rgba(13,17,23,.92);backdrop-filter:blur(8px);border-bottom:1px solid var(--border)}
.toc a{color:var(--muted);text-decoration:none;font-size:13.5px;font-weight:600}
.toc a:hover,.toc a.here{color:var(--accent)}
html{scroll-behavior:smooth}
h2{scroll-margin-top:64px}      /* or the sticky bar covers the heading you jumped to */
```

`scroll-margin-top` on the headings is not optional - without it every jump lands with the title hidden behind the bar. Highlighting the current section needs ~8 lines of `IntersectionObserver`; add it only for a genuinely long page, and make sure the links work without it.

## Progressive disclosure with `<details>`

Density is the point, but not every reader needs every layer. `<details>` collapses the mechanical parts with no JS at all, and the content stays searchable and printable.

```html
<details class="disc" open>
  <summary>src/sync/engine.ts <span class="file-delta">+128 −34</span></summary>
  <div class="disc-body"> ... the diff, the tour, the detail ... </div>
</details>
```
```css
.disc{border:1px solid var(--border);border-radius:8px;margin:12px 0;background:var(--surface)}
.disc>summary{cursor:pointer;padding:12px 16px;font-weight:600;font-size:.95rem;
  list-style:none;display:flex;align-items:center;gap:10px}
.disc>summary::-webkit-details-marker{display:none}
.disc>summary::before{content:"▸";color:var(--muted);transition:transform .15s ease}
.disc[open]>summary::before{transform:rotate(90deg)}
.disc-body{padding:0 16px 16px;border-top:1px solid var(--border)}
```

Rules: put the summary line to work (file path *and* the diff stat, section name *and* its verdict) - a summary saying "Details" earns nothing. Open the sections that carry the argument, collapse boilerplate, renames, and generated files. Never hide something the reader must see to reach the right conclusion.

## Tables - the document's superpower

Tables are the cleanest way to present a catalogue (modules, providers, options, "if you want X do Y"). Markdown tables are rigid; HTML tables let you embed `code`, colored `tag` pills, and multi-line cells.

```html
<table>
  <thead><tr><th>Module</th><th>Layer</th><th>Purpose</th></tr></thead>
  <tbody>
    <tr>
      <td><code>Networking</code></td>
      <td><span class="tag tag-core">core</span></td>
      <td>HTTP abstraction. <code>NetworkService</code> protocol + <code>DefaultNetworkService</code>.</td>
    </tr>
  </tbody>
</table>
```
```css
table{width:100%;border-collapse:collapse;font-size:.92rem}
th,td{text-align:left;padding:10px 14px;border-bottom:1px solid var(--border);vertical-align:top}
th{color:var(--muted);font-weight:500;font-size:.85rem;text-transform:uppercase;letter-spacing:.04em}
tr:last-child td{border-bottom:none}
```

## Legend - color key for diagrams

```html
<div class="legend">
  <div class="legend-item"><span class="legend-dot" style="background:var(--green)"></span>Core</div>
  <div class="legend-item"><span class="legend-dot" style="background:var(--amber)"></span>Adapter</div>
</div>
```

## Callout notes

Same `.note` component as the deck - use it for the key takeaway of a section, not as a default paragraph wrapper.

## ASCII diagrams

For a quick box-and-line layout that does not justify Mermaid, a preformatted ASCII block reads well and needs no script:

```html
<div class="ascii-art">
+-------------------+
|   VivaDicta app   |
+---------+---------+
          |
   +------+------+
   | Orchestrators|
   +-------------+
</div>
```
```css
.ascii-art{font-family:"SF Mono",Menlo,monospace;font-size:.78rem;white-space:pre;line-height:1.3}
```

For anything with real graph structure (dependency graphs, sequences), prefer Mermaid (`references/mermaid.md`).

## Mermaid in documents

Documents can use `startOnLoad:true` - every diagram is visible at load, so there is no zero-size collapse risk. The document template initializes Mermaid once at the top and lets it auto-render. See `references/mermaid.md`.
