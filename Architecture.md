# Architecture

Two standalone Python scripts and a directory of static image assets — no
services, no runtime, no network boundary beyond the Slack API call itself.

<a href="architecture-dark-6611f48e.svg" target="_blank">
  <img src="architecture-dark-6611f48e.svg" alt="fetch_slack_emojis.py pulls emoji.list from Slack using SLACK_TOKEN, downloads new files into Emojis/, then chains into update_emojis.py which sanitizes filenames and regenerates README.md" width="100%">
</a>

*Click diagram to open full size. It is vector, so it stays sharp at any zoom.*

Diagram source is [`architecture.d2`](https://github.com/kevnm67/Slack-Emojis/wiki/architecture.d2). The
rendered SVG's filename is content-hashed (`architecture-dark-<hash>.svg`) so a stale CDN/browser
cache can never serve an outdated diagram under the same URL. Regenerate with:

```bash
d2 validate architecture.d2
d2 --bundle --theme 200 --layout elk architecture.d2 architecture-dark.svg
HASH=$(shasum -a 256 architecture-dark.svg | cut -c1-8)
mv architecture-dark.svg architecture-dark-$HASH.svg
# then update the two references above to the new hash and delete the old SVG
```

## Components

```
Emojis/                             static emoji image files (lowercase snake_case)
src/slack_emojis/
  update_emojis.py                  scans Emojis/, sanitizes filenames, regenerates
                                     the README table
  fetch_slack_emojis.py             pulls every custom emoji from a Slack workspace
                                     (emoji.list API), resolves alias chains, downloads
                                     new files into Emojis/, then chains into
                                     update_emojis.py
tests/                               pytest unit tests (mirrors src/slack_emojis/)
```
