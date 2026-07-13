# OctoAcme Project Management Docs

OctoAcme uses an outcome-driven, iterative approach to deliver product features and services. Work begins with a lightweight Project One-pager to capture the problem, goals, and measurable success metrics, and moves through planning into a prioritized backlog and release plan. The project lifecycle is simple and explicit: Initiation → Planning → Execution → Release → Retrospective. Each phase has clear artifacts and decision gates so stakeholders and the delivery team can align quickly.

Day-to-day execution relies on transparent workflows and small, reviewable changes. Teams manage work on a project board (Backlog → Ready → In Progress → In Review → QA → Done) and follow a disciplined PR process that links issues, includes acceptance criteria, runs CI and security scans, and requires approvals before merging. Sprint planning and backlog items use templates with acceptance criteria and estimates. Releases follow checklists that include staging smoke tests and documented rollback plans to reduce risk.

Roles and responsibilities are explicit to make ownership and handoffs clear: Product Managers define outcomes and prioritize the backlog, Project Managers coordinate delivery and risk, Developers implement and test, QA validates acceptance criteria, and Stakeholders provide inputs and approvals. Communication cadence includes daily standups, weekly delivery syncs, regular demos, and monthly stakeholder updates, with escalation paths defined for blockers and incidents.

Quality assurance is integrated across the lifecycle: unit and integration tests, security scanning in CI, smoke tests before release, and manual QA for acceptance where needed. Acceptance criteria and a shared Definition of Done are used to ensure work is releasable. Retrospectives capture learnings and convert them into tracked action items so the team can iterate on process and execution.

## Process documents
- [Project Management Overview](octoacme-project-management-overview.md) — concise intro to roles, principles, and lifecycle
- [Project Initiation Guide](octoacme-project-initiation.md) — one-pager template and decision gate for planning
- [Project Planning](octoacme-project-planning.md) — backlog, estimation, and release planning
- [Execution & Tracking](octoacme-execution-and-tracking.md) — team rhythm, workflows, QA, and reporting
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — release types, checklists, and rollback playbook
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — running retros, tracking action items
- [Risk Management & Communication](octoacme-risks-and-communication.md) — risk register, stakeholder comms, and escalation
- [Roles & Personas](octoacme-roles-and-personas.md) — definitions of typical roles and responsibilities

## How to use
Add new or updated process documents to this `docs/` folder and update this README when you add or change a doc so the index stays accurate. When proposing changes, create an issue using the process doc issue template (.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) and include the suggested text and rationale. During reviews, ensure acceptance criteria are captured and owners are assigned for any action items.

## Acceptance criteria
- [ ] README lists and links to all OctoAcme process documents
- [ ] README contains a brief overview of OctoAcme project management processes
- [ ] README improves discoverability and onboarding for contributors
