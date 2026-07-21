# Multimodal Annotation Platform Design

## Purpose

Build a GitHub-hosted, OpenSpec-driven multimodal data annotation platform for image, text-image, video, audio-video, search-grounded QA, education QA, user-profile memory QA, bbox-region QA, and keyframe QA datasets.

The first release should make all required task types annotatable by humans, validateable by rules, and exportable in supplier-ready formats. AI-assisted pre-annotation should be designed as an extension point, not as a blocker for the first usable version.

## Goals

- Use OpenSpec as the source of truth for capability specifications, change proposals, and implementation task lists.
- Provide a local web application that can later evolve into a team annotation platform.
- Cover all task types shown in the source requirement table.
- Support asset upload, annotation editing, quality review, and JSON-based export.
- Keep data formats consistent across task types through a shared annotation envelope and task-specific extensions.
- Prepare the project for GitHub publishing with documentation, CI, and clean repository hygiene.

## Non-Goals For The First Release

- Multi-user permissions, workforce assignment, and role-based access control.
- Cloud object storage integration.
- Fully automated annotation replacing human review.
- Large-scale production deployment.
- Payment, billing, or external vendor management.

## Repository Layout

```text
custom_need/
  openspec/
    project.md
    specs/
    changes/
  frontend/
    src/
  backend/
    app/
  docs/
    task-specs/
    json-schema/
  samples/
  data/
    projects/
    uploads/
    exports/
  scripts/
  .github/
    workflows/
  README.md
  .gitignore
  .env.example
  docker-compose.yml
```

`data/` is for local runtime files and should be ignored by git. `samples/` contains small demo assets and JSON examples that can be committed.

## OpenSpec Workflow

Development should follow this sequence:

```text
1. Initialize OpenSpec in the repository.
2. Define project context in openspec/project.md.
3. Create a change proposal for each capability or coherent feature group.
4. Define capability deltas under openspec/changes/<change-id>/specs/.
5. Write implementation tasks in openspec/changes/<change-id>/tasks.md.
6. Run strict OpenSpec validation.
7. Implement the approved tasks.
8. Run tests and build checks.
9. Commit and push to GitHub.
```

Initial OpenSpec changes:

| Change ID | Purpose |
| --- | --- |
| `bootstrap-platform` | Initialize repository structure, OpenSpec, README, CI, and basic developer scripts. |
| `define-annotation-data-model` | Define the common JSON envelope, task type enum, asset references, quality state, and export formats. |
| `implement-core-annotation-workbench` | Implement project management, asset management, annotation workbench shell, validation panel, and export flow. |

Later task-specific changes:

| Change ID | Purpose |
| --- | --- |
| `add-multi-image-qa` | Multi-image multi-turn QA with image relations and cross-image references. |
| `add-education-image-qa` | Education/AI-teacher image-text explanation dialogs. |
| `add-rag-image-qa` | Search-grounded image QA with sources and citations. |
| `add-video-segment-qa` | Full-video QA with time segments and event reasoning. |
| `add-profile-memory-qa` | User profile and memory interaction data. |
| `add-interleaved-text-image` | Text-image interleaved and mixed-layout understanding data. |
| `add-audio-video-qa` | Audio-video multi-turn QA with transcript and timestamp alignment. |
| `add-single-image-bbox-qa` | Single-image multi-turn QA with bbox and region grounding. |
| `add-keyframe-video-qa` | Video keyframe structured QA with frame timestamps and frame relations. |
| `add-quality-review` | Automated validation, human review states, scoring, and issue tracking. |
| `add-exporters` | Supplier-ready export packages for JSON, JPG, MP4, and WAV combinations. |

## Architecture

Use a frontend-backend split:

| Layer | Recommended Technology | Responsibility |
| --- | --- | --- |
| Frontend | React, TypeScript, Vite | Annotation UI, media viewers, form editing, validation display. |
| UI Styling | Tailwind CSS or a restrained component system | Dense workbench layout, controls, tables, dialogs, review panels. |
| Image Canvas | Konva.js or Canvas | Bbox drawing, region selection, image overlays. |
| Video | HTML5 video plus custom timeline | Time segment selection, keyframe navigation, video QA grounding. |
| Audio | wavesurfer.js | Audio waveform display, timestamp alignment, ASR review. |
| Backend | Python FastAPI | API, project metadata, file upload, validation, export, persistence. |
| Database | SQLite first, PostgreSQL later | Project, sample, asset, annotation, and review metadata. |
| Schema | Pydantic and JSON Schema | Runtime validation and exported dataset validation. |
| Storage | Local filesystem | Uploaded assets, annotation JSON, export packages. |

## Main Modules

### Project Management

The user can create a project, select task types, manage batches, and view annotation status. A project contains samples, assets, task configuration, validation rules, and export settings.

### Asset Management

The user can import:

- Images.
- Videos.
- Audio files.
- Source documents or source URLs.
- User profile JSON files.

Assets receive stable IDs and file paths. Annotation records reference assets by ID rather than by free-form filename.

### Annotation Workbench

Use a three-panel layout:

```text
Left: sample list, batch filters, task status
Center: media viewer and annotation canvas/timeline
Right: task-specific forms, QA turns, relations, evidence, quality panel
```

The workbench shell stays consistent, while the center viewer and right-side form change by task type.

### Quality Review

Quality review includes automated validation and human review. Automated validation catches format and consistency errors. Human review records quality status, score, issues, and reviewer notes.

### Export

Exports generate supplier-ready packages:

- `json + jpg`.
- `mp4 + json`.
- `mp4 + wav + json`.
- `json` only for profile-memory tasks.

Exports must include only samples that pass required validation unless the user explicitly exports a draft batch.

## Supported Task Templates

| Task Type | Assets | Key Annotation Fields | Export |
| --- | --- | --- | --- |
| Multi-image multi-turn QA | 2-8 related images | Image relations, at least 5 QA turns, referenced image IDs, cross-turn references. | `json + jpg` |
| Education image-text QA | Education images, textbook pages, charts, formulas, diagrams | Subject, grade, knowledge points, explanation steps, multi-turn teaching dialog. | `json + jpg` |
| Search-grounded image QA | Images plus documents or web sources | Question, trusted sources, cited evidence, answer, source-answer alignment. | `json + jpg` |
| Full-video QA | MP4 video | Time segments, event descriptions, temporal reasoning, cause/effect QA. | `mp4 + json` |
| Profile-memory QA | User profile JSON and dialogs | User attributes, preferences, memory facts, personalized responses, grounding fields. | `json` |
| Interleaved text-image QA | Multiple images and text passages | Image positions, text blocks, image-text alignment, mixed-context QA. | `json + jpg` |
| Audio-video QA | MP4 video and WAV audio | Transcript, ASR timestamps, video-time grounding, audio-video multi-turn QA. | `mp4 + wav + json` |
| Single-image bbox QA | One image | Bboxes, region descriptions, bbox-grounded QA, OCR/position/spatial relations. | `json + jpg` |
| Keyframe video QA | Video or extracted keyframes | Keyframes, timestamps, frame relations, structured QA, time grounding. | `json + jpg` or `mp4 + json` |

## Common Data Model

Use one shared JSON envelope:

```json
{
  "sample_id": "sample_000001",
  "task_type": "multi_image_multi_turn_qa",
  "assets": {
    "images": [],
    "videos": [],
    "audios": [],
    "documents": [],
    "sources": []
  },
  "annotations": {
    "qa_turns": [],
    "relations": [],
    "bboxes": [],
    "time_segments": [],
    "transcripts": [],
    "evidence": [],
    "user_profile": {}
  },
  "quality": {
    "status": "pending",
    "score": null,
    "issues": [],
    "reviewer": null
  }
}
```

Each task template defines required fields, allowed relation types, minimum QA turn count, and task-specific validation rules.

## Validation Rules

Common validation:

- Referenced asset IDs must exist.
- Required fields must be present.
- JSON must match the schema.
- QA turns must have non-empty questions and answers.
- References to images, bboxes, time segments, evidence, or profile facts must resolve.
- Export packages must include all referenced files.

Task-specific validation:

| Task Type | Validation |
| --- | --- |
| Multi-image QA | 2-8 images, at least 5 turns, image relations present, cross-image references resolve. |
| Education QA | Explanation steps are present, answer and teaching dialog are linked to the educational image content. |
| Search-grounded QA | Answer cites trusted sources, cited evidence exists, source-answer alignment is explicit. |
| Full-video QA | Time segments are inside video duration, answers cite relevant segments. |
| Profile-memory QA | Profile fields are structured, personalized answers cite profile or memory fields. |
| Interleaved text-image QA | Image-text correspondence is annotated and used by QA. |
| Audio-video QA | Transcript timestamps resolve, QA references video or audio segments. |
| Single-image bbox QA | Bbox coordinates are inside image bounds, region-grounded answers reference bbox IDs. |
| Keyframe video QA | Keyframes have timestamps, frame relations are annotated. |

## Quality States

Samples move through these states:

```text
draft -> ready_for_review -> approved
draft -> ready_for_review -> rejected -> draft
```

Optional states for later versions:

```text
exported
archived
needs_rework
```

## GitHub And CI

The repository should be pushed to GitHub after the initial OpenSpec and project skeleton are created.

CI should run:

```text
npx @openspec/cli validate --strict
frontend build and lint
backend tests
schema validation tests
```

Recommended committed files:

- Source code.
- OpenSpec files.
- Documentation.
- JSON schemas.
- Small sample data.
- CI configuration.

Recommended ignored files:

- `node_modules/`.
- Python virtual environments.
- `.env`.
- Runtime uploads.
- Large raw media.
- Export packages.
- Local SQLite database files.

## Implementation Phases

### Phase 0: Bootstrap

- Initialize OpenSpec.
- Create repository skeleton.
- Add README, `.gitignore`, `.env.example`, and CI.
- Add developer startup scripts.

### Phase 1: Data Model

- Define task types.
- Define common JSON envelope.
- Define asset, QA, bbox, time segment, evidence, transcript, relation, and quality schemas.
- Add schema validation tests.

### Phase 2: Core Workbench

- Implement project and sample metadata.
- Implement asset upload and asset browsing.
- Implement annotation shell layout.
- Implement draft save/load.
- Implement validation panel.
- Implement JSON export.

### Phase 3: Image Tasks

- Multi-image multi-turn QA.
- Single-image bbox QA.
- Interleaved text-image QA.
- Education image-text QA.

### Phase 4: Video And Audio Tasks

- Full-video segment QA.
- Audio-video QA with transcript alignment.
- Keyframe video QA.

### Phase 5: Grounding, Profile, Review, Export Hardening

- Search-grounded image QA.
- Profile-memory QA.
- Review workflow.
- Batch export.
- Sample datasets and documentation.

## AI Assistance Extension Points

First release should expose hooks or service boundaries for:

- Image caption draft generation.
- Multi-turn QA draft generation.
- Bbox pre-detection.
- Video keyframe extraction.
- ASR transcript import or generation.
- Source summarization and citation checking.
- Annotation consistency review.

These should remain optional. Human annotation and validation must work without AI services configured.

## Risks And Mitigations

| Risk | Mitigation |
| --- | --- |
| Scope is broad across many task types. | Build common schema and workbench first, then add task templates incrementally. |
| Media files can be large. | Ignore runtime media in git, keep only small samples, store local uploads under `data/`. |
| JSON formats diverge between tasks. | Enforce a shared envelope and task-specific schemas. |
| Video/audio annotation can become complex. | Start with simple time segment editing before adding advanced waveform or timeline tools. |
| AI assistance may slow first release. | Treat AI as an optional second-phase service boundary. |

## Acceptance Criteria

- OpenSpec validates in strict mode.
- Repository can be pushed to GitHub without committing local runtime data.
- A user can create a project and choose a task type.
- A user can import or reference required assets.
- A user can create, edit, validate, and save annotations for every listed task type.
- A user can export approved samples in the required file combinations.
- Validation catches missing assets, malformed references, invalid bbox coordinates, invalid time segments, and insufficient QA turns.
- Documentation explains setup, task templates, annotation flow, validation, and export.

## Open Questions

- The first GitHub repository can be public or private. Private is recommended while sample media and business requirements are still being refined.
- The first version can run as local single-user software. Team collaboration should be a later OpenSpec change unless immediate multi-user operation is required.
- AI service provider and model choice can be deferred until the manual workflow is stable.
