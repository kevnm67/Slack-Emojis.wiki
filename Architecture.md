# Architecture

Two standalone Python entry points, a validator, and a directory of static
image assets — no services, no runtime, no network boundary beyond the Slack
API call itself.

<a href="architecture-dark-9e1aedfc.svg" target="_blank">
  <img src="architecture-dark-9e1aedfc.svg" alt="fetch_slack_emojis.py pulls emoji.list from Slack using SLACK_TOKEN and downloads into Emojis/, update_emojis.py sanitizes filenames and regenerates README.md, emoji_spec.py validates the collection against Slack's limits and provenance.json, and GitHub Actions gates all of it" width="100%">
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

```text
Emojis/                             static emoji image files (lowercase snake_case)
provenance.json                     where each emoji came from, and under what license
src/slack_emojis/
  update_emojis.py                  scans Emojis/, sanitizes filenames, regenerates
                                     the README table
  fetch_slack_emojis.py             pulls every custom emoji from a Slack workspace
                                     (emoji.list API), resolves alias chains, downloads
                                     new files into Emojis/, then chains into
                                     update_emojis.py
  emoji_spec.py                     validates images against Slack's limits and audits
                                     the whole collection
tests/                               pytest suite (mirrors src/slack_emojis/)
.claude/skills/emoji-authoring/      the skill for adding an emoji
.claude/agents/emoji-curator.md      read-only pre-PR auditor
```

## Validation

`emoji_spec.py` is the gate. It enforces Slack's real limits — under 128 KB,
PNG/JPEG/GIF only, GIFs capped at 50 frames — and treats non-square images as
a warning, since Slack scales them.

Two of its checks exist because of bugs that actually shipped:

- **Tracked-name drift.** On macOS a case-only rename (`Example.png` →
  `example.png`) succeeds on disk while git records nothing, so git keeps the
  old capitalization and GitHub — which is case-sensitive — serves a broken
  image with no local symptom.
- **Duplicate names.** Two files differing only by extension both claim one
  Slack emoji name.

Copyright signals (missing `provenance.json` entry, a name matching a known
brand, embedded copyright metadata) warn by default and fail only under
`--committing`, because uploading an emoji to your own workspace and
redistributing it in a public repo are different acts.

CI runs `emoji_spec --audit` on every PR, so these fail the build rather than
being noticed in a screenshot.
