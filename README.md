# Flyers By Night website

The one-page website for **www.flyersbynight.co.uk**. It is plain HTML, CSS and a little JavaScript, with no build step. Cloudflare Workers serves the files in this folder exactly as they are.

## The files

| File | What it is |
| --- | --- |
| `index.html` | The whole website: page content, styles and scripts. |
| `images/logo.webp` | The logo used in the header and footer (transparent background). |
| `images/moth.webp` | The moth emblem in the hero section. |
| `images/gallery/` | The 4 photos in the "Recent work" gallery. |
| `facts.json` | The "From the history of print" facts. Instructions are inside the file. |
| `promotions.json` | The "Current offers". Instructions are inside the file. The offers section is switched off (commented out) in `index.html` for now. |
| `FBNLogo.png` | Full-size logo, used when the site is shared on social media and by Google. |
| `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` | Browser tab and phone home-screen icons. |
| `robots.txt`, `sitemap.xml` | Tell search engines what to index. |
| `flyers-by-night.html` | An older copy of the page. Nothing links to it; it can be deleted. |
| `wrangler.jsonc` | Cloudflare settings. The Worker is called `flyersbynight`. There are deliberately **no routes or custom domains** in it, so a deploy can never change DNS for flyersbynight.co.uk. |
| `.assetsignore` | Files Cloudflare must not publish (this README, `wrangler.jsonc` and so on). |

## Colours

The colours match the shop sign. They are set once, at the top of the `<style>` block in `index.html`:

| Name | Colour | Used for |
| --- | --- | --- |
| `--sky-top` → `--sky-bottom` | `#4A1F52` → `#17071B` | The night-sky gradient behind the top section |
| `--ink` | `#1E0A22` | Dark sections, dark buttons |
| `--gold` | `#F4B63F` | Main buttons, highlighted words, stars |
| `--cream` | `#FFF4DC` | Text on dark backgrounds |
| `--paper` / `--paper-dim` | `#FFF9EE` / `#F6ECDA` | Light page backgrounds |
| `--purple` | `#4A1F52` | Accent text and icons on light backgrounds |

Gold text is only used on dark backgrounds: on the light backgrounds it is too faint to read easily.

## Adding a gallery photo

The gallery always shows **exactly 4 photos**: 2 × 2 on computers and tablets, one above the other on phones. To add a new photo, replace one of the existing four rather than adding a fifth.

1. Prepare the photo. Landscape 4:3 looks best (for example 800 × 600 pixels). Other shapes are cropped to 4:3 automatically. Save it as `.webp` or `.jpg` and keep it under about 150 KB.
2. Put it in `images/gallery/`, with a short name in lower case and no spaces, for example `images/gallery/wedding-canvas.webp`.
3. In `index.html`, find the `gallery-grid` section, delete one of the four `<figure>` blocks, and paste this in its place:

```html
      <figure class="gallery-item">
        <img src="images/gallery/wedding-canvas.webp" width="800" height="600" alt="" loading="lazy">
        <figcaption>Short caption shown on the photo</figcaption>
      </figure>
```

4. Change `src` to your file name, set `width` and `height` to the photo's real size in pixels, and write the caption. Leave `alt=""` empty: screen readers read the caption instead.
5. Delete the old photo's file from `images/gallery/` if nothing uses it any more.

Three of the four photos are currently on-brand placeholders (`flyers.webp`, `booklets.webp`, `t-shirts.webp`). Only `canvas-print.webp` is a real photo.

## How changes go live: branch → preview → merge

`main` is the live website. Nobody pushes to `main` directly.

1. **Branch.** Every change is made on its own branch, for example `new-gallery-photos`.
2. **Pull request.** The branch gets a pull request on GitHub into `main`.
3. **Preview.** Cloudflare builds every branch automatically and publishes a preview at (anyone with the link can open it, but search engines are not told about it):

   `https://<branch>-flyersbynight.nic-999.workers.dev`

   The live `main` version is also at `https://flyersbynight.nic-999.workers.dev/`.

   For example, branch `new-gallery-photos` is previewed at `https://new-gallery-photos-flyersbynight.nic-999.workers.dev`. The "Workers Builds: flyersbynight" check on the pull request links to the build page in Cloudflare, which shows the exact preview link.
4. **Review.** Nic checks the preview on a phone and a computer.
5. **Merge.** Only Nic decides when a change goes live, by pressing **Merge** on the pull request (or by telling Claude "merge"). Merging into `main` deploys it to the live Worker within a minute or two.

Until Nic says otherwise, the live domain still points at the old IONOS site, and email runs on Microsoft 365. Do not add Worker routes or custom domains, and do not change DNS, without Nic's go-ahead.

## Checks before handing over a change

- The HTML is valid (https://validator.w3.org/nu/).
- There are no errors in the browser console.
- There is no sideways scrolling at 320, 375, 768 and 1280 pixels wide.
- The phone, email, WhatsApp and Facebook links work, and every link to another website has `rel="noopener"`.
- Lighthouse (mobile) scores 90+ for Performance, Accessibility, Best Practices and SEO.
- The JSON-LD business details pass https://search.google.com/test/rich-results and https://validator.schema.org/.
- The gallery shows exactly 4 photos and looks right.
