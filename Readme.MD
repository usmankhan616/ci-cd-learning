# CI/CD Learning Demo

This repository demonstrates an automatic GitHub Actions pipeline for a small static site.

## What happens

- Every push to any branch and every pull request starts the **CI** job. It checks that `site/index.html` exists and is not empty, then packages the site.
- Every push, to any branch, also starts **CD** after CI succeeds. The site is deployed to GitHub Pages.
- Pull requests run CI only.

## One-time setup

In the repository's **Settings → Pages**, choose **GitHub Actions** as the build and deployment source if it is not already selected. The workflow deploys automatically after the next successful push to any branch.

The workflow is in `.github/workflows/ci-cd.yml`; the demo page is in `site/index.html`. No build tools or package installation are needed.
