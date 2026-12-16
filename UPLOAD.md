# How to put this site on GitHub Pages

The zip holds the source of a Jekyll site. GitHub Pages builds it for you; you don't need to install anything.

1. Open your repository `medhermitator.github.io` on github.com.
2. Delete the old files first, so nothing stale stays public. Old resume PDFs under `file/` contain your phone and home address: remove `file/YuhongLiu_Resume.pdf`, `file/YuhongLiu_Resume_CE.pdf`, `file/YuhongLiu_BI_Resume_20150928.pdf` and `file/Yuhong Liu Analytics Resume.pdf` if they are there. (Simplest: delete everything in the repo, then upload.)
3. Unzip the package on your computer. Click **Add file → Upload files**, and drag in everything *inside* the unzipped folder, including the folders whose names start with `_` (`_config.yml`, `_data`, `_includes`, `_layouts`, `_posts`, `_templates`). Commit.
   - Make sure the `_` folders are included; the site won't build without them. The hidden `.gitignore` file may not upload by drag and drop, and that's fine.
4. Go to **Settings → Pages**. Under "Build and deployment", Source = **Deploy from a branch**, Branch = `main` (or `master`) and folder `/ (root)`. Save.
5. Wait 1–2 minutes and open https://medhermitator.github.io. The **Actions** tab shows the build; a red X there means a build error.

## Afterwards
- Edit CV, publications, teaching and projects in `_data/*.yml` straight on github.com (pencil icon). Remove `guess: true` lines once you've checked an entry; those show a yellow "to confirm" tag.
- Write blog posts as described in `BLOGGING.md`.
- Google Analytics: paste a GA4 ID (G-…) into `google_analytics:` in `_config.yml`.
- Email: set in `_config.yml` under `email:`. It shows as `name [at] domain`, never with an @ or a clickable link.
- Logos: `images/logos/tmu.png` and `uoft.png`, shown at the same height in the header.
