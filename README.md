# Studio site

One-page photo gallery for the concrete planter studio. Plain HTML with no build step.

## Folder layout

```
index.html     the whole site
img/           photos, named by slot number: 01.jpg ... 11.jpg
```

## Adding photos

Name each photo after its slot number and put it in `img/`. A missing file shows a grey placeholder with the slot number and recommended size.

| Slot | Where | Shape | Long side |
|---|---|---|---|
| 01 | Hero, full width | 16:9 | 2400 px |
| 02, 03 | Side-by-side pair | 4:5 portrait | 1600 px |
| 04 | Overlap A, back | 4:5 portrait | 2000 px |
| 05 | Overlap A, front (covers lower right of 04) | 1:1 square | 1400 px |
| 06 | Panorama, full width | 21:9 | 2400 px |
| 07, 08 | Square pair | 1:1 | 1600 px |
| 09 | Overlap B, back | 3:2 landscape | 2400 px |
| 10 | Overlap B, front (covers upper left of 09) | 4:5 portrait | 1400 px |
| 11 | Closing photo, full width | 16:9 | 2400 px |

Export as JPEG at quality 82-90, about 400-900 KB each. Crop to the shape first.
Slot 01 is also the preview image when the link is shared in a text message or on social media.

## Text + image blocks

Two example blocks are on the page: "The Process" (image left) and "Commissions" (image right).
Each one is a `<section class="story">` in `index.html`. Edit the words directly in that section.

- **Photo:** set `data-src` on the block's image, for example `img/story-1.jpg`. Shape: 4:5 portrait, about 1600 px on the long side.
- **Text on the left instead:** use `class="story flip"`.
- **Add another block:** copy a whole `<section class="story"> ... </section>`, paste it between any two photo blocks, then change its text and `data-src`.
- **Remove a block:** delete its whole section.
- On phones the photo always sits above the text.

## Display font (VG5000)

The studio name and the text-block headings use VG5000 by Justin Bihan (Velvetyne Type Foundry), under the SIL Open Font License. Files and license are in `fonts/vg5000/`.

To choose which elements use it, edit the selector list near the top of the `<style>` section:

```css
.name, .story-text h2, .font-display{ font-family:"VG5000", ... }
```

Add or remove selectors there, or add `class="font-display"` to any single element.

## Editing name and email

Open `index.html`, find `const SITE` near the bottom, and change `name` and `email`.
Also change "Studio Name" in the `<title>` and `og:title` lines near the top. Those are read by Google and by link previews before the page's script runs.

## Publishing: Cloudflare Pages (recommended for a business)

1. Push this folder to a GitHub repository.
2. In the Cloudflare dashboard, open Workers & Pages, create a Pages project, and connect it to Git.
3. Pick the repository. Framework preset: None. Build command: leave empty. Output directory: `/`.
4. Deploy. The site goes live at `your-project.pages.dev`, and every push updates it.
5. Optional: add your own domain under the project's Custom domains tab.

## Publishing: GitHub Pages

Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save.
The site goes live at `username.github.io/repo-name`.
GitHub's terms don't allow using Pages to run an online business, so move to Cloudflare Pages before you start selling from the site.

## Replacing a photo

Overwrite the file in `img/` and push. If an old version still shows, hard-refresh with Ctrl+Shift+R (Cmd+Shift+R on a Mac).
