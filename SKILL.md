---
name: kbm
description: Use ONLY when the user asks to manage notes, search the knowledge base, capture thoughts, or interact with markdown notes via kbm or other similar vibe code tools.
---

# KBM Knowledge Management Skill

This skill provides instructions for managing the user's local knowledge base using the `kbm` tool.

## Executable & Deployment
A pre-compiled `kbm` binary is bundled with this skill in the `bin/kbm` folder alongside this `SKILL.md` file.

If `kbm` is not available in the user's system `$PATH` (e.g. running `which kbm` fails), your FIRST step must be to deploy it. Find the absolute path to this skill directory, then create a symlink to `/usr/local/bin/kbm` (using `sudo` if necessary).

For example, if this skill is at `~/.config/opencode/skills/kbm/SKILL.md`:
```bash
sudo ln -sf ~/.config/opencode/skills/kbm/bin/kbm /usr/local/bin/kbm
```
After ensuring it is installed, simply use the `kbm` command for all operations.

## Common Workflows & Commands

### 1. Searching Notes
Use `grep` for non-interactive text search across all notes in the knowledge base.
```bash
kbm grep "search query"
```
*Note: AVOID using the interactive `kbm search` command in opencode.*

### 2. Creating & Listing Notes
List all notes currently managed:
```bash
kbm ls
```

Create a new note (optionally with tags):
```bash
kbm new "Note Title" --tag "work" --tag "urgent"
```

### 3. Quick Capture
To quickly append a thought, todo, or note to today's daily note, use the `capture` command:
```bash
kbm capture "Remember to email the team about the launch"
```

### 4. AI-Assisted Commands
`kbm` offers several AI-assisted tools for notes. However, since opencode itself has powerful LLM capabilities and full access to the codebase and files via its own tools (`read`, `write`, `edit`), **prefer using opencode's native reasoning for note analysis, extraction, and summarization.** 

Only use `kbm`'s AI features if the user specifically requests to use them or if you need to test the `kbm` tool itself:
- **Auto-tagging:** `kbm autotag <path/to/note.md>`
- **Entity Extraction (todos, links, people):** `kbm extract <path/to/note.md>`
- **Summarization by tag:** `kbm summarize --tag <tag_name>`
- **Ingesting raw files:** `kbm ingest <path/to/file>`
- **Link Suggestions:** `kbm link-suggest <path/to/note.md>`

*Note: AVOID the `kbm chat` command as it is interactive.*

## Important Guidelines
- Always use the non-interactive equivalents for tools since opencode operates in an automated environment.
- Pass required arguments in quotes to avoid shell interpretation issues.
- `kbm` manages plain markdown files with YAML frontmatter. If you need to manipulate these files manually, you can use opencode's `read`, `write`, and `edit` tools on the `.md` files directly.
