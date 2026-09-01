# Emoji authoring skill

A Claude Code skill that runs the add-an-emoji pipeline in order, so the
validate → record → place → regenerate → audit sequence actually happens
instead of being half-remembered.

Source: [`.claude/skills/emoji-authoring/`](https://github.com/kevnm67/Slack-Emojis/tree/main/.claude/skills/emoji-authoring)

## When it triggers

Adding a new emoji, dropping in an image to turn into a Slack emoji, asking
why an emoji renders broken or is missing from the README, cleaning up emoji
filenames, or checking whether the collection is still valid — including when
none of those words are used explicitly.

## The pipeline

| Step | Command |
|---|---|
| 1. Validate the candidate | `python -m slack_emojis.emoji_spec <file> --name <name>` |
| 2. Fix what it reports | re-run until it passes |
| 3. Record where it came from | edit `provenance.json` |
| 4. Gate for this repo | `python -m slack_emojis.emoji_spec <file> --committing` |
| 5. Place it | move into `Emojis/` under the sanitized name |
| 6. Regenerate | `make build` |
| 7. Audit | `python -m slack_emojis.emoji_spec --audit` |
| 8. Confirm | `git status` shows the file *and* the README change |

Step 7 is what CI runs, and the only step that catches tracked-name drift.

## Slack's constraints

| Rule | Value | Severity |
|---|---|---|
| File size | under 128 KB | error |
| Formats | PNG, JPEG, GIF | error |
| GIF frames | 50 max | error |
| Shape | square preferred | warning — Slack scales non-square |
| Dimensions | 128x128 for retina | warning below that |
| Name | lowercase snake_case | auto-sanitized |

Verified against [Slack's help article](https://slack.com/help/articles/206870177-Add-custom-emoji-and-aliases-to-your-workspace).

## Copyright

Uploading an emoji to your own workspace and committing it to this **public**
repo are different acts — only the second is redistribution. Copyright notes
warn and pass by default; under `--committing` they fail.

The checks are advisory signals, not a legal determination: a missing
`provenance.json` entry, a name matching a known brand or character, and any
copyright field embedded in the image metadata.

## Where to get emoji

[Slackmojis](https://slackmojis.com/) is the best place to *find* Slack emoji
and a poor place to *source* files for this repo — its images are user
submissions of largely third-party fan art with no stated license.

Safe to redistribute, lightest obligations first:

| Source | License | Attribution |
|---|---|---|
| [Fluent Emoji](https://github.com/microsoft/fluentui-emoji) | MIT | copyright + license text |
| [Noto Emoji](https://github.com/googlefonts/noto-emoji) | Apache 2.0 | notice, note modifications |
| [Twemoji](https://github.com/jdecked/twemoji) (jdecked fork) | CC BY 4.0 | credit + license link |
| [OpenMoji](https://openmoji.org/) | CC BY-SA 4.0 | credit + ShareAlike |

Conditional: [emoji.gg](https://emoji.gg/) licenses per emoji — only its CC BY
4.0 and WTFPL items may be redistributed. [Mutant Standard](https://mutant.tech/)
is CC BY-NC-SA 4.0, so non-commercial only.

Full detail, including what to avoid and why:
[`references/emoji-sources.md`](https://github.com/kevnm67/Slack-Emojis/blob/main/.claude/skills/emoji-authoring/references/emoji-sources.md).

## Gotchas the skill encodes

- **A case-only rename silently does nothing on macOS.** `Example.png` →
  `example.png` succeeds on disk but git records no change, so GitHub keeps
  serving the old name and the image breaks with no local symptom.
- **The README emoji table is generated.** Never hand-edit it; run `make build`.
- **Reading the emoji list renames files as a side effect.** Running the
  generator sanitizes filenames on disk.
- **Non-square is a warning, not an error.** 31 emoji in the collection are
  non-square and render fine.
