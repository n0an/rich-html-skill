# Interaction

How to build the **interactive** profile: a page the reader manipulates and then hands back. A deck is read, a document is scanned, an interactive page is *used* - and its output returns to you as pasted text.

The payoff is the loop. A deck ends the conversation; an interactive page ends with the reader clicking **Copy as markdown** and pasting a block that says exactly what they decided. That block is a better prompt than anything they would have typed.

## The core loop

Every interactive page is the same four parts. Keep them in this order in the `<script>`.

1. **State as plain data at the top.** One array or object literal holding the real content. The agent fills this; nothing else in the file carries content.
2. **`render()` rebuilds the DOM from state.** Never mutate the DOM in an event handler - mutate state, then call `render()`. One code path, no drift.
3. **`buildMarkdown()` serializes state to text.** Not the DOM, the state.
4. **Copy button** writes that text to the clipboard.

```js
var ITEMS = [ /* real content, filled by the agent */ ];
var state = ITEMS.map(function (x) { return Object.assign({}, x); });

function render() { /* rebuild from state, update counts */ }
function buildMarkdown() { /* state -> markdown string */ }

render();
```

## Clipboard, with the fallback

`navigator.clipboard` needs a user gesture and a secure context. It is reliable over `http://localhost` and usually fine on `file://`, but not guaranteed - so always ship the `<textarea>` fallback. This is 20 lines and it is the single most valuable thing in the file.

```js
function copyText(text, btn, label) {
  function flash() {
    btn.textContent = 'Copied ✓';
    btn.classList.add('copied');
    clearTimeout(btn._t);
    btn._t = setTimeout(function () {
      btn.textContent = label;
      btn.classList.remove('copied');
    }, 1200);
  }
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(flash, function () { fallback(text); flash(); });
  } else { fallback(text); flash(); }
}
function fallback(text) {
  var ta = document.createElement('textarea');
  ta.value = text;
  ta.style.position = 'fixed';
  ta.style.left = '-9999px';
  document.body.appendChild(ta);
  ta.select();
  try { document.execCommand('copy'); } catch (e) {}
  document.body.removeChild(ta);
}
```

Serving the folder on a local port (see SKILL.md Output) makes the clipboard path deterministic. Do that whenever the page's whole point is the copy button.

## Writing the markdown the reader pastes back

Serialize for the agent, not for a human reader. Include the decision, the reason, and enough identity to act on - and nothing else.

```js
function buildMarkdown() {
  var picked  = state.filter(function (x) { return x.pick === 'yes'; });
  var skipped = state.filter(function (x) { return x.pick === 'no'; });
  var lines = ['## Decisions', ''];
  picked.forEach(function (x) { lines.push('- **DO** ' + x.id + ' - ' + x.title); });
  if (skipped.length) {
    lines.push('', '## Skipped', '');
    skipped.forEach(function (x) { lines.push('- ~~' + x.id + '~~ ' + x.title); });
  }
  lines.push('', '_' + picked.length + ' picked, ' + skipped.length + ' skipped, ' +
    (state.length - picked.length - skipped.length) + ' undecided._');
  return lines.join('\n');
}
```

A good pasted block leads with the verb. `- **DO** BIR-241 Fix the double toast` is actionable; `BIR-241: yes` is not.

## Pattern - assemble a reply

The default. A list of findings, options, or next moves; the reader marks each one; the page writes the reply. Tri-state (yes / no / undecided) beats a checkbox because "not yet decided" is real information.

```js
card.addEventListener('click', function () {
  var order = [null, 'yes', 'no'];
  x.pick = order[(order.indexOf(x.pick) + 1) % 3];
  render();
});
```

Style the three states distinctly - green border for yes, muted and dimmed for no, plain for undecided - so the sheet reads at a glance when half-filled.

## Pattern - drag across columns

For triage and prioritization. Columns are drop targets, cards are draggable, state holds the column key.

```js
card.draggable = true;
card.addEventListener('dragstart', function (e) {
  dragId = x.id;
  card.classList.add('dragging');
  e.dataTransfer.effectAllowed = 'move';
  e.dataTransfer.setData('text/plain', x.id);
});
card.addEventListener('dragend', function () { dragId = null; card.classList.remove('dragging'); });

col.addEventListener('dragover', function (e) {
  e.preventDefault();                       // required, or drop never fires
  e.dataTransfer.dropEffect = 'move';
  col.classList.add('dragover');
});
col.addEventListener('dragleave', function (e) {
  if (!col.contains(e.relatedTarget)) col.classList.remove('dragover');   // ignore child exits
});
col.addEventListener('drop', function (e) {
  e.preventDefault();
  col.classList.remove('dragover');
  var t = state.find(function (s) { return s.id === dragId; });
  if (t && t.col !== key) { t.col = key; render(); }
});
```

Two traps: without `preventDefault()` on `dragover` the drop silently never fires, and `dragleave` fires when the cursor crosses onto a child element - guard with `col.contains(e.relatedTarget)`. Show a per-column count and a rolled-up estimate in the footer; that live total is most of the value.

## Pattern - tune with sliders

For animation, spacing, thresholds, any parameter someone will argue about. Bind the input to a CSS variable and let the browser do the rest.

```html
<input type="range" id="dur" min="80" max="800" step="10" value="240">
<output id="durOut">240ms</output>
```
```js
dur.addEventListener('input', function () {
  document.documentElement.style.setProperty('--dur', dur.value + 'ms');
  durOut.textContent = dur.value + 'ms';
  syncSnippet();     // keep the copyable code in sync with the knobs
});
```

Always pair the knobs with a copyable snippet of the resulting values. Sliders without an export are a toy; with one they replace a round trip of "try 240ms instead".

## Pattern - edit with live preview

For prompts, configs, templates. An editable field on the left, rendered results on the right, updating as you type.

```js
editor.addEventListener('input', function () {
  cancelAnimationFrame(raf);
  raf = requestAnimationFrame(function () { refresh({ preserveCaret: true }); });
});
editor.addEventListener('paste', function (e) {          // force plain text
  e.preventDefault();
  var txt = (e.clipboardData || window.clipboardData).getData('text/plain');
  document.execCommand('insertText', false, txt);
});
```

Prefer a plain `<textarea>` unless you need inline highlighting. `contenteditable` costs you caret management: re-rendering the innerHTML on every keystroke drops the cursor to the start, so you must save a character offset before the re-render and restore it after. Only pay that if highlighting `{{slots}}` or diff markers in place is the point.

Debounce with `requestAnimationFrame`, not a timer. A live character/token counter (`chars / 4.2` approximates tokens) is cheap and people like it.

## Pattern - click to filter

One line of state, applied in `render()` by dimming rather than removing - so the layout never jumps and the reader keeps their spatial memory.

```js
if (activeFilter && x.tag !== activeFilter) card.classList.add('dim');
```

Show the active filter as a dismissible badge. Clicking the same tag again clears it.

## Rules

- **Content first, interactivity second.** The page must be readable with JS broken. Put the real content in state and render on load - never behind a click.
- **Reset button, always.** People experiment only when undo is free. `state = ITEMS.map(copy); render();`
- **No storage, no network.** One self-contained file. Do not reach for `localStorage` - the copy button is the save.
- **Sticky header.** Keep the live summary and the copy button pinned; a reader who scrolls away from the button will not scroll back.
- **Label the export.** "Copy as markdown" tells the reader what they get and where it goes. "Copy" does not.
