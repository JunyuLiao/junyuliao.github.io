# junyuliao.github.io

Source for Junyu Liao's academic homepage, served by GitHub Pages at
<https://junyuliao.github.io/>.

The site is a single static page (`index.html` + `stylesheet.css`) adapted from
[Jon Barron's website template](https://github.com/jonbarron/jonbarron.github.io).
There is no build step, framework, or package manager.

## Repository layout

```text
index.html        Homepage content (bio, research, publications, experience,
                  education & honors)
stylesheet.css    All styles: fonts, colors, layout, mobile breakpoint
images/           Profile photo, 160x160 thumbnails, favicons
data/             Downloadable CV and other files
.nojekyll         Tells GitHub Pages to serve files as-is (no Jekyll build)
```

## Maintaining the content

All content lives in `index.html`. Sections are plain HTML blocks that can be
copied, edited, or reordered.

- **Profile photo**: replace `images/profile.jpg` with your own photo (a square
  image around 400x400 px works best; non-square photos are center-cropped into
  a circle).
- **CV**: the current CV is linked as `data/Junyu_Liao_CV.pdf` from the
  `bio-links` paragraph near the top of `index.html`.
- **Publications**: each item is an `<article class="paper">`
  block. Copy an existing block and edit the thumbnail, title, authors, venue,
  links, and one- or two-sentence description. Keep your own name in
  `<strong>`. Add `highlighted` to the class (`class="paper highlighted"`) to
  give an item the yellow background.
- **Thumbnails**: use 160x160 images (export at 320x320 for sharp display on
  high-DPI screens) and put them in `images/`. Use `.jpg` for photos and `.png`
  for diagrams. Keep files small (ideally under 200 KB).
- **Experience / education / honors**: each item is a `<div class="entry">`
  block with a colored badge on the left. The badge color is set inline with
  `style="background-color: ..."`; keep badge labels short (one word) so they
  fit on mobile.
- **Status updates**: when a paper's status changes (e.g., accepted), update its
  venue line and the project/publication lists. Keep claims consistent with
  your CV and statements.
- **Unused files**: delete images and files you no longer reference so the
  repository stays small.

Style conventions are documented at the top of `stylesheet.css` (14 px Lato
body, 22 px section headings, blue `#1772d0` used only for links).

## Previewing locally

Open `index.html` directly in a browser, or run a local server from the
repository root (recommended, since it matches how GitHub Pages serves files):

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000/>. To check the mobile layout, use your
browser's developer tools (responsive mode) at widths of about 375 px; the
layout switches to its mobile version at 640 px and below.

## Deploying to GitHub Pages

1. Commit and push changes to the default branch (currently `master`) of
   `github.com/JunyuLiao/junyuliao.github.io`:

   ```sh
   git add -A
   git commit -m "Update homepage"
   git push origin master
   ```

2. In the repository on GitHub, open **Settings → Pages** and confirm that
   **Source** is set to **Deploy from a branch**, with branch `master` and folder
   `/ (root)`. This only needs to be done once.
3. GitHub rebuilds the site automatically after each push; changes usually
   appear at <https://junyuliao.github.io/> within a minute or two. Build status
   is shown under the repository's **Actions** tab.

### Custom domain (optional)

The site does not use a custom domain. To add one later, create a `CNAME` file
containing only the domain name (e.g., `example.com`), configure DNS with your
domain provider, and set the domain under **Settings → Pages**.

## Attribution

The layout, typography, and styling are adapted from Jon Barron's
[jonbarron.github.io](https://github.com/jonbarron/jonbarron.github.io), which
he invites others to reuse. Please keep the attribution link in the page
footer.
