---
name: update-github-info
description: Curate practical GitHub Info updates from the official GitHub Blog and Changelog.
intent: Keep the GitHub Info page current with concise, practical guidance backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model: gpt-6-luna
network:
  allowed:
    - copilot
    - github.blog
    - github.com
tools:
  edit: true
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [repos, pull_requests]
safe-outputs:
  create-pull-request:
    reviewers: [mona]
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Then web-fetch both:

- https://github.blog/latest/
- https://github.blog/changelog/

Use the official pages to find recent, verifiable updates that help developers
learn GitHub faster. Only include information relevant to the page's practical
editorial angle. Keep summaries short, paraphrase rather than copy, and link each
new claim to its specific GitHub Blog or Changelog source. Preserve existing
useful content and avoid duplicating topics or updates already covered.

Edit only `site/content/github-info.md`. If neither page provides a relevant,
substantiated update, or the page needs no meaningful change, call `noop` with a
brief reason. Otherwise create one non-draft pull request, request review from
Mona, and summarize the update and its official sources in the PR description.
Do not write directly to the default branch or change any other files.
