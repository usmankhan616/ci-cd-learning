# CI/CD Learning Demo

This repository demonstrates an automatic GitHub Actions pipeline for a small static site.

## What happens

- Every push to any branch and every pull request starts the **CI** job. It checks that `site/index.html` exists and is not empty, then packages the site.
- Every push, to any branch, also starts **CD** after CI succeeds. The site is deployed to GitHub Pages.
- Pull requests run CI only.

## One-time setup

Before the first deployment, open the repository's **Settings → Pages** and choose **GitHub Actions** as the build and deployment source. The workflow's `GITHUB_TOKEN` cannot create/enable the Pages site by itself. After this one-time setup, every successful push deploys automatically.

The workflow is in `.github/workflows/ci-cd.yml`; the demo page is in `site/index.html`. No build tools or package installation are needed.
