# AGENTS.md

Guidance for agents working in **broparity**: the side-by-side HTML/CSS conformance harness comparing [bro](../bro) (`htmlayout`) against Chromium (Playwright) across pixels and structural layout dumps.

## Layout

| Path | Contents |
|---|---|
| `cases/<category>/<case>/` | UA-neutral test pages (`index.html` + `bro.json`, optional `paint-order.fail`); 328 cases across 37 categories |
| `drivers/bro.mjs` | Runs `bro-headless` against a case using a materialized `_runner.local.js` |
| `drivers/chromium.mjs` | Runs Playwright Chromium against the same case |
| `_runner.js` | Template script executed inside `bro-headless` to dump layout JSON and screenshot |
| `diff/` | `crop.mjs` (content crop), `pixels.mjs` (`pixelmatch`), `layout.mjs` (path-aligned rect/style diff) |
| `scoring.mjs` | Per-case, per-category, and overall `layoutScore` / `pixelScore` aggregation |
| `report/render.mjs` | Generates `out/<run-id>/index.html` and per-category HTML reports |
| `run.mjs` | Main orchestrator (`npm run run`) |
| `scan-diffs.mjs` | Prints mismatching entries from the newest run for terminal triage |
| `publish.mjs` | Publishes a run's platform subtree (`windows`/`macos`/`linux`) to `gh-pages` |
| `system-info.mjs` | Captures OS/CPU/GPU metadata into `summary.json` |

## Running & Verifying

Requires Node.js (LTS), `npm install`, Playwright Chromium (`npx playwright install chromium`), and a built `bro-headless` (`../bro/build-release/bro-headless` on Linux/macOS, `../bro/build/Release/bro-headless.exe` on Windows; override via `BRO_HEADLESS`).

```bash
# Run cases (all or filtered)
node run.mjs --filter boxmodel
node run.mjs --filter flex --width 800 --height 600 --geom-epsilon 1 --style-epsilon 0.5

# Inspect diffs from the newest run in the terminal
node scan-diffs.mjs boxmodel

# CI-equivalent harness check (no GPU / bro-headless needed)
for f in *.mjs drivers/*.mjs diff/*.mjs report/*.mjs _runner.js; do node --check "$f"; done
```

- **Publishing:** `node publish.mjs --dry-run` verifies a `gh-pages` build without committing; real publishes run on machines with a GPU and built `bro-headless`.
- **CI (`.github/workflows/ci.yml`):** validates `npm ci`, `node --check` on every script, and that every `cases/*/*/` has `index.html` and valid `bro.json`.

## Conventions

- **Adding a case:** place a minimal, focused, UA-neutral `index.html` (no script except `<canvas>` drawing cases, no UA sniffing, no Chromium UA stylesheet reliance) and a `bro.json` beside it under `cases/<category>/<case>/`. Drop a sibling `paint-order.fail` file only when manually flagging a known stacking/compositing failure.
- **Fix layout/paint bugs in `../bro` or `../htmlayout`**, never by weakening tolerances or altering cases to hide mismatches.
- **Keep files strictly under 1,000 lines.** Use ES modules (`"type": "module"`).
- Do not edit the archived root snapshot (`index.html`, `manifest.json`, `windows/`, `linux/`, `macos/`) by hand; `gh-pages` is updated via `publish.mjs`.
