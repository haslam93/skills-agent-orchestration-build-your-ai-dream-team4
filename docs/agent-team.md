# Project Pulse custom agent team

The custom agents in `.github/agents/` form a coordinated team for building Mona's Project Pulse dashboard:

| Agent | Model | Responsibility |
| --- | --- | --- |
| **Orchestrator** | Claude Opus 4.7 | Coordinates the team, turns the plan into phases, assigns non-overlapping file scopes, manages dependencies, and verifies the integrated result. |
| **Planner** | Claude Opus 4.7 | Researches the repository and produces the implementation strategy, including file assignments, dependencies, edge cases, parallel work, and validation expectations. |
| **Designer** | Gemini 3.1 Pro | Defines the dashboard's information hierarchy, accessibility, responsive behavior, and polished visual treatment, including project cards, status badges, and priority indicators. |
| **Coder** | GPT-5.5 | Implements the static dashboard and runnable configuration with clear, testable code, then validates the completed changes. |

The Orchestrator leads the workflow without implementing the dashboard itself: it first asks the Planner for a practical plan, then delegates visual work to the Designer and implementation work to the Coder. Work can run in parallel only when file ownership does not overlap and no task depends on another task's output. This structure keeps Project Pulse cohesive while giving each specialist a clear responsibility.
