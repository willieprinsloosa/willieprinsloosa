# CLAUDE.md

This file provides guidance for AI assistants (such as Claude Code) working in this repository.

## Repository Overview

**Repository**: `willieprinsloosa/willieprinsloosa`
**Type**: GitHub profile repository (the repo name matches the owner username)
**Purpose**: This is a special GitHub repository whose `README.md` content is displayed on the owner's GitHub profile page.

## Project Structure

```
.
├── CLAUDE.md          # AI assistant guidance (this file)
└── README.md          # GitHub profile content (displayed on profile page)
```

## Key Conventions

### GitHub Profile README

- The `README.md` in this repo is rendered on the GitHub profile at `github.com/willieprinsloosa`
- Keep the README well-formatted with valid GitHub-flavored Markdown
- Test any Markdown changes render correctly (especially tables, badges, and HTML elements)
- GitHub profile READMEs support a subset of HTML — avoid complex or unsupported tags

### Git Workflow

- Use clear, descriptive commit messages
- Work on feature branches prefixed with `claude/` when making AI-assisted changes
- Push changes with `git push -u origin <branch-name>`

## Development Notes

- No build system, dependencies, or CI/CD pipeline — this is a static Markdown repository
- No tests or linters configured
- Changes are purely content-based (Markdown and optional static assets like images)

## Common Tasks

| Task | How |
|------|-----|
| Update profile content | Edit `README.md` |
| Add images/assets | Place files in repo root or an `assets/` directory and reference from README |
| Preview changes | Use any Markdown previewer or push to a branch and view on GitHub |
