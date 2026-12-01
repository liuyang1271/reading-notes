# Assets

Local repository for essential paper figures and screenshots.

## Conventions

- Store figures as `assets/<topic>/<paper>/figure-<number>.<ext>`.
- Use lowercase English names for topic and paper directories.
- Keep only figures that are necessary for a note; link to the paper when an image is not essential.
- Do not add a per-paper README, a sidecar file for each image, or a global image inventory.
- Write the figure caption, source, figure number, and license directly below the image in the note that uses it.

## Example caption in a note

```md
<div align="center">
  <img width="720" alt="Short description" src="PATH_TO_FIGURE">
</div>

*Figure 1: One-sentence description. Source: [Paper](https://arxiv.org/abs/XXXX.XXXXX), Figure 1. License: CC BY 4.0.*
```

Replace `PATH_TO_FIGURE` with a path such as `../../assets/<topic>/<paper>/figure-1.png`.

## Copyright and attribution

- The repository's CC BY 4.0 license covers original text notes only. It does not cover third-party paper figures, charts, screenshots, or quoted material.
- Copyright in each third-party figure remains with the original authors or publisher.
- If copyright status is unclear, link to the paper instead of committing the image.
- If the source-paper license is non-permissive, verify reuse before public redistribution or replace the image with a paper link.
- Remove an image promptly if the rights holder requests it.
