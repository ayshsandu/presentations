# Presentations

Slide decks by Ayesha Dissanayaka, published with GitHub Pages.

Live site: https://ayshsandu.github.io/presentations/

## Talks

| Date | Talk | Event | Slides |
|---|---|---|---|
| 2026-12-10 | What It Really Takes to Build and Run AI Agents in Production | ThunderID Agentic AI Community Day, Colombo | [View](https://ayshsandu.github.io/presentations/2026-12-10-agents-in-production/) |

## Presenting

Each deck is a single self-contained HTML file: fonts and images are embedded, so it also works offline. Open it in a browser and use:

| Key | Action |
|---|---|
| → / Space / PageDown | Next step or slide (works with clickers) |
| ← / PageUp | Back |
| N | Speaker notes and timer |
| F | Full screen |
| T | Reset timer |
| Home / End | First / last slide |

You can link straight to a slide and step with a hash, for example `…/2026-12-10-agents-in-production/#13.2`.

**Note:** speaker notes are part of the published page. Anyone who opens a deck can press N to read them.

## Repository layout

```
index.html                     Landing page listing all talks
assets/fonts/                  Shared fonts for the landing page
YYYY-MM-DD-short-name/
  index.html                   The deck (self-contained)
  cover.jpg                    Title-slide image used on the landing page and in link previews
.nojekyll                      Serve files as-is (no Jekyll processing)
```

## Adding a new talk

1. Create a folder named `YYYY-MM-DD-short-name/`.
2. Put the deck in it as `index.html`.
3. Add a `cover.jpg` (1280×720 screenshot of the title slide).
4. In the root `index.html`, copy an existing `<a class="talk">` block to the top of the list and update the link, image, date, title and description.
5. Add a row to the **Talks** table above.
6. Commit and push. GitHub Pages republishes in a minute or two.

## GitHub Pages setup (one time)

In the repository on GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, then choose branch `main` and folder `/ (root)`.
