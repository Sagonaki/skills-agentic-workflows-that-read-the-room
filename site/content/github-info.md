# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent updates

- **Copilot cloud sessions can read your dotfiles.** Store personal skills, custom agents, and custom instructions in a `.copilot` folder in your dotfiles repository, then enable sync in Copilot in the cloud settings. They apply to cloud sessions started on github.com and GitHub Mobile. Source: [Customize GitHub Copilot in the cloud with dotfiles](https://github.blog/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/) (December 17, 2026).
- **Pull request Overview page (public preview).** You can rerun failed Actions jobs from the Checks list and dismiss reviews from the review card without opening the merge box, if you have the required repository permissions. The preview is available on GitHub Free, Team, and Enterprise. Source: [Rerun checks and manage reviews from pull request Overview](https://github.blog/changelog/2026-12-17-pull-request-overview-page-improvements-public-preview/) (December 17, 2026).
- **GitHub Apps can trust Actions workflows (public preview).** A workflow can exchange its OIDC token for a short-lived installation token, which reduces the need to store and rotate a GitHub App private key in Actions secrets. It requires a policy on the app, `actions/create-github-app-token` v3.5.0 or later, and `id-token: write`. Source: [GitHub Apps now trust Actions workflows as credentials](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/) (December 18, 2026).
