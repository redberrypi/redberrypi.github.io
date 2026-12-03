# Commit guidelines

- Create a commit only when the user asks for one. Keep each commit focused on a single change and stage only the files that belong to it.
- Write commit messages in English. Use an imperative subject of 72 characters or fewer, with no trailing period. For example, `Add Hugo deployment workflow for GitHub Pages`.
- Add a body when the reason for the change or its impact needs context. Leave a blank line after the subject.
- Before committing, review `git diff --cached` and run `git diff --cached --check`. Run a Hugo build for changes that affect site output. Report any failed or skipped checks.
- Keep local build artifacts, credentials, and unrelated changes out of commits. For routine Hugo changes, stage the source files and leave generated files under `public/` out of the commit.
