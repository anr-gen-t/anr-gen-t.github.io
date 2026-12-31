# GeN-T website

Website of the ANR project GeN-T (Generative AI for Network Digital Twins), published at <https://anr-gen-t.github.io>. Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme (v1).

## Run locally

```bash
bundle install
bundle exec jekyll serve
```

The site is then at <http://localhost:4000>. Restart the server after editing `_config.yml`.

## Update the content

| What | Where |
| :-- | :-- |
| Landing page | `_pages/about.md` |
| News | one file per item in `_news/` |
| Publications | `_bibliography/papers.bib` |
| Partners, members, logos | `_data/partners.yml` and `assets/img/logos/` |
| Work packages | `_pages/consortium.md` |
| Site title, contact note, theme options | `_config.yml` |
| Highlight color of the light theme | `$purple-color` in `assets/css/main.scss` |

### News

A short item, shown in full in the list:

```markdown
---
layout: post
date: 2027-01-15
inline: true
related_posts: false
---

Text of the news, with [links](https://example.org) if needed.
```

For a longer item with its own page, set `inline: false` and add a `title`. Items dated in the future stay hidden until the site is next built after that date.

### Publications

Add BibTeX entries to `_bibliography/papers.bib`, below the two `---` lines. Useful extra fields:

- `abbr`: venue badge, e.g. `abbr={CoNEXT 27}`
- `abstract`, `bibtex_show={true}`: expandable abstract and BibTeX
- `pdf`: file in `assets/pdf/` or a URL
- `arxiv`, `doi`, `hal`, `html`, `code`, `slides`, `website`: link buttons
- `preview`: thumbnail in `assets/img/publication_preview/`
- `selected={true}`: also listed on the landing page when `selected_papers: true` is set in `_pages/about.md`

Project members listed under `scholar` in `_config.yml` are highlighted in author lists.

## Deployment

Each push to `main` builds the site and publishes it to the `gh-pages` branch (`.github/workflows/deploy.yml`). In the repository settings, under Pages, the source must be "Deploy from a branch", with branch `gh-pages` and folder `/ (root)`.
