# sadegh-moh.github.io

Personal academic website of Sadegh Mohammadian, built on the [al-folio](https://github.com/alshedivat/al-folio) starter (Jekyll). The site is built and published automatically by GitHub Actions on every push, so nothing needs to be installed locally.

## Deploy (first time)

1. In your local clone of `sadegh-moh.github.io`, delete the old files (`index.html`, `stylesheet.css`, `images/`) and copy everything from this folder in, including the hidden files (`.github/`, `.gitignore`, `.gitattributes`, `.prettierrc`, `.prettierignore`).
2. Commit and push to `master` (or `main`).
3. On GitHub: **Settings → Actions → General → Workflow permissions** → choose **Read and write permissions** and save. The deploy action needs this to push the built site.
4. Open the **Actions** tab and wait for the **Deploy site** workflow to finish (a few minutes). It creates a `gh-pages` branch. Never edit that branch by hand.
5. **Settings → Pages → Build and deployment** → Source: *Deploy from a branch* → Branch: `gh-pages`, folder `/ (root)` → Save.
6. Visit <https://sadegh-moh.github.io>. Later pushes to `master` redeploy automatically.

## Where things live

| What | File |
| --- | --- |
| Bio, links, research experience | `_pages/about.md` |
| Publications (all pages read this) | `_bibliography/papers.bib` — thumbnails go in `assets/img/publication_preview/` |
| CV | `_data/cv.yml` (lines marked `TODO` still need your dates); optional PDF: put it in `assets/pdf/` and uncomment `cv_pdf` in `_pages/cv.md` |
| Teaching | one Markdown file per course in `_teachings/` — copy `_teachings/_example-course.md` and remove the leading underscore |
| Profile photo | `assets/img/prof_pic.jpg` |
| Lab logos | `assets/img/logos/` |
| Site title, favicon, Scholar name matching, feature switches | `_config.yml` |

### Adding a paper

Append a BibTeX entry to `_bibliography/papers.bib`. Useful extra fields: `abbr` (venue badge), `arxiv` (id only), `code`, `pdf`, `website`, `preview` (image file name), `annotation` (shown behind the ⓘ icon), `bibtex_show = {true}`. Your name is highlighted automatically because `scholar.last_name` / `first_name` are set in `_config.yml`.

## Local preview (optional)

Requires Ruby 3.3 and Bundler.

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## Customizing further

al-folio's documentation covers themes, colors and every feature flag: <https://github.com/alshedivat/al-folio/tree/main/docs>.
