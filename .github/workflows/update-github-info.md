---
name: update-github-info
description: Keep GitHub Info current with practical, source-backed updates from the GitHub Blog and Changelog.
intent: Keep GitHub Info practical and current with verified official GitHub Blog and Changelog updates that Mona can review before publication.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md` before making any changes.

Use the web-fetch tool to fetch both:

- https://github.blog/latest/
- https://github.blog/changelog/

Review items published in the seven days immediately before the run starts (UTC). Select only updates that are verified on those official pages, are not already covered in the content, and give developers practical guidance or useful GitHub news. Keep summaries short, preserve the existing page's structure and editorial angle, and link each addition directly to its official source. Do not invent details or turn the page into a link dump.

If a relevant item qualifies, update only `site/content/github-info.md`. Before proposing the change, ensure it is limited to this file. Create one non-draft pull request with a concise summary and source links so Mona can review it before publication; do not write directly to the default branch.

Use `noop` with a brief reason if no new, useful, sufficiently sourced update qualifies or the content is already current. If a required file or either source cannot be accessed, do not guess; use `report_incomplete`.
