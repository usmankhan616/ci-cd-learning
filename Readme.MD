# CI/CD Learning Demo

This repository demonstrates an automatic GitHub Actions pipeline for a small static site.

## What happens

- Every push to any branch and every pull request starts the **CI** job. It checks that `site/index.html` exists and is not empty, then packages the site.
- Every push, to any branch, also starts **CD** after CI succeeds. The site is deployed to GitHub Pages.
- Pull requests run CI only.

## One-time setup

Before the first deployment:

1. In **Settings → Pages**, choose **GitHub Actions** as the build and deployment source. The workflow's `GITHUB_TOKEN` cannot create/enable the Pages site by itself.
2. In **Settings → Environments → github-pages**, set **Deployment branches and tags** to **All branches** (or allow the specific branches you want to deploy). Remove required reviewers if deployments should proceed immediately.

The workflow already deploys after CI succeeds on every push; GitHub's environment rules must also allow that branch. Every branch deploys to the same Pages site, so the latest successful deployment replaces the previous one.

The workflow is in `.github/workflows/ci-cd.yml`; the demo page is in `site/index.html`. No build tools or package installation are needed.
