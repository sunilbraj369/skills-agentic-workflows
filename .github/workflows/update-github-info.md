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
    - awesome-copilot.github.com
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

Use the web-fetch tool to fetch all three sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

For the GitHub Blog and Changelog, review items published in the seven days immediately before the run starts (UTC). From the Awesome Copilot workflows page, select only currently listed workflows that offer a new, practical example relevant to the page; do not imply an item is recent unless its publication date is stated. In every source, include only verified information not already covered in the content. Keep summaries short, preserve the existing page's structure and editorial angle, and link each addition directly to its source. Do not invent details or turn the page into a link dump.

If a relevant item qualifies, update only `site/content/github-info.md`. Before proposing the change, ensure it is limited to this file. Create one non-draft pull request with a concise summary and source links so Mona can review it before publication; do not write directly to the default branch.

Use `noop` with a brief reason if no new, useful, sufficiently sourced update qualifies or the content is already current. If a required file or any source cannot be accessed, do not guess; use `report_incomplete`.
