# Project Pulse Implementation Plan

## Summary

Mona's Project Pulse will be a static, responsive dashboard backed by local JSON. The Orchestrator coordinates contracts, sequencing, handoffs, and final integration. The Designer owns UI/UX, accessibility, responsive design, and `app/styles.css`. The Coder owns implementation and validation of `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.

## Ordered Phases

1. **Phase 0 — Lock contracts and ownership**
   - Orchestrator confirms the data schema, CSS hooks, launch behavior, file boundaries, and acceptance criteria.
   - Lock ownership before implementation so Designer and Coder changes do not overlap.
2. **Phase 1a — Create project data**
   - Coder creates strict JSON in `app/project-data.json`.
   - The top level must contain `projects`; every project must include `name`, `owner`, `status`, `recentActivity`, and `priority`.
3. **Phase 1b — Create the CSS system**
   - Designer creates `app/styles.css`, including layout, reusable card/status styles, responsive breakpoints, accessibility states, and fallback styling.
4. **Phase 2 — Build the dashboard**
   - Coder creates semantic `app/index.html`, references the CSS and data files, loads the JSON, and renders accessible project cards with every required field.
5. **Phase 3 — Configure local launch**
   - Coder creates `.vscode/launch.json` with a configuration named `Run Project Pulse Dashboard`, cwd `${workspaceFolder}/app`, and behavior that opens `index.html`.
6. **Phase 4 — Validate integration**
   - Orchestrator performs final validation across data, markup, styling, launch behavior, responsiveness, accessibility, and failure states.

## File Assignments

| Path | Owner | Expected work |
|---|---|---|
| `app/index.html` | Coder | Create semantic dashboard markup, load project data, render cards, and handle loading, empty, and error states. |
| `app/styles.css` | Designer | Define the visual system, `.dashboard` and `.project-card` hooks, responsive layout, accessible states, and fallbacks. |
| `app/project-data.json` | Coder | Add strict JSON with a top-level `projects` array and all required project fields. |
| `.vscode/launch.json` | Coder | Serve the app directory and open `index.html` using the required launch name and cwd. |

## Designer Responsibilities

- Establish information hierarchy, spacing, typography, status and priority treatments, and card composition.
- Ensure responsive behavior for narrow and wide viewports.
- Provide non-color cues, visible keyboard focus, sufficient contrast, readable long-text handling, border radius, and restrained shadows.
- Keep CSS selectors aligned with the locked `.dashboard`, `.project-card`, status, and priority hooks.

## Coder Responsibilities

- Produce valid, strict JSON and preserve the five required fields for every project.
- Build semantic, accessible HTML that fetches `project-data.json`, renders all project fields, and exposes useful loading, empty, and error feedback.
- Use the Designer's locked CSS hooks without redefining the visual contract.
- Create and test the required VS Code launch configuration.
- Validate parsing, DOM output, runtime behavior, keyboard usability, and integration before handoff.

## Dependencies

- Phase 0 must complete before any implementation.
- The data schema and CSS hooks must be locked before HTML integration.
- HTML and launch files must exist before runtime validation.
- All four assigned files must exist before final validation.
- Any contract change requires Designer, Coder, and Orchestrator to re-sync before dependent work continues.

These dependencies protect ownership boundaries and prevent avoidable rework.

## Parallel and Sequential Work

- After Phase 0, JSON data and CSS may run in parallel because their file scopes do not overlap.
- After schema and CSS-hook prerequisites are complete, HTML and launch configuration technically may run in parallel; they may instead be sequential because one Coder owns both.
- Contract locking and final integration validation remain sequential coordination points.

## Edge Cases

- Empty `projects` arrays should show a clear empty state.
- Fetch or JSON failures should show a visible, actionable error without breaking the page.
- Optional fields may be absent; rendering must preserve the five required fields.
- Long names, owners, and activity text must wrap without damaging the layout.
- Unknown status or priority values need neutral fallback labels and styling.
- Status and priority must use text or icons as non-color cues.
- Direct `file://` access may block `fetch`; the supported path is the local server launch.
- A port conflict should be reported clearly or resolved by changing the configured port.
- Launching must open `index.html`, not regress to a directory listing.
- Invalid JSON must fail visibly and must be caught during validation.
- Class-name drift between HTML and CSS must be checked against locked hooks.

## Validation Expectations

- Confirm all four assigned files exist at their exact paths.
- Parse `app/project-data.json` as strict JSON and verify top-level `projects`, project objects, and every required field.
- Confirm the HTML visibly identifies **Project Pulse** and renders `name`, `owner`, `status`, `recentActivity`, and `priority` for every project.
- Confirm `app/index.html` references `app/styles.css` and loads `app/project-data.json`.
- Confirm `.dashboard` and `.project-card` are consistently present in HTML/CSS.
- Inspect responsive layout, border radius, shadows, focus visibility, contrast, text wrapping, and non-color cues.
- Confirm `Run Project Pulse Dashboard` serves `${workspaceFolder}/app` and opens `index.html`.
- Exercise runtime loading, populated, empty, and error states, plus responsive viewport and keyboard checks.

## Open Questions and Recommended Defaults

- **Project count:** use 4–6 representative projects.
- **Data loading:** use `fetch('project-data.json')`.
- **Local port:** use port `5500` unless repository conventions specify another port.
- **Optional content:** allow an optional summary while preserving `name`, `owner`, `status`, `recentActivity`, and `priority` as required fields.
