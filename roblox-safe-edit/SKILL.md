---
name: roblox-safe-edit
description: Safe workflow for changing an existing Roblox game through Roblox Studio MCP tools. Backs up what will change, makes the smallest fix, play tests it, reports what was and was not tested, and reminds the user to save. Use whenever the user asks to fix, change, add or remove anything in a Roblox place that is open in Studio (scripts, UI, maps, sounds, skills, shops), even if they do not mention backups or testing, and when they ask to undo or restore an earlier change.
---

# Roblox safe edit

People who use AI on a live game mostly get hurt in three ways: the fix breaks something else, there is no way back, or "done" turns out to mean "never tested". This workflow prevents those.

Reply in the user's language, in plain words. Many users are not programmers.

Tool names below are from the Roblox Studio MCP server. If yours are named differently, use the equivalents.

## 1. Find the right place

- Call `list_roblox_studios`. Games often have several places open (lobby, match, world), so match the place by name. If more than one could fit, ask.
- Call `get_studio_state`. If the user is in a playtest, do not stop it without telling them. Edits to the `Edit` datamodel are kept but only show in the next playtest. Edits to `Client` or `Server` vanish when Play stops.

## 2. Understand before touching

- Find the code with `script_grep`, then read it with `script_read`. Also search for everything that uses the function, remote, or value you plan to change, because that is where side effects appear.
- State the cause only when the code or a test shows it. Otherwise call it a guess.
- Reuse the systems, names and style already in the game.
- Look up unfamiliar Roblox APIs (`get_best_practices`, Roblox docs) instead of trusting memory.

## 3. Back up

Before the first edit, copy everything you will change into `ServerStorage.Before_<Task>_<YYYYMMDD>`, using the backup code in [references/backup-restore.md](references/backup-restore.md). If the work grows to include another script or model, back that up before editing it too.

Never overwrite or delete an earlier backup: it may be the only good copy. New objects need no backup, but list them in the report so they can be removed.

## 4. Make the smallest change that works

- Use `multi_edit` for scripts. Leave unrelated code alone, and mention other problems you notice rather than fixing them.
- Keep the server in charge of currency, items, damage and saved data. A client may request a change, but the server must check it.
- Do not change the shape of saved player data unless the task needs it. If it does, explain the effect on existing saves and get a yes first.
- Ask before deleting anything the user made.

## 5. Play test

1. Start Play with `start_stop_play`.
2. Do what a player would do, with `user_mouse_input`, `user_keyboard_input` or `character_navigation`. Click UI by instance path where possible, because screenshot pixels and viewport coordinates can differ in scale.
3. Check the result with `execute_luau` on `Client` or `Server`, and with `screen_capture` for anything visual.
4. Read `get_console_output`. Separate new errors from ones that were already there.
5. Try the original complaint, then one nearby feature that shares the code, then one awkward case (press twice, close midway, respawn).
6. Stop Play if you started it.

If a test fails, fix it and test again. If it still fails after a few tries, say so and offer to restore the backup.

Studio often cannot prove these, so list them as untested unless you truly tested them: teleports between places, real DataStore saves, real phones and gamepads, several players at once, purchases.

## 6. Report and save

Keep it short, in this order:

1. **Result:** what works now, in one sentence.
2. **Changed:** each script or object and what changed.
3. **Tested:** what you actually did in Play and what happened.
4. **Not tested:** what the user should try, and how.
5. **Backup:** the folder name, and that you can restore it on request.
6. **Save:** whether the place is saved. If not, remind them to press Ctrl+S in that Studio window.

Reading code or checking that it compiles is not a test, so never list it as one.

Use `save_place` only when the user asks you to save. Never publish on your own: publishing changes the game for real players.

## Undoing a change

Follow the restore section in [references/backup-restore.md](references/backup-restore.md), then play test again.
