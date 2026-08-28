# Scrollytelling Starter

A minimal starter for building a "scroll-driven visual essay" — the same
genre as sites like your friend's `convergence-event-horizon` project.
Plain HTML/CSS/JS, no build step, no framework required.

## What's in here

Two scroll-driven essays that share a stylesheet and a couple of modules:

| Page | Subject |
| --- | --- |
| `index.html` — *The Shape of a Spike* | Glucose variability, food pairing, turning bloodwork into a plan |
| `exercise.html` — *The Shape of a Session* | Training: intensity zones, four schools, a 32-movement exercise library, weekly templates |

### The nutrition page

- `index.html` — page structure: hero + 5 content sections + footer
- `style.css` — dark theme, fade/slide-in-on-scroll styling
- `js/` — ES modules, one per technique being practiced here. `js/main.js`
  is the entry point and just calls each module's `init`:

  | Module | What it does |
  | --- | --- |
  | `reveal.js` | `IntersectionObserver` that reveals each `<section class="reveal">` as it scrolls into view |
  | `glucose-chart.js` | A hand-drawn SVG line chart on a linear mg/dL scale (no charting library) |
  | `food-bars.js` | An interactive hover/tap bar comparison with a pairing toggle |
  | `diagrams.js` | Two hand-drawn SVG explainer diagrams (the feedback loop in Part Two, the three-input synthesis in Part Five) |
  | `chapter-nav.js` | A chapter navigator that tracks the current section |
  | `labs-panel.js` | A personal-labs panel that persists to `localStorage` (device-only — nothing is sent anywhere) |
  | `hero/` | The procedurally animated canvas hero |

  The hero is split further: `hero/index.js` owns the canvas, the resize
  handling and the render loop, and each layer draws itself —
  `hero/background.js` (gradient orbs, god-rays, orrery, constellation),
  `hero/atom.js`, and `hero/earth.js` (the procedural planet and its
  storms), over shared `hero/noise.js` and `hero/palette.js`.

### The training page

- `exercise.html` — hero + 6 content sections + footer
- `exercise.css` — the components the nutrition page doesn't have
  (school cards, exercise cards, the week grid, the percentage table)
- `js/exercise/` — its modules. `js/exercise/main.js` is the entry point and
  reuses `reveal.js`, `chapter-nav.js` and `hero/` from the page above:

  | Module | What it does |
  | --- | --- |
  | `exercise-data.js` | The content layer: `CATEGORIES`, `SCHOOLS`, and the 32-entry `EXERCISES` array (description, numbered instructions, cues, prescription, school tags) |
  | `zones-chart.js` | A hand-drawn SVG chart of the five %HRmax training zones |
  | `uptake-diagram.js` | An SVG diagram of the two routes to GLUT4 translocation — insulin, and muscle contraction |
  | `schools.js` | Part Three's four tradition cards; clicking one filters the library |
  | `library.js` | The filterable, expandable exercise library (by pattern, by school, bodyweight-only) |
  | `week-plan.js` | Four weekly templates — hybrid, novice barbell LP, Simple & Sinister, box conditioning — with a clickable day detail |
  | `training-log.js` | An Epley 1RM estimate, the %-based working weights, and per-template session ticks, all in `localStorage` |

  The four schools it draws on are Mark Rippetoe's Starting Strength,
  Pavel Tsatsouline's hardstyle kettlebell work, CrossFit/BoxLife-style
  conditioning, and fascia-oriented elastic training. Every exercise is
  tagged with the schools that actually program it, which is what the
  Part Three cards and the Part Five templates both read.

All the sample numbers are **placeholders** — swap `glucoseSeries` in
`js/glucose-chart.js`, `foodData` in `js/food-bars.js`, and the
prescriptions in `js/exercise/exercise-data.js` for data you've actually
sourced. The training content is general technique guidance, not
personalized programming.

## Run it locally

No build tools needed, but you do need to serve it over HTTP — the page
loads ES modules, and browsers block those on `file://`, so opening
`index.html` directly gives you a blank, silent page.

```bash
npx serve .
```

## Push to GitHub

```bash
git init
git add .
git commit -m "scrollytelling starter"
gh repo create my-scrollytelling-project --public --source=. --push
# (or create the repo on github.com and `git remote add origin ...` + push)
```

## Deploy to Vercel

1. Go to vercel.com → **Add New Project** → import the GitHub repo you just pushed.
2. Framework preset: choose **Other** (it's a static site — no build command needed).
3. Deploy. Every future push to `main` will auto-deploy; every branch/PR gets its own preview URL.

## Ideas for extending it

- Swap the placeholder dataset for something you actually researched
- Add a fifth school to `SCHOOLS` (powerlifting, gymnastics, running) and
  tag existing movements into it — the filters pick it up with no other change
- Add a second chart type (bar race, scatter, map) as you learn more
- Replace `IntersectionObserver` reveals with a scroll-linked animation
  library (Framer Motion, GSAP ScrollTrigger) once you're comfortable
  with the vanilla version
- Move from plain JS to a framework (Next.js pairs well with Vercel)
  by rebuilding this same page as your second pass
