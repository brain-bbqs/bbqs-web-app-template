# Giving the app its own icon

How to get from the placeholder logo to the app's own icon in the header, the browser tab and the README.
An agent does the drawing and the wiring; a person does the choosing.
The small icons on controls follow [**Code style** in `AGENTS.md`](../AGENTS.md#code-style) instead.

## The steps

1. **The person** says in one sentence what the app does, and what the glyph should suggest.
2. **The agent** draws three or four variants as SVG, outside the repository.
   It shows them on one contact sheet, each at 96, 48, 32 and 16 px on a light and a dark background (`--bg` in `@brain-bbqs/ui`'s `tokens.css`).
   A drawing cannot be judged from its SVG text, so the agent renders the sheet, looks at it and fixes what is wrong before showing it.
3. **The person** picks one and asks for changes, one round at a time, with a new contact sheet each round.
4. **The agent** draws the favicon as a second, simpler drawing, and shows it the same way.
   If the full mark is already readable at 16 px, it skips this step and uses `app-logo.svg` wherever `app-favicon.svg` appears below.
5. **The agent** saves the drawings under the names [below](#the-files), makes the PNGs and links the files.
   `app-logo.svg` overwrites the placeholder.
   The app's title goes in each SVG's `aria-label` and in the logo's `alt` in `index.html` and `README.md`.
6. **The person** looks at the browser tab, the header in both themes and the README on GitHub.

A prompt for the first two steps:

> Design an icon for this app, following docs/app-icon.md. The app `<what it does, in one sentence>`. The glyph should suggest `<the action or object its users would recognize>`. `<It works with the EMBER archive, so start from the EMBER logo's flame and brain, as the sibling apps do. | Give it a mark of its own.>` Show me the variants on one contact sheet and wait for my choice.

## Best practices

- **Start from the EMBER logo's flame and brain, as the siblings do, if the app works with the [EMBER archive](https://emberarchive.org/about)**, so that it is recognized as one of them.
  [clip-extractor](https://github.com/brain-bbqs/clip-extractor/blob/main/src/assets/clip-extractor-icon.svg), [encoding-helper](https://github.com/brain-bbqs/encoding-helper/blob/main/src/assets/encoding-helper-icon.svg) and [bbqs-uploader](https://github.com/brain-bbqs/bbqs-uploader/blob/main/src/assets/bbqs-uploader-logo.svg) share the flame and brain, in a gradient of `#f9ed32`, `#ed1c24` and `#810915`.
  What differs is the white glyph in the round badge at the lower right.
- **One idea per icon, and no words.**
  A second idea or a line of text is lost at the sizes an icon is seen at.
- **A separate drawing for 16 and 32 px**, unless the full mark is already readable there.
  The siblings' full mark is not, so [clip-extractor](https://github.com/brain-bbqs/clip-extractor/blob/main/src/assets/clip-extractor-favicon-small.svg) and [encoding-helper](https://github.com/brain-bbqs/encoding-helper/blob/main/src/assets/encoding-helper-favicon.svg) use the badge alone.
- **A square `viewBox` for the favicon, with a little margin around the glyph.**
  The browser draws it in a square, and a glyph that touches the edge looks cut off.
- **Shapes only.**
  `<text>` is drawn in whatever font the viewer has, an embedded bitmap blurs when enlarged, and scripts and linked files do not load in an SVG shown as an image.
- **Check it on light and dark by looking.**
  The browser tab follows the browser's theme, not the app's toggle, so the favicon has to work on both.
- **The SVG is the source.**
  Change the drawing there and make the PNGs again, never edit a PNG.
- **Use another project's logo only with its permission**, and record its license in `REUSE.toml`.
  The blanket entry there declares every file MIT and the Center for Open Neuroscience's, so add an entry for the logo's files below it, with `precedence = "override"`, and the license text under `LICENSES/` (see the `reuse-license-setup` skill).
  A logo used by permission alone has no standard license: name it `LicenseRef-<name>` in that entry, and put the terms of the permission in `LICENSES/LicenseRef-<name>.txt`.
- **Commit only the files that `index.html` or `README.md` refers to.**
  Rejected variants and spare sizes are clutter that someone has to track down and delete later.

## The files

| In `src/assets/`                           | What it is for                                                   | Where it is linked                                      |
| ------------------------------------------ | ---------------------------------------------------------------- | ------------------------------------------------------- |
| `app-logo.svg`                             | The full mark                                                    | The header logo in `index.html`; the top of `README.md` |
| `app-favicon.svg`                          | The small drawing, for the browser tab                           | `index.html`, `rel="icon"`                              |
| `app-favicon-32.png`, `app-favicon-16.png` | The same, for browsers that do not take an SVG                   | `index.html`, `rel="icon"`                              |
| `app-icon-180.png`                         | The full mark on an opaque background, for a phone's home screen | `index.html`, `rel="apple-touch-icon"`                  |

In the `<head>` of `index.html`, in place of the placeholder's one link:

```html
<link rel="icon" type="image/svg+xml" href="/src/assets/app-favicon.svg" />
<link rel="icon" type="image/png" sizes="32x32" href="/src/assets/app-favicon-32.png" />
<link rel="icon" type="image/png" sizes="16x16" href="/src/assets/app-favicon-16.png" />
<link rel="apple-touch-icon" sizes="180x180" href="/src/assets/app-icon-180.png" />
```

## Making the PNGs

Playwright, already here for the tests, makes them.
Run this once from the repository root, and again only if a drawing changes; it is not a script to commit.
It needs `npm ci`, and either `npx playwright install chromium` or `PLAYWRIGHT_CHROMIUM_PATH` set to a browser already on the machine.

```bash
node --input-type=module <<'EOF'
import { readFileSync } from "node:fs";
import { chromium } from "@playwright/test";

const icons = [
  { svg: "app-favicon.svg", png: "app-favicon-32.png", size: 32, margin: 0, background: "transparent" },
  { svg: "app-favicon.svg", png: "app-favicon-16.png", size: 16, margin: 0, background: "transparent" },
  // Opaque and with a margin, since iOS does not keep transparency and rounds the corners.
  { svg: "app-logo.svg", png: "app-icon-180.png", size: 180, margin: 18, background: "white" },
];

const browser = await chromium.launch({ executablePath: process.env.PLAYWRIGHT_CHROMIUM_PATH });
const page = await browser.newPage();
for (const { svg, png, size, margin, background } of icons) {
  const data = readFileSync(`src/assets/${svg}`, "base64");
  await page.setViewportSize({ width: size, height: size });
  await page.setContent(`
    <body style="margin: 0; background: ${background}">
      <img src="data:image/svg+xml;base64,${data}" style="display: block; box-sizing: border-box; width: 100vw; height: 100vh; padding: ${margin}px" />
    </body>`);
  await page.screenshot({ path: `src/assets/${png}`, omitBackground: true });
}
await browser.close();
EOF
```
