# reading-notes

Public paper-reading notes for a small research group.

## Main Note

- [Agent Serving Reading List: From ReAct to Runtime Execution Graphs](notes/agent-serving/README.md)

The linked page is the topic index and reading list. It tracks which papers have detailed notes, gives a short summary of each paper, and links to the individual Markdown files.

## Repository Layout

```text
reading-notes/
├── README.md
├── CONTRIBUTING.md
├── templates/
│   └── paper-note.md
├── notes/
│   └── agent-serving/
│       ├── README.md       # topic index + reading list
│       ├── react.md
│       ├── llmcompiler.md
│       └── thunderagent.md
└── assets/                 # original paper figures and screenshots
```

## Writing Conventions

- One paper per Markdown file under `notes/<topic>/`.
- Start from `templates/paper-note.md`.
- Each paper starts with a background-and-contribution paragraph; use bullets only for multiple important mechanisms.
- Use frontmatter with `status`, `topic`, `paper`, `owner`, and `updated`.
- When a note is added, add a checked item and a one-paragraph summary to the topic reading list.
- Include original paper figures only when essential; keep the source and caption in `assets/`.
- One PR should add or update one paper note or one focused topic.
