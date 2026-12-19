# reading-notes

Public paper-reading notes for a small research group.

## Reading Notes

- [Agent Workflow Scheduling Reading List: From ReAct to Runtime Execution Graphs](notes/agent-workflow-scheduling/README.md)
- [Agent RSI Reading List: From Harness^2 to Adversarial Co-Evolution](notes/agent-rsi/README.md)

Each linked page is a topic index and reading list. It tracks which papers have detailed notes, gives a short summary of each paper, and links to the individual Markdown files.

## Repository Layout

```text
reading-notes/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .github/
│   └── pull_request_template.md
├── templates/
│   └── paper-note.md
├── notes/
│   ├── agent-workflow-scheduling/
│   │   ├── README.md       # topic index + reading list
│   │   ├── react.md
│   │   ├── llmcompiler.md
│   │   ├── autellix.md
│   │   ├── thunderagent.md
│   │   ├── nalar.md
│   │   ├── paste.md
│   │   └── mars.md
│   └── agent-rsi/
│       ├── README.md       # topic index + reading list
│       ├── harness2.md
│       └── haste.md
└── assets/
    ├── README.md           # global image rules only
    ├── agent-workflow-scheduling/
    │   ├── react/figure-1.svg
    │   ├── llmcompiler/figure-1.png
    │   ├── llmcompiler/figure-2.png
    │   ├── autellix/figure-2.png
    │   ├── nalar/figure-1.png
    │   ├── thunderagent/figure-3.png
    │   └── paste/figure-7.svg
    └── agent-rsi/
        ├── harness2/figure-3.png
        └── haste/figure-2.png
```

## Writing Conventions

- One paper per Markdown file under `notes/<topic>/`.
- Start from `templates/paper-note.md`.
- Each paper starts with a background-and-contribution paragraph; use bullets only for multiple important mechanisms.
- Use frontmatter with `status`, `topic`, `paper`, `owners`, `affiliations`, `venue`, `year`, and `updated`.
- `affiliations` records institutions listed by the paper; `owners` records the note maintainers. Do not mix them.
- `reviewers` and `contributors` are optional; omit them when empty.
- Use a confirmed publication venue and year when available; otherwise use `arXiv preprint` or `TODO`.
- Topic indexes use `maintainers`; their metadata semantics are defined in [CONTRIBUTING.md](CONTRIBUTING.md).
- When a note is added, add a checked item and a one-paragraph summary to the topic reading list.
- Use the paper's original figure when a figure is essential. Do not substitute a hand-redrawn approximation; if the source license prevents redistribution, link to the paper figure instead. Keep the caption, source, figure number, and license in the note, not in `assets/README.md`.
- One PR should add or update one paper note or one focused topic.

## License

Original text notes in this repository are licensed under [CC BY 4.0](LICENSE). Third-party paper figures, charts, screenshots, and quoted material are not covered by that license; copyright remains with the original authors or publisher. Some source papers use non-permissive arXiv licenses, so figure reuse must be checked independently. See [assets/README.md](assets/README.md) for attribution, source licenses, and removal rules.
