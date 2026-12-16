# Madison Sullivan — personal website

Plain HTML + CSS. GitHub Pages hosts it as is, so there's no build step.

## Files
| File | What it is |
|---|---|
| `index.html` | Home: profile, about, research interests, news, skills |
| `research.html` | Current and past projects |
| `publications.html` | Papers and presentations (copy the commented template block for each new one) |
| `teaching.html` | Teaching experience |
| `cv.html` | Web version of the CV + download button |
| `style.css` | All colors, fonts and layout. Colors are at the top. |
| `images/` | `banner.svg` (header art), `profile.svg` (photo placeholder) |
| `files/` | Put PDFs here (CV, papers, slides) |

## Put it online (GitHub Pages)
1. Create a GitHub account, then a new **public** repository named exactly `YOUR-USERNAME.github.io`.
2. On the repo page, click **Add file → Upload files** and drag in everything in this folder, including the `images` and `files` folders. Commit.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io`.

## Before going live
- **Photo:** add your photo as `images/profile.jpg` and change `images/profile.svg` to `images/profile.jpg` in `index.html`.
- **CV PDF:** add it as `files/Madison_Sullivan_CV.pdf`. Consider removing your phone number from the public copy.
- **Links:** in `index.html`, uncomment the GitHub / LinkedIn / Scholar lines and paste your URLs.
- **Link previews:** in `index.html`, replace `YOUR-USERNAME` in the `og:url` line.

## Everyday edits
- **News:** add a new `<li>` at the top of the News list in `index.html`.
- **New page:** copy `teaching.html`, change the content, and add a link to it in the menu bar on **every** page.
- **Banner:** to use a photo instead of the streamline art, put it in `images/` and change `banner.svg` in `style.css`.
- **Colors:** edit `--gold`, `--gold-deep` and `--bar` at the top of `style.css`.
