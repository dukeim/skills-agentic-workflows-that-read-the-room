---
name: update-github-info
description: Keep Mona's GitHub Info page current with concise, practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info page current with concise, practical updates drawn from official GitHub Blog and Changelog posts.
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
  allowed: [defaults, github, github.blog, github.com]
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
the `web-fetch` tool to fetch both https://github.blog/latest/ and
https://github.blog/changelog/.

Review the latest posts and changelog entries published in the past seven days.
Select only items that offer practical value to GitHub users or fit the page's
existing themes. Update the page with concise summaries linked to their original
sources, clearly identifying each source as GitHub Blog or GitHub Changelog.
Keep a `Recent updates` section to at most five items, avoid duplicate links,
and preserve the page's existing editorial direction and useful content.

If neither source has a relevant new item, or the page needs no meaningful
change, call `noop` with a brief reason. Otherwise, propose the change using the
configured `create-pull-request` safe output for Mona to review. Do not write
directly to `main` or use direct GitHub/API writes.
