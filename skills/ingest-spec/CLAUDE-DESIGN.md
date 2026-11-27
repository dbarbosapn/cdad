# Claude Design adapter

A Claude Design canvas is an artifact: a `project/canvas.json` that lists the boards, grouped in titled rows, and one
`project/*.dc.html` file per board. Each row is one flow.

1. **Fetch.** With the Artifact tool, `action: "read"` on the canvas link, then `scope: "files"` listing, then `paths` for
   `project/canvas.json` and every board file. Record the link, snapshot date and artifact version in `docs/design/SOURCE.md`.
2. **Standalone HTML per board.** Take the markup between `<x-dc>` and `</x-dc>`, move its `<helmet><style>` into `<head>`, drop
   `<script type="text/x-dc">` blocks, wrap in `<!doctype html><html><head><meta charset="utf-8">...</head><body>...</body></html>`.
   Save as `docs/flows/NN-slug/screens/NN-MM-slug.html`.
3. **PNG per board** at 2x the board's size with any headless Chromium browser:
   `<browser> --headless=new --hide-scrollbars --force-device-scale-factor=2 --window-size=<w>,<h> --screenshot=<out>.png file:///<in>.html`
   (`msedge` on Windows, `google-chrome` / `chromium` elsewhere). Fonts the machine lacks fall back; say so in `SOURCE.md` and treat the
   HTML as authoritative for metrics.
4. **Design tokens.** If the canvas has a design-system board or shared styles, extract colours, type scale, spacing and radii into
   `docs/design/design-system.md`; code uses tokens, never literals.
5. Write a regeneration recipe in `SOURCE.md` (these steps, with the real paths), so a changed canvas can be re-ingested. Assets are
   regenerated, never hand-edited; owner overrides live in `deviations.md`, not in the assets.

Continue with step 2 of the skill (screens to flows), using the canvas rows as the flow grouping.
