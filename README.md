# stefabat.github.io

Source of <https://stefabat.github.io>, built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme.

## Run locally

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --livereload --port 8080
```

## Edit content

| Content | File |
| --- | --- |
| Biography and photo | `_pages/about.md`, `assets/img/prof_pic.jpg` |
| Publications | `_bibliography/papers.bib` |
| CV | `_data/cv.yml` |
| Repositories | `_data/repositories.yml` |

The blog, news, projects, repositories, teaching and people pages are disabled through `exclude` in `_config.yml`.

Pushing to `master` builds the site and deploys it to the `gh-pages` branch.
