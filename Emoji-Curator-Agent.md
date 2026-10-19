# Emoji curator agent

A read-only subagent that audits the emoji collection before a PR lands. It
verifies with commands and reports what it actually saw — it never edits files
and never judges an image by its filename.

Source: [`.claude/agents/emoji-curator.md`](https://github.com/kevnm67/Slack-Emojis/blob/main/.claude/agents/emoji-curator.md)

Runs on **haiku** — the work is running three commands and reading their
output, which does not need a larger model.

## When to use it

Adding several emoji at once, an emoji rendering wrong on GitHub, the README
table looking out of sync with the files on disk, or a general "is the emoji
set healthy" check.

## What it checks

```bash
python -m slack_emojis.emoji_spec --audit
python -m slack_emojis.update_emojis --dry-run | diff - README.md
git status --porcelain
```

1. **Every emoji is a valid, uploadable Slack image.** The audit is the
   authority. Errors are failures; warnings (non-square, sub-128px) are
   informational and are not reported as failures.
2. **The README matches the files on disk.** A non-empty diff means someone
   hand-edited the generated table or skipped `make build`.
3. **git and the filesystem agree on every filename.** Catches case-only
   renames, which look fine locally and render as broken images on GitHub.
4. **New files are actually staged.** An emoji on disk but never `git add`ed
   vanishes from the PR while the README still references it.

## Output

```markdown
VERDICT: PASS | FAIL — <one clause>

| Emoji | Status | Detail |
|---|---|---|
| name | PASS/FAIL | error text, or "-" |

Warnings (not failures): <count, or "none">
Commands run: <the exact commands, with exit codes>
```

## Constraints it operates under

- Read-only. It reports what must change; it does not change it.
- No claim of a passing check without the command output that shows it.
- If a command fails to run at all, it says so rather than inferring the result
  from a file listing.
- It does not recommend "fixing" non-square emoji — Slack accepts them.
