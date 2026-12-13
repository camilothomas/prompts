# TypingMind prompts

Paste-ready versions of the prompts in `../prompts/`.

## Adding one to your Prompt Library

1. In TypingMind, open **Prompt Library**, then **Add Prompt**.
2. Copy the title, description and tags from the matching file in `../prompts/` (its frontmatter).
3. Paste the contents of `prompts/<slug>.txt` into the prompt field.
4. In a chat, type `/` to find the prompt. The first `{{variable}}` is selected when it's inserted, and **Tab** jumps to the next one.

## Variable syntax

- `{{variable_name}}` is filled in by you when you use the prompt. Names can contain spaces, but can't span lines or contain `}`.
- `{local_date}` and `{local_time}` (single braces) are filled in automatically, but only in system instructions (AI Agents), not in library prompts.
- There are no default values or dropdowns, so the defaults in the neutral frontmatter are only for reference.

## Importing (experimental)

TypingMind has no prompts-only import. Prompts move through the app-wide **Settings → App Data & Storage → Export / Import**, whose file contains `data.json`.

`import/userPrompts.json` follows the shape that TypingMind's public build appears to use (`data.userPrompts`). That shape isn't documented and hasn't been tested yet. Before trusting it, export your own prompts and compare the files, and back up your data before importing anything.
