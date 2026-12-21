# NT Academy Learning Roadmap — GitHub Pages

This is a static, read-only publication of the latest local Roadmap. It includes saved course matching, FC/PL recommendations and NEW badges. It contains no management server, source workbook, local state, backups, model or raw outline cache. Visible roadmap and saved analysis data are embedded in index.html and will be readable by site visitors.

## Publish

1. Create a GitHub repository with default branch `main`.
2. Upload the contents of this folder to the repository root, including `.github/workflows/pages.yml`, `site/`, `.gitignore` and this README. Do not upload the entire local Learning Roadmap project.
3. Open **Settings → Pages → Build and deployment → Source → GitHub Actions**.
4. Open **Actions → Deploy NT Academy Roadmap → Run workflow** if deployment has not started automatically.
5. The workflow's deployment result provides the published URL. Both a project path (`https://USER.github.io/REPO/`) and a custom domain work; links use relative assets and hash navigation.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

## Update later

Edit courses and mappings in the local management app. Export again by running `python build_data.py` followed by `python export_github_pages.py` from the local `roadmap-web` folder. Replace the files in the GitHub repository with the newly exported versions and commit. GitHub Actions redeploys the saved snapshot; course updates and AI analysis do not run on GitHub Pages.

## Contents

- `site/index.html`: complete website, including embedded logo, TH Sarabun fonts, icons and saved results.
- `site/assets/fontawesome/6.7.2/LICENSE.txt`: icon attribution/license.
- `site/.nojekyll`: static content marker.
- `.github/workflows/pages.yml`: deploys only `site/`.

No GitHub repository has been created or published by this export.
