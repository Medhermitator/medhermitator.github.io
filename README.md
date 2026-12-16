# Yuhong Liu — personal academic website

Plain one-column Jekyll site, built automatically by GitHub Pages (https://medhermitator.github.io).

## Where things live
- `_data/*.yml` — all content: about (Home page), education, experience, teaching, publications, presentations, awards, service, certifications, skills, languages, projects. Entries with `guess: true` show a yellow "to confirm" tag; delete that line once checked.
- `index.html`, `cv.html`, `publications.html`, `teaching.html`, `projects.html`, `blog/index.html` — page templates that read `_data`.
- `_posts/` — blog posts (see BLOGGING.md; the browser editor is set up in `.pages.yml`).
- `_layouts/` — `default.html` (header with name, logos and menu; footer) and `post.html`.
- `assets/site.css` — the only stylesheet.
- `images/logos/` — `tmu.png` and `uoft.png`, shown at the same height in the header.
- `_config.yml` — title, menu, profile links, email, Google Analytics ID.
