# Kai Toyosawa — Personal website

A compact, single-column academic website in English and Japanese, with numbered publications, contact details, and a CV.

## Hosting

Live website: https://kaitoyosawa.github.io/

GitHub Pages uses GitHub Actions. The existing workflow in `.github/workflows/publish.yml` compiles the CV with XeLaTeX and publishes the website on every commit to `main`. It can also be run manually from the Actions tab.

## Update the website

- Edit `index.html` for English content and `ja/index.html` for Japanese content. The pages are complete static HTML and work without JavaScript.
- Keep paper titles, authors, years, venues, and links consistent in both language versions. Add new papers at the beginning of each `<ol class="papers">` list and set its `start` attribute to the total paper count. The `reversed` attribute gives the latest paper the largest number.
- Edit `styles.css` for the shared appearance. If changing styles, update the stylesheet version query in both HTML files so returning visitors receive the new CSS.
- Keep canonical and language-alternate metadata aligned with the public URLs. Both pages link to the same English CV.
- Edit `CV.tex` and commit to `main` to update the CV. GitHub Actions compiles it and publishes the result at `/cv.pdf`. The repository's `cv.pdf` is a legacy copy and is not used by the deployment workflow.

The previous `content.js`, `site.js`, `ja/content.js`, and `ja/styles.css` files remain for compatibility with the existing deployment packaging, but the current pages do not load them. Editing those legacy files does not update the displayed website.

## Deployment details

The site uses no external fonts, analytics, or browser dependencies. Its favicon is embedded in the HTML. The workflow installs TeX Live and runs XeLaTeX twice with shell escape disabled. It publishes only the configured website assets and compiled CV, excluding LaTeX source and build logs. Source files remain visible in the public repository. If compilation fails, the previous published site stays available; check the Actions tab for the error.

The robots file, sitemap, Google verification file, and GitHub Pages configuration are retained. Publishing can take several minutes after a commit.
