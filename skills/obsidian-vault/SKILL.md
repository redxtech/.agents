---
name: obsidian-vault
description: "Interact with Obsidian vaults using the Obsidian CLI when the desktop app is running, or via the synced headless mirror at $OBSIDIAN_VAULT_PATH when the app is closed or on headless hosts. Read, create, search, and manage notes, tasks, properties, and backlinks. Also supports plugin and theme development with commands to reload plugins, run JavaScript, capture errors, take screenshots, and inspect the DOM. Use when the user asks to interact with their Obsidian vault, manage notes, search vault content, perform vault operations from the command line, or develop and debug Obsidian plugins and themes."
---

# Obsidian Vault

Use the `obsidian` CLI to interact with a running Obsidian desktop instance. When Obsidian is closed or on a headless host, use the synced headless mirror at `$OBSIDIAN_VAULT_PATH` instead (see [Headless vault access](#headless-vault-access)).

## Command reference

Run `obsidian help` to see all available commands. This is always up to date. Full docs: https://help.obsidian.md/cli

## Syntax

**Parameters** take a value with `=`. Quote values with spaces:

```bash
obsidian create name="My Note" content="Hello world"
```

**Flags** are boolean switches with no value:

```bash
obsidian create name="My Note" silent overwrite
```

For multiline content use `\n` for newline and `\t` for tab.

## File targeting

Many commands accept `file` or `path` to target a file. Without either, the active file is used.

- `file=<name>` — resolves like a wikilink (name only, no path or extension needed)
- `path=<path>` — exact path from vault root, e.g. `folder/note.md`

## Vault targeting

Commands target the most recently focused vault by default. Use `vault=<name>` as the first parameter to target a specific vault:

```bash
obsidian vault="My Vault" search query="test"
```

## Common patterns

```bash
obsidian read file="My Note"
obsidian create name="New Note" content="# Hello" template="Template" silent
obsidian append file="My Note" content="New line"
obsidian search query="search term" limit=10
obsidian daily:read
obsidian daily:append content="- [ ] New task"
obsidian property:set name="status" value="done" file="My Note"
obsidian tasks daily todo
obsidian tags sort=count counts
obsidian backlinks file="My Note"
```

Use `--copy` on any command to copy output to clipboard. Use `silent` to prevent files from opening. Use `total` on list commands to get a count.

## Headless vault access

When Obsidian is closed or on a headless host, read and edit the synced vault at `$OBSIDIAN_VAULT_PATH` (`~/.local/share/obsidian-headless/vaults/Main`). Do not modify the desktop vault directory directly from headless tools.

### Renames, moves, and backlinks

Obsidian updates incoming links automatically when you rename or move a note through the `obsidian` CLI. Headless filesystem edits do not update backlinks automatically.

If you must rename, move, or delete a note in `$OBSIDIAN_VAULT_PATH`:

1. Avoid renaming or moving notes in headless mode unless the user asks for it.
2. Search `$OBSIDIAN_VAULT_PATH` with `rg` for incoming references to the old note name and relative path. Check wikilinks (`[[Note]]`, `[[folder/Note]]`, `[[Note|Alias]]`, `[[Note#Heading]]`), embeds (`![[...]]`), markdown links, YAML frontmatter, and `.canvas` or `.base` files.
3. Rename, move, or delete the note.
4. Update each matching link to the new target. Keep existing aliases, heading anchors, and embed syntax.
5. Skip matches inside fenced code blocks unless the code example should also change.
6. Run `rg` again after the edit to confirm no stale links to the old note remain.

## Plugin development

### Develop/test cycle

After making code changes to a plugin or theme, follow this workflow:

1. **Reload** the plugin to pick up changes:
   ```bash
   obsidian plugin:reload id=my-plugin
   ```
2. **Check for errors** — if errors appear, fix and repeat from step 1:
   ```bash
   obsidian dev:errors
   ```
3. **Verify visually** with a screenshot or DOM inspection:
   ```bash
   obsidian dev:screenshot path=screenshot.png
   obsidian dev:dom selector=".workspace-leaf" text
   ```
4. **Check console output** for warnings or unexpected logs:
   ```bash
   obsidian dev:console level=error
   ```

### Additional developer commands

Run JavaScript in the app context:

```bash
obsidian eval code="app.vault.getFiles().length"
```

Inspect CSS values:

```bash
obsidian dev:css selector=".workspace-leaf" prop=background-color
```

Toggle mobile emulation:

```bash
obsidian dev:mobile on
```

Run `obsidian help` to see additional developer commands including CDP and debugger controls.

## Technical writing

Before this skill produces or revises text covered by `technical-writer`, make sure that skill is loaded and follow it. Keep this skill's required procedure and output format authoritative.
