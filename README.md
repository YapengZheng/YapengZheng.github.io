# Yapeng Zheng's Personal Website

The personal website of Yapeng Zheng, Ph.D. Candidate in Economics at CUHK: https://yapengzheng.github.io/

One HTML page with no build step, published by GitHub Pages from the `main` branch.

## Structure

- `index.html`: the page (HTML and CSS; light and dark themes follow the system setting)
- `assets/img/portrait.jpg`: the portrait shown on the page (480 x 480, cropped from `prof_pic.jpg`)
- `assets/img/apple-touch-icon.png`: the icon for phone home screens
- `CV.tex`: LaTeX source of the CV
- `files/CV.pdf`: the CV linked from the page (`CV.pdf` in the root is the build output)
- `sitemap.xml`, `robots.txt`: for search engines

## Updating the CV

Run XeLaTeX twice so the PDF bookmarks are right, then copy the PDF:

```bash
xelatex CV.tex
xelatex CV.tex
cp CV.pdf files/CV.pdf
```

The build files (`CV.aux`, `CV.log`, `CV.out`, `CV.synctex.gz`) are ignored by git.

## Adding a paper

Copy one `<li class="paper">` block in `index.html`. The title links to the paper (arXiv or SSRN). Optional status line: `<span class="badge accepted">`, `badge rr` (revise and resubmit), or `badge submitted`.

## Local preview

```bash
python -m http.server 4000
```

Then visit `http://localhost:4000`.
