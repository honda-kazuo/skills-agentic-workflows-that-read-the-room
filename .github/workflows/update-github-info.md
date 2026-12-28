---
name: update-github-info
description: Refresh the GitHub information page from the official GitHub Blog and Changelog.
intent: Keep Mona's GitHub information page current with practical, official GitHub updates.
model: gpt-6-luna
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
  copilot-requests: write
engine:
  id: copilot
  copilot-sdk: true
  fallback-models:
    - gpt-6-sol
strict: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - "site/content/github-info.md"
    draft: true
    reviewers:
      - mona
---

# Update GitHub Information

Keep the GitHub information page accurate and useful for Mona's audience.

1. Read `notes/mona-notes.md` and follow Mona's editorial guidance.
2. Fetch `https://github.blog/latest/`, `https://github.blog/changelog/`, and `https://awesome-copilot.github.com/workflows/` using the web-fetch tool.
3. Compare the official blog, changelog, and Awesome Copilot workflows sources with `site/content/github-info.md`.
4. Update only `site/content/github-info.md` with short, practical summaries that help developers learn GitHub faster.
5. Mention the source for every update taken from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows.
6. Preserve the existing document structure and Mona's editorial angle unless a source-supported update requires a concise revision.
7. If no meaningful, source-supported change is needed, do not edit the file and call `noop` with a brief reason.
8. When a change is warranted, create a pull request for Mona to review. Do not write directly to `main`.
