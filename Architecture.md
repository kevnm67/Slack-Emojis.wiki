# Architecture

This repo is intentionally flat — there's no service, no runtime, and no
component boundary worth a diagram. It's two standalone Python scripts and
a directory of static image assets:

```
Emojis/                    static emoji image files (lowercase snake_case)
scripts/
  update_emojis.py         scans Emojis/, sanitizes filenames, regenerates
                            the README table
  fetch_slack_emojis.py    pulls every custom emoji from a Slack workspace
                            (emoji.list API), resolves alias chains, downloads
                            new files into Emojis/, then chains into
                            update_emojis.py
  tests/                   pytest unit tests
```

## Flow

```
SLACK_TOKEN --> fetch_slack_emojis.py --> emoji.list API
                        |
                        v
              downloads new files into Emojis/
                        |
                        v
                update_emojis.py --> sanitizes filenames, regenerates README.md
```

## Why no d2 diagram

The house convention for this account is d2-only diagrams for architecture.
That convention exists for systems with real component boundaries — services,
queues, data stores, network edges. This repo has none of that: one directory
of static files, two scripts, and a handful of GitHub Actions for labeling,
release drafting, and dependency updates (see `.github/workflows/`). The ASCII
flow above is more legible than a diagram would be for something this flat,
and a diagram here would only add a rendering step with no additional
information.
