# matchangwoo.github.io

Personal homepage of Changwoo Jeon, hosted on GitHub Pages: https://matchangwoo.github.io

## Template

This site is built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (MIT License), a fork of the Minimal Mistakes Jekyll theme.

## How to edit

- Site settings and sidebar profile: `_config.yml`
- Main page content: `_pages/about.md`
- Top navigation menu: `_data/navigation.yml`

Every push to `master` is built and deployed automatically by GitHub Actions (`.github/workflows/jekyll.yml`).

## Run locally

    bundle install
    bundle exec jekyll serve -l -H localhost

Then open http://localhost:4000.
