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
