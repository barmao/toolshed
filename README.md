# toolshed

Tools I found in the wild and actually use. This repo is the single source of truth
for **The Toolshed** on [bkb.sh](https://bkb.sh/tools) — the site pulls this file
live via jsDelivr, so adding a tool here makes it appear on the blog (no rebuild).

## Add a tool
Append an object to `tools.json`:

```json
{
  "name": "zellij",
  "url": "https://zellij.dev",
  "blurb": "One line: what it does + why it's cool.",
  "tag": "cli",                       // cli · networking · devex · oss · security · ai
  "found": "a meetup lightning talk", // where you discovered it — the story
  "date": "2026-07-08"
}
```

Commit to `main`. It's live within minutes. For an instant update, purge the CDN:
`https://purge.jsdelivr.net/gh/barmao/toolshed@main/tools.json`

PRs welcome — recommend a tool you love.
