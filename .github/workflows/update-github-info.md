---
name: update-github-info
description: Keep Mona's GitHub Info page current with concise, practical updates from GitHub sources and Awesome Copilot workflows.
intent: Keep Mona's GitHub Info page current with practical, source-linked guidance from GitHub Blog, Changelog, and Awesome Copilot workflows.
strict: true
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed: [defaults, github, github.blog, github.com, awesome-copilot.github.com]
tools:
  edit: {}
  web-fetch: {}
safe-outputs:
  create-pull-request:
    reviewers: [mona]
    draft: false
    base-branch: main
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use
the `web-fetch` tool to fetch https://github.blog/latest/,
https://github.blog/changelog/, and
https://awesome-copilot.github.com/workflows/.

Review the latest Blog posts and Changelog entries published in the past seven
days, along with relevant workflows listed on the Awesome Copilot workflows
page. Select only items that offer practical value to GitHub users or fit the
page's existing themes. Update the page with concise summaries linked to their
original sources, clearly identifying each source as GitHub Blog, GitHub
Changelog, or Awesome Copilot. Keep a `Recent updates` section to at most five
items, avoid duplicate links, and preserve the page's existing editorial
direction and useful content.

If the sources contain no relevant additions, or the page needs no meaningful
change, call `noop` with a brief reason. Otherwise, propose the change using
the configured `create-pull-request` safe output for Mona to review. Do not
write directly to `main` or use direct GitHub/API writes.
