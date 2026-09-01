# Slack-Emojis

A collection of custom emoji images (Slack, Jira, dev-tool, and meme icons)
plus small Python utilities to maintain them.

## Quick links

- [README](https://github.com/kevnm67/Slack-Emojis/blob/main/README.md) — full emoji table
- [Architecture](Architecture) — how the pieces fit together
- [Emoji authoring skill](Emoji-Authoring-Skill) — the add-an-emoji pipeline, Slack's limits, licensing
- [Emoji curator agent](Emoji-Curator-Agent) — read-only pre-PR audit
- [src/slack_emojis/update_emojis.py](https://github.com/kevnm67/Slack-Emojis/blob/main/src/slack_emojis/update_emojis.py) — regenerates the README table, sanitizes filenames
- [src/slack_emojis/fetch_slack_emojis.py](https://github.com/kevnm67/Slack-Emojis/blob/main/src/slack_emojis/fetch_slack_emojis.py) — pulls all custom emojis from a Slack workspace
- [src/slack_emojis/emoji_spec.py](https://github.com/kevnm67/Slack-Emojis/blob/main/src/slack_emojis/emoji_spec.py) — validates emoji against Slack's limits
- [SECURITY.md](https://github.com/kevnm67/Slack-Emojis/blob/main/SECURITY.md) — vulnerability reporting

## Quick commands

```bash
make setup   # create venv, install dev deps, install pre-commit hooks
make test    # run the test suite
make lint    # ruff check
make build   # regenerate README.md from Emojis/
SLACK_TOKEN=xoxp-... make fetch

python -m slack_emojis.emoji_spec new.png    # validate one candidate
python -m slack_emojis.emoji_spec --audit    # check the whole collection
```

## Adding an emoji

Use the `emoji-authoring` skill — it runs the validate → record provenance →
place → regenerate → audit pipeline in order. The short version:

1. `python -m slack_emojis.emoji_spec <file> --name <name>`
2. Record the source and license in `provenance.json`
3. Re-run with `--committing` (this is the gate for adding to a public repo)
4. Move into `Emojis/`, then `make build`
5. `python -m slack_emojis.emoji_spec --audit`

Slack's limits: under 128 KB, PNG/JPEG/GIF, GIFs capped at 50 frames, square
preferred. `SLACK_TOKEN` must be a **user** token (`xoxp-`) with the
`emoji:read` scope — a bot token will not work.
