# Motion Lab: Pure CSS Animations

A small gallery of animated scenes built only with CSS: keyframes, transforms, gradients, registered custom properties and a little 3D. No JavaScript, no frameworks, no build step.

Open `index.html` in any modern browser to start at the gallery.

## Pieces

| Page | What it shows | Techniques |
|---|---|---|
| `index.html` | Gallery with drifting colour blobs, a flowing gradient title and live mini previews | `@property` conic border, `background-clip: text`, CSS grid |
| `project1.html` | **Twilight Pendulum**: a bowl rocks on a pivot, a pearl rolls to the low side, a sun sets behind a glowing planet | shared-clock keyframes, `em`-scaled scene, layered gradients |
| `monogram.html` | **Monogram Reveal**: an original "A" mark builds itself, shimmers, then the name types in | animating a registered `--grow` property, `calc()` stagger |
| `orbits.html` | **Orbital**: a tilted 3D solar system; planets counter-rotate so they always face you | `preserve-3d`, `perspective`, phase offsets |
| `loaders.html` | **Loader Kit**: six original loading indicators | `conic-gradient` + `mask`, `rotate3d`, `border-radius` morph |
| `netflix.html` | Early three-bar logo study, kept as it was | `skewX`, staggered delays |

## Project structure

```
HTML-Animation/
├── index.html, project1.html, monogram.html, orbits.html, loaders.html, netflix.html
├── css/
│   ├── base.css        # shared palette, starfield, back link, caption, reduced motion
│   ├── gallery.css     # gallery page
│   ├── animations.css  # Twilight Pendulum
│   ├── monogram.css
│   ├── orbits.css
│   ├── loaders.css
│   └── netflix.css
└── .github/workflows/validate.yml   # HTML + CSS validation on every push
```

## Checks

CI runs [html-validate](https://html-validate.org/) and [Stylelint](https://stylelint.io/) (recommended rules) on every push and pull request. To run them locally:

```
npx html-validate *.html
npx stylelint "css/*.css"
```

## Accessibility

- Every page honours `prefers-reduced-motion`: motion stops and each scene rests in a clear still pose.
- Scenes carry `role="img"` with a text description; loaders use `role="status"`.
- Visible focus rings on every link.

## Browser support

Current Chrome, Edge, Firefox and Safari. Animating registered custom properties (`@property`) needs Chrome/Edge 85+, Safari 16.4+ or Firefox 128+; older browsers show the finished shapes without the build-up.
