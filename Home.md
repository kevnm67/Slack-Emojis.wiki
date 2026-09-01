# Slack-Emojis

A collection of custom emoji images (Slack, Jira, dev-tool, and meme icons)
plus small Python utilities to maintain them.

## Quick links

- [README](https://github.com/kevnm67/Slack-Emojis/blob/main/README.md) — full emoji table
- [Architecture](Architecture) — how the pieces fit together
- [scripts/update_emojis.py](https://github.com/kevnm67/Slack-Emojis/blob/main/scripts/update_emojis.py) — regenerates the README table, sanitizes filenames
- [scripts/fetch_slack_emojis.py](https://github.com/kevnm67/Slack-Emojis/blob/main/scripts/fetch_slack_emojis.py) — pulls all custom emojis from a Slack workspace
- [SECURITY.md](https://github.com/kevnm67/Slack-Emojis/blob/main/SECURITY.md) — vulnerability reporting

## Quick commands

```bash
make setup   # create venv, install dev deps, install pre-commit hooks
make test    # run the test suite
make lint    # ruff check
make build   # regenerate README.md from Emojis/
SLACK_TOKEN=xoxp-... python3 scripts/fetch_slack_emojis.py
```
