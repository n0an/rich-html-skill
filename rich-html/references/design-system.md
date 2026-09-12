# Design system

The shared visual language for both profiles. Both templates already include all of this; use this file to understand the tokens and to add or recolor components.

## Palette (GitHub-dark)

Define everything as CSS variables on `:root` so a whole deck recolors from one place.

```css
:root{
  --bg:#0d1117;        /* page background        */
  --surface:#161b22;   /* card / panel fill      */
  --border:#30363d;    /* hairline borders       */
  --ink:#e6edf3;       /* primary text           */
  --muted:#8b949e;     /* secondary text         */
  --accent:#58a6ff;    /* primary accent (blue)  */
  --teal:#2dd4bf;
  --violet:#a371f7;
  --green:#3fb950;     /* shipped / win          */
  --amber:#e3b341;     /* caution / cost         */
  --rose:#f85149;      /* killed / risk          */
}
```

Add depth with two radial gradients behind the background (the deck template does this):

```css
body{
  background:
    radial-gradient(1200px 700px at 80% -10%, rgba(167,139,250,.18), transparent 60%),
    radial-gradient(1000px 600px at -10% 110%, rgba(45,212,191,.16), transparent 55%),
    var(--bg);
}
```

## Typography

System font stack, fluid sizes with `clamp()` so it scales from laptop to projector without media queries.

```css
font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Inter,system-ui,sans-serif;
h1{font-size:clamp(34px,5.4vw,68px);line-height:1.04;letter-spacing:-.02em;font-weight:800}
h2{font-size:clamp(26px,3.8vw,46px);line-height:1.08;letter-spacing:-.015em;font-weight:800}
```

## Components

### Gradient text - for the emphasized phrase in a heading

```html
<h1>Feature <span class="grad">shipped</span>.</h1>
```
```css
.grad{background:linear-gradient(100deg,var(--teal),var(--violet));
  -webkit-background-clip:text;background-clip:text;color:transparent}
```

### Kicker - small uppercase label above a heading

```html
<div class="kicker">The headline</div>
```
```css
.kicker{font-size:13px;letter-spacing:.22em;text-transform:uppercase;color:var(--teal);font-weight:700;margin-bottom:18px}
```

### Card grid - the workhorse for 2-4 parallel points

```html
<div class="grid">
  <div class="card"><h3>PR #356</h3><p>Merged to <code>main</code>.</p></div>
  <div class="card green"><h3>Green on merge</h3><p>18 tests passing.</p></div>
</div>
```
```css
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:20px 22px}
.card h3{font-size:14px;letter-spacing:.04em;text-transform:uppercase;color:var(--accent);margin-bottom:8px}
.card.green h3{color:var(--green)} .card.amber h3{color:var(--amber)} .card.rose h3{color:var(--rose)} .card.violet h3{color:var(--violet)}
```

### Callout note - the one insight to remember per section

```html
<div class="note green">The right outcome of a spike is not always a merge.</div>
```
```css
.note{margin-top:26px;padding:16px 20px;border-left:3px solid var(--amber);
  background:rgba(227,179,65,.08);border-radius:0 12px 12px 0;max-width:80ch}
.note.green{border-color:var(--green);background:rgba(63,185,80,.08)}
.note.accent{border-color:var(--accent);background:rgba(88,166,255,.08)}
```

### Big stat - one number that carries a slide

```html
<div class="big">4×</div>
```
```css
.big{font-size:clamp(40px,7vw,84px);font-weight:800;letter-spacing:-.03em;line-height:1}
```

### Pills - a compact row of labels / tags

```html
<div class="pillrow">
  <span class="pill"><span class="dot" style="background:var(--violet)"></span>Codex review</span>
</div>
```

### Flow steps - a horizontal sequence of stages

```html
<div class="flow">
  <div class="step"><div class="n">STEP 1</div><h4>Record</h4><p>AVAudioRecorder</p></div>
  <div class="step win"><div class="n">STEP 2</div><h4>Ship</h4><p>merged</p></div>
</div>
```
Variants `.step.win` (green border) and `.step.kill` (rose border) mark outcomes.

### Bullets - styled list with a gradient dot marker

```css
ul{list-style:none;display:flex;flex-direction:column;gap:14px;max-width:74ch}
li{position:relative;padding-left:30px}
li::before{content:"";position:absolute;left:0;top:.62em;width:9px;height:9px;border-radius:50%;
  background:linear-gradient(135deg,var(--teal),var(--violet))}
```

### Download / action buttons - link to artifacts the run produced

The interactive payoff: let the reader grab the best result, the generated file, or a full log straight from the deck. Use a real `<a download>` so a click saves the file. Keep artifacts next to the `.html` and reference them with a relative path. Download links work over `http://` (serve the folder, see SKILL.md) and usually over `file://` for same-folder targets.

```html
<div class="btnrow">
  <a class="btn primary" href="experiments/best.json" download>↓ Best experiment</a>
  <a class="btn" href="runs/full-log.txt" download>↓ Full log</a>
  <a class="btn" href="https://example.com/report" target="_blank" rel="noopener">Open report ↗</a>
</div>
```
```css
.btnrow{display:flex;gap:12px;flex-wrap:wrap;margin-top:22px}
.btn{display:inline-flex;align-items:center;gap:8px;padding:11px 18px;border-radius:12px;
  border:1px solid var(--border);background:var(--surface);color:var(--ink);
  font-size:15px;font-weight:600;text-decoration:none;transition:transform .12s ease,border-color .12s ease}
.btn:hover{transform:translateY(-1px);border-color:var(--accent)}
.btn.primary{background:linear-gradient(100deg,var(--accent),var(--violet));border-color:transparent;color:#0b0f17}
```

The same class carries the export buttons on an interactive page. On a `<button>` element add `font:inherit;cursor:pointer` (a bare `<button>` inherits neither), and add the confirmation state so a click visibly lands:

```css
.btn.copied{background:var(--green);border-color:transparent;color:#06210f}
```

### Tags - inline pills for table cells (documents)

```css
.tag{display:inline-block;font-size:.72rem;padding:2px 8px;border-radius:999px;font-weight:500}
.tag-core{background:rgba(126,231,135,.18);color:#7ee787}
```

### Inline code

```css
code{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:.92em;
  background:rgba(110,118,129,.18);padding:2px 7px;border-radius:6px}
```

### Annotated diff - code with margin notes

The component that makes a code review worth rendering: the diff and the commentary side by side, colored by severity. Wrap each file in a `<details>` (`references/document-format.md`) and lead the page with a risk map.

```html
<div class="diff">
  <div class="diff-row hunk"><span class="ln"></span><span class="code">@@ -84,6 +84,12 @@</span></div>
  <div class="diff-row ctx"><span class="ln">84</span><span class="code">  await queue.drain()</span></div>
  <div class="diff-row add"><span class="ln">85</span><span class="code">+ if (!socket.writable) return</span></div>
  <div class="diff-row del"><span class="ln">86</span><span class="code">- retry(fn, 3)</span></div>
</div>
<div class="comments">
  <div class="bubble blocking"><b>Blocking</b> Early return skips the flush - backlog grows unbounded.</div>
  <div class="bubble nit"><b>Nit</b> Name the magic 3.</div>
</div>
```
```css
.diff{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:12.5px;line-height:1.65;
  border:1px solid var(--border);border-radius:8px;overflow-x:auto;background:#0a0e14}
.diff-row{display:flex;gap:12px;padding:0 12px;white-space:pre}
.diff-row .ln{width:34px;flex-shrink:0;text-align:right;color:var(--muted);opacity:.6;user-select:none}
.diff-row.add{background:rgba(63,185,80,.10)}   .diff-row.add .code{color:#9ae6a8}
.diff-row.del{background:rgba(248,81,73,.10)}   .diff-row.del .code{color:#ffa39c}
.diff-row.hunk{background:rgba(88,166,255,.08);color:var(--accent)}
.bubble{border-left:3px solid var(--border);background:var(--surface);border-radius:0 8px 8px 0;
  padding:10px 14px;margin:8px 0;font-size:13.5px}
.bubble b{display:inline-block;margin-right:7px;text-transform:uppercase;font-size:10.5px;letter-spacing:.07em}
.bubble.blocking{border-left-color:var(--rose)} .bubble.blocking b{color:var(--rose)}
.bubble.nit{border-left-color:var(--amber)}     .bubble.nit b{color:var(--amber)}
.bubble.praise{border-left-color:var(--green)}  .bubble.praise b{color:var(--green)}
```

Severity is the whole value - three levels, used honestly. A review where everything is blocking is a review nobody reads.

### Contact sheet - every variant on one page

For design systems and component reviews: one cell per variant, labeled, on a neutral ground. The same shape works for color swatches (`--swatch` block) and for spacing tokens (a bar per step).

```html
<div class="sheet">
  <div class="cell"><div class="cell-demo"> ... the thing ... </div><div class="cell-label">primary · md</div></div>
  <div class="cell"><div class="cell-demo"> ... </div><div class="cell-label">primary · md · disabled</div></div>
</div>
```
```css
.sheet{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:1px;
  background:var(--border);border:1px solid var(--border);border-radius:10px;overflow:hidden}
.cell{background:var(--bg);padding:22px 16px 12px;display:flex;flex-direction:column;
  align-items:center;gap:14px;min-height:120px;justify-content:space-between}
.cell-demo{flex:1;display:flex;align-items:center}
.cell-label{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:11px;color:var(--muted)}
```

The 1px grid gap over a border-colored background gives hairline dividers without per-cell borders. Label every cell with the exact token or prop string - the label is what gets copied into the next prompt.

## Recoloring rule

Change the *accent* variables (`--accent`, `--teal`, `--violet`) to re-theme a whole file. Keep `--bg`, `--surface`, `--border`, `--ink`, `--muted` stable so contrast stays right. Keep the semantic colors (`--green` win, `--amber` cost, `--rose` risk) meaning the same thing throughout one file.
