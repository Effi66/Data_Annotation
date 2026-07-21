# Multimodal Annotation Platform Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bootstrap the GitHub repository with OpenSpec structure, project documentation, and the first commit-ready scaffolding for the multimodal annotation platform.

**Architecture:** This phase creates the repository skeleton only. The OpenSpec directory becomes the source of truth for the project vision and future change proposals, while the root files establish a clean GitHub-ready baseline with ignore rules, environment examples, and a minimal README. No application code is introduced yet; the work is intentionally small and reviewable so subsequent feature work can be staged in independent commits.

**Tech Stack:** Markdown, Git, OpenSpec CLI conventions, GitHub repository hygiene.

---

### Task 1: Create the OpenSpec project skeleton

**Files:**
- Create: `openspec/project.md`
- Create: `openspec/changes/.gitkeep`
- Create: `openspec/specs/.gitkeep`

- [ ] **Step 1: Write the project context**

```markdown
# Project Context

This repository hosts a multimodal data annotation platform for image, text-image, video, audio-video, search-grounded QA, education QA, user-profile memory QA, bbox-region QA, and keyframe QA datasets.

The first release focuses on a local single-user web application with OpenSpec-managed capability definitions, task-specific change proposals, JSON-based annotations, validation, and export.

The project will be developed in incremental GitHub commits. OpenSpec files are the source of truth for capability changes and implementation tasks.
```

- [ ] **Step 2: Verify the files exist**

Run: `Get-ChildItem -Force openspec -Recurse`
Expected: `project.md`, `changes/.gitkeep`, and `specs/.gitkeep` are present.

- [ ] **Step 3: Commit**

```bash
git add openspec/project.md openspec/changes/.gitkeep openspec/specs/.gitkeep
git commit -m "chore: initialize openspec project skeleton"
```

### Task 2: Add repository baseline files

**Files:**
- Create: `README.md`
- Create: `.gitignore`
- Create: `.env.example`
- Create: `.github/workflows/ci.yml`
- Create: `docs/README.md`

- [ ] **Step 1: Write the baseline repository files**

```markdown
# README.md

# DataAnnotation

OpenSpec-driven multimodal annotation platform for image, text-image, video, audio-video, search-grounded QA, education QA, user-profile memory QA, bbox-region QA, and keyframe QA datasets.

## What this repository contains

- OpenSpec project definitions
- Future frontend and backend application code
- Annotation schemas and validation rules
- Sample datasets and export tooling

## Current status

Bootstrap phase only. The repository currently contains design and planning artifacts, and implementation will be added in staged commits.
```

```gitignore
# .gitignore
node_modules/
.env
.venv/
venv/
__pycache__/
*.pyc
*.sqlite3
*.db
uploads/
exports/
data/projects/*/uploads/
data/projects/*/exports/
frontend/dist/
backend/.pytest_cache/
```

```dotenv
# .env.example
APP_NAME=DataAnnotation
APP_ENV=development
DATA_DIR=./data
DATABASE_URL=sqlite:///./data/app.db
```

```yaml
# .github/workflows/ci.yml
name: ci

on:
  push:
    branches: ["main"]
  pull_request:

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: "20"
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - name: Validate OpenSpec
        run: npx @openspec/cli validate --strict
```

```markdown
# docs/README.md

This directory contains project documentation, task templates, validation references, and implementation notes for the multimodal annotation platform.
```

- [ ] **Step 2: Verify the files exist**

Run: `Get-ChildItem -Force README.md,.gitignore,.env.example,.github\workflows,docs`
Expected: all baseline files are present and readable.

- [ ] **Step 3: Commit**

```bash
git add README.md .gitignore .env.example .github/workflows/ci.yml docs/README.md
git commit -m "chore: add repository baseline files"
```

### Task 3: Record the bootstrap plan in git

**Files:**
- Create: `docs/superpowers/plans/2026-07-21-bootstrap-openspec-and-repo.md`

- [ ] **Step 1: Save the plan document**

```bash
git add docs/superpowers/plans/2026-07-21-bootstrap-openspec-and-repo.md
git commit -m "docs: add bootstrap implementation plan"
```

- [ ] **Step 2: Check coverage**

Run: `rg -n "OpenSpec|README|gitignore|workflow|project skeleton" docs/superpowers/plans/2026-07-21-bootstrap-openspec-and-repo.md`
Expected: the bootstrap phase files and validation steps are all mentioned.

---

## Self-Review

- Spec coverage: bootstrap phase only, no application logic yet.
- Placeholder scan: no TBD/TODO placeholders.
- Type consistency: file names and commit messages match the intended repository structure.
