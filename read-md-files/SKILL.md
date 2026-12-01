---
name: read-md-files
description: Triggered when the user asks to read, analyze, parse, or extract information from .md or markdown files.
---

# Read Markdown Files Skill

## Context
Use this skill when you need to inspect the contents of a markdown file in the workspace. This is optimal for reading documentation, system architecture notes, or text logs.

## Step-by-Step Instructions
1. Locate the requested `.md` file in the workspace path.
2. Read the file completely from the beginning to the End of File (EOF) using the available file reading tools.
3. If the file is large, do not truncate your reading mid-way; handle paginated data chunks sequentially if required.
4. Extract the relevant code blocks, architectural rules, or instructions.
5. Apply the discovered guidance directly to the user's primary programming task.

## Constraints
- Do not attempt to modify or overwrite the target `.md` file unless specifically instructed to edit it.
- Ignore hidden metadata or frontmatter block variables unless they directly dictate code compilation or style guide settings.

