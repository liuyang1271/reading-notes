# Contributing

This repository is a small-team reading-notes base. Keep the workflow simple and reviewable.

## Metadata and ownership

- `maintainers`: topic-level maintainers. They own the topic index, review new notes, and make the final merge decision.
- `owners`: primary maintainers of a paper note. They are responsible for accuracy and follow-up updates.
- `affiliations`: schools, companies, or research institutions listed by the paper. This is not the note maintainer field.
- `venue`: publication venue when confirmed; use `arXiv preprint` or `TODO` when it cannot be confirmed.
- `year`: publication year when confirmed; do not guess.
- `reviewers`: optional; people who reviewed the note.
- `contributors`: optional; people who provided substantive content, examples, corrections, or figures.

Do not confuse `owners` with `affiliations`: `owners` maintain the note, while `affiliations` describe the paper's authors. Do not require empty `reviewers` or `contributors` arrays when those fields are unused.
Use broad institution names only; do not add Author / Affiliation tables.

There is exactly one topic README, such as `notes/agent-serving/README.md`. It is maintained by the topic maintainers. Do not create personal indexes such as `README-alice.md`.

## Branch and PR model

- `main` is the curated branch: complete, reviewed, searchable notes only.
- `drafts` is not enabled in this repository. Submit short-lived topic branches directly to `main`.
- Open one short-lived branch for each contribution:

```text
notes/<github-handle>/<topic>
```

- Team members with write access should use same-repository branches and PRs.
- Forks are for external contributors, permission isolation, or untrusted contributors.
- Do not maintain long-lived personal branches.
- One PR should contain one paper note or one focused topic update.
- Delete the topic branch after merge.
- Contributors may add a reading-list item in a PR. The topic maintainers are responsible for final wording and ordering.

## Note rules

- One paper per Markdown file.
- Put notes under `notes/<topic>/<paper>.md`.
- Start from `templates/paper-note.md`.
- Use `status: draft | reviewed | curated` in the frontmatter.
- Add a checked reading-list item and one-paragraph summary in `notes/<topic>/README.md` when a note is added.
- Update the same topic index when a paper moves between queued and completed.
- Do not commit large PDFs or HTML dumps. Link to the paper or use Git LFS only when necessary.

## Figures and attribution

- Store paper figures as `assets/<topic>/<paper>/figure-<number>.<ext>`.
- Add a paper figure only when it is essential to the note.
- Put a one-sentence caption directly below the image in the note.
- After the caption, include the source paper, figure number, and license.
- Do not maintain a global figure table or copy full original captions into `assets/README.md`.
- If the original caption matters, link to the paper's figure or keep only the necessary explanation in the note.
- The repository's CC BY 4.0 license does not cover third-party paper figures.
- If copyright status is unclear, link to the paper instead of committing the image.
- If the source-paper license is non-permissive, verify reuse before public redistribution.
- Remove an image promptly if the rights holder requests it.
- Do not add per-paper assets READMEs or one sidecar file per image.

## Labels

- `paper`: paper-specific note.
- `summary`: overview or cross-paper synthesis.
- `question`: open question or discussion.
- `curated`: ready for the curated index.
