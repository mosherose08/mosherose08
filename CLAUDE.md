# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

`mosherose08/mosherose08` is a **GitHub profile repository**. GitHub renders the `README.md` from this repository directly on the [mosherose08 GitHub profile page](https://github.com/mosherose08). It has no application code, build system, or runtime dependencies.

## Repository Structure

```
mosherose08/
├── README.md       # GitHub profile page content (rendered publicly)
└── CLAUDE.md       # This file — AI assistant guidance
```

## Purpose

This repository exists solely to customize the GitHub profile page for the user `mosherose08`. Any content in `README.md` is rendered as the profile's landing page using standard GitHub Flavored Markdown (GFM).

## Development Conventions

### Editing README.md

- Use **GitHub Flavored Markdown** (GFM) — GitHub renders this directly.
- Keep content professional and concise; it is a public-facing profile.
- Prefer relative links for assets stored in this repo; use absolute URLs for external resources.
- Images and badges should have meaningful `alt` text.
- Avoid HTML unless GFM markdown cannot achieve the desired layout.

### Commits

- Keep commit messages short and descriptive (e.g., `Update README with new projects`).
- Make small, focused commits — one logical change per commit.
- There are no pre-commit hooks or CI pipelines in this repository.

### Branching

- The default branch is `main`.
- For AI-assisted changes, work on a feature branch and open a PR for review before merging to `main`.

## Key Constraints

- **No build step** — there is nothing to compile, test, or lint.
- **No package manager** — do not create `package.json`, `requirements.txt`, or similar files unless intentionally adding tooling.
- **Public repository** — all content is visible to the public. Do not commit secrets, tokens, or private information.

## What AI Assistants Should Do

- Focus changes on `README.md` content and structure.
- Validate that any Markdown renders correctly (no broken syntax).
- Check that image URLs and badge URLs are reachable before committing.
- Do not introduce application code, frameworks, or dependencies without explicit user instruction.
- Do not push to `main` directly — open a pull request for review.
