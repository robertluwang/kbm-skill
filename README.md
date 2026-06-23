# KBM Skill for OpenCode

This repository contains the `kbm` skill for OpenCode, enabling the agent to manage your local markdown-based knowledge base and interact with the `kbm` CLI tool.

## Overview

The `kbm` skill provides OpenCode with instructions and workflows to:
- Search through your knowledge base using non-interactive commands.
- Create new notes, assign tags, and manage your markdown files.
- Quickly capture thoughts, todos, and snippets into daily notes.
- Seamlessly install and execute the bundled `kbm` binary.

## Contents

- `SKILL.md`: The core instructions and system prompt additions that OpenCode uses when managing your knowledge base.
- `bin/kbm`: The pre-compiled executable for the `kbm` tool.

## Usage

Once installed as an OpenCode skill, you can ask OpenCode to:
- *"Capture a thought: remember to update the README."*
- *"Search my notes for 'project alpha'."*
- *"Create a new note called 'Meeting Notes' and tag it with 'work'."*

OpenCode will automatically recognize the intent and leverage the `kbm` skill to execute the correct commands.

## License

See the [LICENSE](LICENSE) file for details.
