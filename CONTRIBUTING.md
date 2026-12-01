# Contributing

This repository is a small-team reading-notes base. Keep the workflow simple and reviewable.

## Branch and PR model

- `main` is the curated branch: complete, reviewed, searchable notes only.
- `drafts` is optional. Use it when a draft needs to be visible before it is ready for `main`.
- Do not keep long-lived personal branches. Open a short-lived topic branch for each contribution:

```text
notes/<github-handle>/<topic>
```

- Team members with write access should use same-repository branches and PRs. Forks are for external contributors or permission isolation.
- One PR should contain one paper note or one focused topic update.
- Delete the topic branch after merge.

## Note rules

- One paper per Markdown file.
- Put notes under `notes/<topic>/<paper>.md`.
- Start from `templates/paper-note.md`.
- Use `status: draft | reviewed | curated` in the frontmatter.
- Add a checked reading-list item and one-paragraph summary in `notes/<topic>/README.md` when a note is added.
- Update the same topic index when a paper moves between queued and completed.
- Do not commit large PDFs or HTML dumps. Link to the paper or use Git LFS only when necessary.
- Add a paper figure to `assets/` only when it is essential; include source, figure number, and caption.

## Labels

- `paper`: paper-specific note.
- `summary`: overview or cross-paper synthesis.
- `question`: open question or discussion.
- `curated`: ready for the curated index.
