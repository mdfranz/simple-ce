---
name: ce-commit
description: "Create a clean local git commit with a conventional message. Use when implementation is complete and the user wants the work committed without opening a pull request."
---

# ce-commit

## Workflow

1. Inspect `git status` and confirm the intended scope.
2. Split changes only when there are clearly separate units of value.
3. Stage the intended files.
4. Write a conventional commit message based on intent, not file type.
5. Create the commit.

## Message guidance

- Prefer `fix:` when the change remedies broken or missing behavior.
- Use the narrowest useful scope.
- Keep the subject concise and value-oriented.

## Output

Report:

- commit title
- files or areas included
- anything intentionally left unstaged
