# broparity

[![CI](https://github.com/wlejon/broparity/actions/workflows/ci.yml/badge.svg)](https://github.com/wlejon/broparity/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Side-by-side HTML/CSS parity comparison between [bro](https://github.com/wlejon/bro) ([htmlayout](https://github.com/wlejon/htmlayout)) and Chromium across 328 UA-neutral cases in 37 categories. Both engines render each case; the harness compares cropped screenshots and structural layout dumps. Latest reports: <https://wlejon.github.io/broparity/>.

See the [ecosystem index](https://github.com/wlejon/bro/blob/main/docs/ecosystem.md) for how `broparity` fits with the other repos.

## Requirements

- Node.js (current LTS, ES modules) and npm
- Playwright Chromium (`npx playwright install chromium`)
- Built `bro-headless` with a Vulkan driver (default path: `../bro/build/Release/bro-headless.exe` on Windows, `../bro/build-release/bro-headless` on Linux/macOS; override with `BRO_HEADLESS=<path>`)

Supported on Windows, Linux, and macOS. Results are tracked per platform because fonts, GPU drivers, and OS text shaping affect rendered pixels.

## Run

```bash
npm install
npx playwright install chromium
node run.mjs --filter boxmodel
```

`run.mjs` options (`npm run run -- ...`):

| Flag | Default | Description |
|---|---|---|
| `--filter <substr>` | *(all)* | Run only cases whose `category/case` contains `<substr>` |
| `--width <n>` | `800` | Viewport width in px |
| `--height <n>` | `600` | Viewport height in px |
| `--geom-epsilon <px>` | `1` | Max rect delta (`dx`, `dy`, `dw`, `dh`) tolerated |
| `--style-epsilon <n>` | `0.5` | Tolerance for single-number style values (`px` or `%`) |

Output goes to `out/<run-id>/` (open `out/<run-id>/index.html` for the full report or `out/<run-id>/<category>/index.html` per category). Run `node scan-diffs.mjs [substr]` to print mismatching entries from the newest run of each case in the terminal.

## Adding a case

Create `cases/<category>/<case>/index.html` and copy `bro.json` from a neighboring case:

- Keep pages small and focused on one behavior.
- No scripts (except `<canvas>` drawing cases), no UA sniffing, and no reliance on Chromium's UA stylesheet.
- To manually flag a known stacking/compositing failure (`paintOk = 0`), add an empty sibling file `paint-order.fail`.

## Layout

| Path | Role |
|---|---|
| `cases/<category>/<case>/` | Test page (`index.html`), `bro.json`, optional `paint-order.fail` |
| `drivers/bro.mjs` | Runs `bro-headless` with a per-case materialized `_runner.local.js` |
| `drivers/chromium.mjs` | Runs Playwright Chromium against the same page |
| `_runner.js` | Script template executed inside `bro-headless` |
| `diff/crop.mjs` | Crops both screenshots to the union element bounding box (+4px padding) |
| `diff/pixels.mjs` | `pixelmatch` wrapper producing `diff.png` and `mismatchRatio` |
| `diff/layout.mjs` | Path-aligned rect and computed-style diff |
| `scoring.mjs` | Per-case, per-category, and overall scoring |
| `report/render.mjs` | Generates `out/<run-id>/index.html` and per-category HTML reports |
| `system-info.mjs` | Collects OS, CPU, and GPU metadata for `summary.json` |
| `run.mjs` | Main orchestrator |
| `scan-diffs.mjs` | Terminal diff summary for the newest run of each case |
| `publish.mjs` | Publishes a platform report to `gh-pages` |

## Layout dump schema

Both drivers emit JSON of this shape:

```jsonc
{
  "engine": "bro" | "chromium",
  "viewport": { "w": 800, "h": 600 },
  "elements": [
    {
      "path": "body>div:nth-of-type(1)",   // depth-first, stable cross-engine
      "tag":  "div",
      "id":   "box",
      "classes": ["foo"],
      "rect": { "x": 30, "y": 30, "w": 248, "h": 56 },
      "style": {
        "display": "block",
        "position": "static",
        "width": "240px",
        "height": "...",
        "margin-top": "30px", "margin-right": "30px", "margin-bottom": "30px", "margin-left": "30px",
        "padding-top": "20px", "padding-right": "20px", "padding-bottom": "20px", "padding-left": "20px",
        "border-top-width": "4px", "border-right-width": "4px", "border-bottom-width": "4px", "border-left-width": "4px",
        "font-size": "16px", "line-height": "...",
        "color": "rgb(32,32,32)", "background-color": "rgb(255,224,224)",
        "box-sizing": "content-box"
      }
    }
  ]
}
```

Tracked style properties: `display`, `position`, `width`, `height`, `margin-{top,right,bottom,left}`, `padding-{top,right,bottom,left}`, `border-{top,right,bottom,left}-width`, `font-size`, `line-height`, `color`, `background-color`, `box-sizing`. Colors normalize to `rgb(r,g,b)` / `rgba(r,g,b,a)`; numeric values round to 3 decimal places.

## Diff semantics

- **Pixels**: `diff/crop.mjs` crops both screenshots to the union content bounding box (+4px padding) so blank margins do not dilute mismatch ratios. `diff/pixels.mjs` runs `pixelmatch` (`threshold: 0.1`) to produce `diff.png` and `mismatchRatio = mismatched / totalPixels`.
- **Layout**: `diff/layout.mjs` aligns elements by `path`, computing `rectDelta` (`dx`, `dy`, `dw`, `dh`, default tolerance `1px`) and `styleDeltas`. Style values require exact match after normalization, except single numbers with matching optional `px`/`%` units match within `styleEpsilon` (default `0.5`).

## Scoring

Each case gets two scores in `[0..1]` (implemented in [`scoring.mjs`](scoring.mjs)):

- **Layout score**: `layoutScore = 0.5 * rectFrac + 0.4 * styleFrac + 0.1 * paintOk`
  - `rectFrac = 1 - rectMismatches / totalElements`
  - `styleFrac = 1 - styleMismatches / totalElements`
  - `paintOk` is `1`, or `0` when a sibling `paint-order.fail` file is present (there is no automated stacking/compositing detector yet).
- **Pixel score**: `pixelScore = 1 - mismatchRatio`

Aggregation:

- **Per-category**: arithmetic mean across cases (errored cases score `0`).
- **Overall**: arithmetic mean across categories (equal weight per category so small categories are not drowned out by large ones).

## Publishing the report

Reports publish to the `gh-pages` branch at <https://wlejon.github.io/broparity/>:

```bash
node publish.mjs                                # publish newest out/<run>/, auto-detect platform
node publish.mjs --platform windows             # force platform slug
node publish.mjs --platform macos out/<run>/    # publish a specific run as macos
node publish.mjs --dry-run                      # build worktree without committing or pushing
node publish.mjs --no-push                      # commit locally, skip push
```

Published site structure:

| Path | Contents |
|---|---|
| `/index.html` | Landing page regenerated from `manifest.json` on each publish |
| `/manifest.json` | Per-platform metadata and headline scores |
| `/.nojekyll` | Disables Jekyll processing on GitHub Pages |
| `/windows/`, `/macos/`, `/linux/` | Per-platform reports (`index.html`, `summary.json`, category subdirs) |

Each run writes `summary.json` alongside `index.html` with overall scores and host metadata (OS, CPU, GPU). `publish.mjs` reads `summary.json` to update `manifest.json` and regenerate `/index.html`, creating `gh-pages` as an orphan branch on first publish if needed.

## Notes and caveats

- `bro-headless` uses the default Vulkan path (GPU or Lavapipe).
- `drivers/bro.mjs` writes a per-case `_runner.local.js` with baked output paths so cases run without `--grant env`.
- Root `index.html`, `manifest.json`, `windows/`, `linux/`, and `macos/` on `main` are an archived snapshot; `gh-pages` is the live site.
- CI (`.github/workflows/ci.yml`) does not execute parity runs (hosted runners lack a GPU and built `bro-headless`). It verifies `npm ci`, `node --check` on all scripts, and that every `cases/*/*/` contains `index.html` and valid `bro.json`.

## License

[MIT](LICENSE). `Bungee-Regular.ttf`, used by some font cases, is under the SIL Open Font License.
