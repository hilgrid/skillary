# skillary

A small collection of [Claude Code](https://docs.claude.com/claude-code) slash commands I actually use.

## Install

Drop any file into `~/.claude/commands/` and Claude Code will pick it up as a slash command named after the file (e.g. `nobot.md` becomes `/nobot`).

```sh
curl -o ~/.claude/commands/nobot.md https://raw.githubusercontent.com/hilgrid/skillary/main/nobot.md
```

Or clone the repo and symlink the ones you want.

## Skills

### `/nobot`
Drafts a gracious "no" email, then makes the case for declining so you don't waver. Three modes:
- Paste a message in
- Name a person and let it pull the Gmail thread (needs a Gmail MCP server)
- Ask "any tempting offers?" and let it scan your inbox for real human asks

Saying no is hard. This removes the friction so it doesn't eat your day.
