# AI From Scratch: blog template

A [Quarto](https://quarto.org) blog for explaining AI concepts simply and rebuilding them from scratch in Python. Publishes free on GitHub Pages.

## What's inside

```
_quarto.yml                 site settings (title, theme, navbar, links)  <- edit the TODOs
index.qmd                   home page: list of all posts, with category filters
about.qmd                   about page
theme.scss                  dark theme (colours, cards, fonts)
archive.qmd, faq.qmd        archive and FAQ pages
_partials/                  home cards + archive layouts
images/                     avatar + favicon (replace with yours)
_templates/
  build-from-scratch.qmd    template: "Build X from scratch" (deep, runnable code, Colab link)
  paper-in-5-minutes.qmd    template: "Paper X in 5 minutes" (quick, no full code)
posts/
  2026-12-18-perceptron-from-scratch/   sample "Build" post
  2026-12-18-attention-in-5-minutes/    sample "Paper" post
.github/workflows/publish.yml  auto-publish to GitHub Pages on every push
```

Every post follows the same 4 layers: **1. Intuition in 3 lines** (analogy) → **2. How it works** (diagram) → **3. Code** → **4. Go further** (original paper).

## Run it on your computer

1. Install Quarto: https://quarto.org/docs/get-started/
2. Install Python packages: `pip install -r requirements.txt`
3. Preview with live reload: `quarto preview`

## Write a new post

1. Create a folder `posts/YYYY-MM-DD-short-name/`
2. Copy one of the files from `_templates/` into it as `index.qmd`
3. Replace everything in CAPITALS, then `quarto preview`

Python code blocks in "Build" posts are executed when the site is built, so the outputs and plots you see are real. Results are cached in `_freeze/` (commit that folder) so old posts don't re-run.

## Publish on GitHub Pages

1. The repository must be **public** for free GitHub Pages (Settings > General > Danger zone > Change visibility).
2. Settings > Pages > Build and deployment > Source: **GitHub Actions**.
3. Every push to `main` rebuilds and publishes the site (see `.github/workflows/publish.yml`).
4. Replace the `DutyRisto/Blog` placeholders in `_quarto.yml` and the posts.

## Skills

Shareable agent skills live in `skills/<name>/SKILL.md` (copy `skills/_template/`), and are listed on the Skills page (`skills.qmd`).
