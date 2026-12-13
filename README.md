# prompts

Version-controlled AI prompts. Git is the version history.

Different agent tools use different formats and variable syntax, so prompts live in two places:

- **`prompts/`** is the tool-neutral source of truth. It holds Markdown with YAML frontmatter and `{{snake_case}}` variables.
- **`typingmind/`** holds ready-to-paste versions for [TypingMind](https://www.typingmind.com/). More tool folders can come later.

## Layout

```
prompts/<category>/<slug>.md    # source of truth
typingmind/
  README.md                     # how to use these in TypingMind
  prompts/<slug>.txt            # paste-ready prompt text
  import/userPrompts.json       # experimental import file (untested)
```

## Conventions

- File names are lowercase and hyphenated, e.g. `learning/explain-simply.md`.
- Variables use `{{snake_case}}`. That's the syntax TypingMind, Langfuse, Dotprompt and promptfoo all share.
- Frontmatter fields are `title`, `description`, `tags`, `variables` (name, description, optional default) and `targets`.
- TypingMind can't store variable defaults, so any defaults live only in the neutral frontmatter.
- Keep each tool's copy in sync with `prompts/` by hand for now. A script can generate them once a second tool shows up.

---
Ghost written by Lair 8 for Camilo.
