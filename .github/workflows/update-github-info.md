---
name: update-github-info
description: Propose concise, source-linked updates to the GitHub Info page for Mona's review.
intent: Keep Mona's GitHub Info page current with practical, source-linked updates from GitHub Blog, Changelog, and Awesome Copilot workflows.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:body "gh-aw-workflow-id: update-github-info"'
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model-routing: false
model: claude-sonnet-5.5
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    title-prefix: "[GitHub Info] "
    branch-prefix: "mona-updates/"
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Web-fetch each of
these pages:

- `https://github.blog/latest/`
- `https://github.blog/changelog/`
- `https://awesome-copilot.github.com/workflows/`

Find new, verifiable items that are useful to developers and fit the site's
practical GitHub guidance. Use Blog and Changelog posts for recent GitHub news
and Awesome Copilot for workflow examples. Preserve the existing content and
editorial angle. Update only `site/content/github-info.md`; keep additions
concise and include a direct source link for every claim or example. Do not
infer details that the sources do not support.

Open at most one non-draft pull request for Mona to review, summarizing the
changes and linking their sources. Never merge it or write directly to the
default branch. Use the configured `create-pull-request` safe output only.

If neither page contains a relevant update or the target page needs no material
change, call `noop` with a brief reason. If a required source or repository
file cannot be read, report the run as incomplete rather than guessing or
opening a partial PR.
