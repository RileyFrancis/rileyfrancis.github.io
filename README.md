# rileyfrancis.github.io

Source for [rileyfrancis.github.io](https://rileyfrancis.github.io), my personal site — resume/CV, projects, and coursework — built with Jekyll and deployed to GitHub Pages by GitHub Actions (`.github/workflows/pages.yml`).

## Local development

```sh
script/bootstrap        # install dependencies
bundle exec jekyll serve   # serve at localhost:4000 with live rebuild
```

The CV page and its PDF download are built from the LaTeX in [RileyFrancis/Resume](https://github.com/RileyFrancis/Resume/tree/cv) (`cv` branch), so building them needs LaTeX (`sudo apt install latexmk texlive-latex-base texlive-latex-recommended`). Without it the site still builds, minus the PDF.

## Updating the CV

Edit `resume.tex` on the `cv` branch of [RileyFrancis/Resume](https://github.com/RileyFrancis/Resume/tree/cv) and push. The site fetches it on every build, and rebuilds daily; to publish right away, run the "Deploy to GitHub Pages" workflow by hand. `jekyll serve` fetches once at startup, so restart it to see new changes. The repo and branch are set under `latex_cv` in `_config.yml`. Extra hooks, defined in that branch's `resume.cls`, that leave the normal PDF unchanged:

- `\webonly{...}` — content shown on the website only.
- `\weblink{url}{text}` — a link on the website, plain text in the PDF.
- `\private{...}` — kept when you compile the PDF yourself, left out of the copy published on the site.

## Testing

```sh
script/cibuild
```

Runs a full build, then `htmlproofer`, `rubocop`, and HTML/CSS validation against the built site. CI runs this on every push and pull request (`.github/workflows/ci.yaml`).
