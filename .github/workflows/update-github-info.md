---
name: update-github-info
description: Draft practical GitHub Info updates for Mona from GitHub sources and Awesome Copilot workflows.
intent: Keep Mona's GitHub Info website current with concise, useful guidance backed by official GitHub updates.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
permissions:
  contents: read
strict: true
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
    max: 1
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before researching or editing.

Use the web-fetch tool to review these sources:
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Identify recent updates and useful workflows for developers learning GitHub.
Verify details against the source pages, avoid repeating existing content, and
do not invent facts or publish items that do not add practical value.

Update only `site/content/github-info.md`. Keep additions concise and practical,
preserve useful existing material, and link each item to its source. Identify
whether an item comes from the GitHub Blog, GitHub Changelog, or Awesome Copilot.

If the content has a meaningful update, open one draft pull request for Mona to
review. Use a title that mentions Mona or GitHub Info, and summarize the changes
and their sources in the pull request description. Use the configured
`safe-outputs` `create-pull-request` operation; never write directly to `main`.
If none of the sources supports a useful change, or no content change is needed, use
`noop` with a brief reason.
