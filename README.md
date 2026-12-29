# ProofPress Evidence World

A single-page, walkable Three.js presentation for ProofPress. It shows how approved CMS evidence moves through rules, pipeline, review, and human approval.

The page is a decorative metaphor. The ProofPress Claim Ledger in the CMS stays the approved source of truth.

Live demo: https://knarayanareddy.github.io/proofpress-evidence-portal/

## Repository contents

- `index.html` — the whole app: markup, styles, and the inline module script for the 3D world, HUD, keyboard and pointer controls, and optional sound.
- `vendor/three.module.js` — vendored Three.js r160 ES module (MIT license). The page loads it locally, not from a CDN.
- `below-world.js`, `below-world.v3.js`, `below-world.v4.js` — older below-world helper scripts from a Webflow-shell version. `index.html` does not load them. They are kept for history and can be removed later.
- `.nojekyll` — tells GitHub Pages to serve files as-is.

There is no package manager, build step, backend, or test suite. GitHub Pages serves the static files directly.

## Cast and chapters

- **Scout** — persistent guide who walks to where you click.
- **Archivist** — Rules room accent.
- **Auditor** — Held quarantine sentinel.

1. Welcome — floor ring and gate dissolve
2. Problem — risk panel pulse
3. Rules — Archivist and monolith
4. Pipeline — stations light in sequence
5. Approved — decorative panels lift; the ledger is the truth
6. Held — Auditor and amber barrier
7. Human — portal opens and Scout points to the CMS Claim Ledger

## Controls

- **Meet Scout & enter** starts the experience.
- Click the floor or a placard to make Scout walk there. Drag to look. Use WASD to steer.
- **Next station** / **Previous**, the chapter dots, Space, arrow keys, and keys 1–7 move between chapters.
- **Signal off / on** controls optional Web Audio. It is silent by default. The sound is generated oscillators only, with no recordings.

## How it works

- `index.html` imports Three.js from `./vendor/three.module.js` through an import map.
- If WebGL is unavailable, the 3D world is skipped and the HUD chapter navigation still works.
- `prefers-reduced-motion` shortens transitions and reduces bloom and camera motion.
- The optional `window.__pp` object exposes small debug and automation helpers (`follow`, `back`, `goto`, `walkTo`, `signal`, `state`).
- A `message` listener accepts `pp-pause`, `pp-resume`, `pp-page-quiet`, `pp-page-loud`, `pp-follow`, and `{ type: 'pp-goto', room }` only from the same origin or the embedding parent window. This supports the old Webflow shell integration.

## Security and privacy notes

- The page loads fonts from Google Fonts, so the browser contacts `fonts.googleapis.com` and `fonts.gstatic.com`. Remove the font links if the page must make no third-party requests; fallback serif and sans fonts are already set.
- Three.js is vendored locally to remove the unpkg script dependency. Keep `vendor/three.module.js` updated when practical and review its MIT license terms.
- A Content Security Policy meta tag allows scripts and styles only from this page (`'unsafe-inline'` is needed for the inline style and module script) plus the Google Fonts style and font hosts. It blocks objects, forms, and frames.
- There is no analytics, storage, network API, login, or user input that reaches the DOM as HTML. Text is set with `textContent` and canvas drawing.
- The `message` listener checks the sender origin and accepts cross-origin messages only from the parent window. Treat the parent-window channel as trusted embedding only.

## Known limitations and next steps

- No automated tests or CI. Changes are checked by loading the page in a browser with WebGL.
- The legacy `below-world*.js` files are unreferenced and out of date with `index.html`; remove them if no longer needed.
- The page references a ProofPress Claim Ledger below the world, but this standalone repository does not include that ledger section; it is part of the CMS/Webflow host page.
- A visual check on a real browser and screen sizes was not done in this review.
