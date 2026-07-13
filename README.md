# justScratch it! 🪙

> Employee recognition your people **actually feel** in their hands.

<p align="center">
  <img src="https://img.shields.io/badge/build-no%20build%20step-1f6b45?style=flat-square" alt="No build step" />
  <img src="https://img.shields.io/badge/stack-vanilla%20JS-e8b23a?style=flat-square" alt="Vanilla JS" />
  <img src="https://img.shields.io/badge/3D-Three.js%20r128-134a30?style=flat-square" alt="Three.js r128" />
  <img src="https://img.shields.io/badge/HTML5-canvas-c7f04a?style=flat-square&labelColor=333" alt="HTML5 canvas" />
  <img src="https://img.shields.io/badge/dependencies-0%20npm-1f6b45?style=flat-square" alt="Zero npm dependencies" />
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT license" />
</p>

A single-page marketing site for a (delightfully fictional) employee-recognition
brand that ships custom **scratch-off cards** instead of yet another forgotten gift
card. The star of the show is a fully interactive **3D scratch card** — powered by
Three.js and a real HTML canvas foil you can actually rub away with your mouse or
finger. Scratch it. Reveal it. Try not to smile.

No frameworks, no build step, no npm install marathon. It's one honest `index.html`
you can open in a browser and it just goes.

<p align="center">
  <img src="assets/demo.gif" alt="Scratching the interactive 3D card to reveal a reward" width="720" />
  <br />
  <sub><i>Placeholder — drop a screen recording of the scratch-to-reveal interaction at <code>assets/demo.gif</code>.</i></sub>
</p>

---

## ✨ Highlights

- **A genuinely scratchable 3D card.** Three.js renders a metallic foil panel that
  tilts toward your cursor, while a `destination-out` canvas brush erases the foil
  under your pointer with smooth interpolated strokes. A live progress bar tracks how
  much you've scratched, and it only declares "Revealed!" once you've genuinely
  cleared ~85% of it — no cheating.
- **A real "scratch to win" payoff.** Clear ~85% of the foil and the card actually
  *pays out* — a weighted prize tier ("Team Lunch, on us", right up to a rare Grand
  Prize) pops in and a dependency-free canvas confetti burst fires. It quietly skips
  the animation for anyone with `prefers-reduced-motion` set.
- **Six personas, one card.** Flip between HR & People Ops, Warehouse, Healthcare,
  Call Center, Construction, and Post-Layoff. The foil color, icon, and reveal copy
  all re-skin themselves instantly.
- **A "does this fit your team?" diagnostic.** Tick the signals that describe your
  workplace (recent layoffs, slipping Glassdoor, deskless staff…) and the page
  returns a tailored recognition play in real time.
- **Counters, scroll reveals, and a marquee** — the little motion touches that make a
  landing page feel alive, all done with a lightweight `IntersectionObserver`.
- **A sample-request form** with inline email validation and a friendly success state.
- **Keyboard-friendly diagnostic.** Every signal in the fit check is a proper
  `role="checkbox"` — tab to it, toggle it with Enter or Space, with an `aria-checked`
  state and a visible focus ring for keyboard and screen-reader users.
- **Graceful fallback.** No WebGL or the CDN hiccups? The card quietly shows its
  reward instead of leaving you staring at a broken canvas.
- **Fully responsive** — the whole experience reflows cleanly down to a phone.

---

## 🖼️ A peek

### Hero + live scratch card
![Hero section with the interactive 3D scratch card](docs/media/hero.png)

### "Does it fit your team?" diagnostic
![The trigger diagnostic section](docs/media/diagnostic.png)

### Sample-request call to action
![Final CTA and sample request form](docs/media/samples.png)

### On mobile
<p align="center">
  <img src="docs/media/mobile.png" alt="Mobile layout of the landing page" width="320" />
</p>

---

## 🚀 Getting started (the 30-second version)

This is a static site. There's nothing to compile.

**Option A — just open it**

Double-click `index.html`. Done. (The Three.js card needs a couple of assets from a
CDN, so keep yourself online for the full effect.)

**Option B — run a tiny local server** (recommended, avoids any file-URL quirks)

```bash
# clone it
git clone https://github.com/waleedsworld/p67-var1.git
cd p67-var1

# serve it with whatever you have handy:
python3 -m http.server 4744
#   → open http://localhost:4744

# ...or with Node:
npx serve .
```

That's the whole install guide. No `node_modules`, no bundler, no `.env`.

---

## 🕹️ Usage

- **Scratch to reveal.** Press and drag across the foil — with a mouse, a trackpad, or
  a finger on touch. The progress bar under the card fills as you clear it; cross ~85%
  and the card snaps to its "Revealed!" state.
- **Switch personas.** Use the persona chips above the card to re-skin the foil color,
  icon, and reward copy on the fly — great for showing a prospect their own world.
- **Run the diagnostic.** Scroll to *"Does it fit your team?"*, tick the signals that
  match your workplace, and read the recommended recognition play it returns instantly.
- **Request samples.** The final CTA form validates the email inline and shows a
  success state — no backend required for the demo.

> **Tip:** on a device without WebGL (or if the CDN is blocked), the card degrades
> gracefully to its revealed artwork, so the page never looks broken.

---

## 🧩 How it's built

| Piece | What it does |
|-------|--------------|
| `index.html` | The entire site — markup, styles, and logic all in one file |
| Three.js (r128, via CDN) | Renders and lights the tilting 3D foil card |
| A `<canvas>` foil texture | The scratchable layer; the brush uses `destination-out` compositing to erase it |
| `IntersectionObserver` | Powers scroll reveals and the count-up stats |
| Google Fonts | *Fraunces* for headlines, *Spline Sans* for everything else |

The foil is painted procedurally — gradient, diagonal sheen streaks, speckle, a border
frame, and the "SCRATCH TO WIN" print — then handed to Three.js as a `CanvasTexture`.
When you scratch, we punch transparent circles into that same canvas and flag the
texture for an update. That's the whole trick.

### Architecture at a glance

```
index.html
├── <head>       fonts, meta/OG tags, Three.js r128 (CDN)
├── <style>      design tokens in :root  →  layout, components, responsive rules
├── markup       hero · persona switcher · diagnostic · stats · samples CTA
└── <script>
    ├── PERSONAS[]        persona copy + foil gradients
    ├── SIGNALS[]         diagnostic inputs
    ├── drawFoil()        paints the procedural foil onto a 2D <canvas>
    ├── Three.js scene    lights + tilting mesh using the canvas as CanvasTexture
    ├── scratch handlers  destination-out brush → progress → reveal at ~85%
    ├── updateDiagnostic()recommendation logic from ticked signals
    └── IntersectionObserver  scroll reveals + count-up stats
```

---

## 🎨 Make it yours

- **Personas** live in the `PERSONAS` array near the top of the script — add one with
  its own `foil` gradient and copy and it shows up in the switcher automatically.
- **Diagnostic signals** live in the `SIGNALS` array; tweak the recommendation logic
  in `updateDiagnostic()`.
- **The whole palette** is a handful of CSS custom properties in `:root` — change
  `--moss`, `--lime`, `--gold` and watch the mood shift.

---

## 🌐 Live demo

Live demo — deploying soon.

---

## 📜 License

Released under the [MIT License](LICENSE) — use it, fork it, ship it.

"justScratch it!" is a concept/demo brand built to show off an interactive product
landing page. The stats and testimonials are illustrative. Scratch responsibly. 😄
