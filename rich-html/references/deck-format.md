# Deck format

Anatomy of the slide deck. Start from `assets/deck-template.html`; this explains how it works so you can extend it safely.

## Skeleton

```html
<div class="deck" id="deck">
  <section class="slide active"> ... slide 1 ... </section>
  <section class="slide"> ... slide 2 ... </section>
  ...
</div>
<div class="bar"><i id="bar"></i></div>   <!-- progress bar -->
<div class="count" id="count">01 / 10</div>
```

- Each slide is a `<section class="slide">`. Exactly one carries `active` at a time.
- Slides are absolutely positioned and centered; only `.active` is shown, with a fade-in transition.

```css
.slide{position:absolute;inset:0;display:none;flex-direction:column;justify-content:center;
  padding:min(8vh,90px) min(9vw,120px);opacity:0;transform:translateY(14px);
  transition:opacity .45s ease,transform .45s ease}
.slide.active{display:flex;opacity:1;transform:none}
```

## A typical slide

```html
<section class="slide">
  <div class="kicker">What users get</div>
  <h2>One unified <span class="grad">Local</span> provider</h2>
  <div class="grid">
    <div class="card"><h3>On device</h3><p>No API key, no network.</p></div>
    <div class="card green"><h3>Private</h3><p>Runs entirely offline.</p></div>
  </div>
  <div class="note green">Both reviews called it a clean, well-architected PR.</div>
</section>
```

Compose slides from design-system components: `kicker`, heading with `.grad`, then one of { card grid, styled bullets, flow steps, big stat, Mermaid diagram }, optionally closed by a `note`. One idea per slide.

## Navigation (already wired in the template)

```js
const slides=[...document.querySelectorAll('.slide')];
let i=0;
function go(n){
  i=Math.max(0,Math.min(slides.length-1,n));
  slides.forEach((s,k)=>s.classList.toggle('active',k===i));
  document.getElementById('bar').style.width=((i+1)/slides.length*100)+'%';
  document.getElementById('count').textContent=
    String(i+1).padStart(2,'0')+' / '+String(slides.length).padStart(2,'0');
  requestAnimationFrame(renderActive);   // render the visible slide's Mermaid (see mermaid.md)
}
document.addEventListener('keydown',e=>{
  if(e.key==='ArrowRight'||e.key==='PageDown'||e.key===' '){e.preventDefault();go(i+1)}
  else if(e.key==='ArrowLeft'||e.key==='PageUp'){e.preventDefault();go(i-1)}
  else if(e.key==='Home'){go(0)} else if(e.key==='End'){go(slides.length-1)}
});
document.getElementById('deck').addEventListener('click',e=>{
  go(i + (e.clientX < innerWidth*0.32 ? -1 : 1));  // left third = back, else forward
});
// touch swipe
let sx=null;
document.addEventListener('touchstart',e=>sx=e.touches[0].clientX,{passive:true});
document.addEventListener('touchend',e=>{if(sx==null)return;
  const dx=e.changedTouches[0].clientX-sx;
  if(Math.abs(dx)>50)go(i+(dx<0?1:-1));sx=null});
go(0);
```

Controls: arrows / space / PageUp / PageDown / Home / End, click (left third back, rest forward), and swipe.

## Chrome

- **Progress bar** at the bottom (`.bar > i`), width = `(i+1)/n`.
- **Counter** bottom-right (`01 / 10`).
- **Brand label** bottom-left and a small key hint top-right are optional but nice.
- **Nav dots** (one clickable dot per slide) are optional; see the modules-at-scale pattern if you want them.

## How many slides

6-12 is the sweet spot. Fewer than 5 and a document might serve better; more than ~14 and the story is probably two decks. Keep the count honest - do not pad to hit a number.
