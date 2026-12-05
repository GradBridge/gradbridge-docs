# GradBridge documentation

Documentation for **GradBridge**, a platform that connects graduation projects with industry: students build projects under a doctor's supervision, publish them after the defense, and verified companies discover them, show interest, and post challenges.

> Some files still use the earlier working name **GradShark** (for example `gradshark-api`). It is the same project.

## Contents

| Folder | What is inside |
|---|---|
| [`requirements/`](requirements/) | [Use cases](requirements/use-cases.md): actors, use case diagrams, the full use case list, and detailed specifications |
| [`design/`](design/) | [Class diagram](design/class-diagram.md): overview and module diagrams, project lifecycle, class dictionary |
| [`api/`](api/) | [API contract](api/API_CONTRACT.md): all endpoints, request and response types, privacy rules |
| [`testing/`](testing/) | End-to-end test guide, release checklist, and the UI audit reports (responsive, accessibility, states, copy) |
| [`accessibility/`](accessibility/) | [Color contrast report](accessibility/contrast.md) (WCAG 2.1) |
| [`demo/`](demo/) | [Demo script](demo/DEMO_SCRIPT.md) (about 12 minutes) |
| [`diagrams/`](diagrams/) | PNG and SVG images of every diagram, and the Mermaid sources in `src/` |

The project proposal is prepared by the team leader and is not part of this repository.

## Related repositories

- `gradbridge-frontend`: React + TypeScript web app
- `gradbridge-backend`: NestJS + Prisma REST API
- `gradbridge-design`: wireframes, mockups and the visual style guide

## Notes for maintainers

- `api/API_CONTRACT.md` is copied from the backend. Copy it again after any backend change.
- Some files under `testing/` mention paths such as `docs/...` and `gradshark-api`; they refer to the frontend and backend repositories as laid out during development.
- `testing/RELEASE_CHECKLIST.md` lists `npm run check:size`, but that script does not exist yet in the frontend. Add `scripts/check-size.mjs` or remove the line.
