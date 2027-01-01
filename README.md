# roblox-safe-edit

An agent skill that helps AI change your Roblox game without breaking it.

[ภาษาไทย](README.th.md)

AI edits to an existing game often go wrong in three ways: the fix breaks something else, there is no way back, or "done" means "never tested". This skill gives the AI a workflow to avoid that.

## What it does

- **Finds the right place** and reads the related code before touching anything
- **Backs up first** to a dated folder in `ServerStorage`
- **Makes the smallest change** and leaves unrelated code alone
- **Play tests** the change and checks the console for new errors
- **Reports honestly** what was tested and what was not
- **Can restore** the backup when you ask
- **Reminds you to save** and never publishes on its own

## Requirements

- An AI agent connected to Roblox Studio through MCP
- Your game open in Studio

## Install

Download `roblox-safe-edit.zip` from this repository and unzip it.

**Claude Code:** put the `roblox-safe-edit` folder in your user skills folder, then start a new session.

- Windows: `%USERPROFILE%\.claude\skills\`
- macOS and Linux: `~/.claude/skills/`

**Claude app or web:** upload the zip on the page where you manage Skills.

**Other agents that support `SKILL.md`** (such as Codex, Cursor, Gemini CLI or GitHub Copilot): put the folder in that agent's skills folder. Check its docs for the location.

**Agents with MCP but no skills:** add the contents of `SKILL.md` and `references/backup-restore.md` to your custom instructions, or paste them into the chat.

## Use

Ask for what you need as usual:

> The buy button in my shop doesn't take any coins. Please fix it.

If the skill does not start by itself, say "use roblox-safe-edit". To undo a change, say "restore the backup".

## Good to know

- Built for Claude. Other agents have not been tested yet.
- The bundled backup and restore code was tested in Studio on a small sample place, not on a large real game.
- The skill lowers the risk but cannot prevent every mistake. Save your game before important work.

Found a problem? Please open an issue.

## License

[MIT](LICENSE)
