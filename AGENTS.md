# API repository guidance

This repository supports direct work in its own VS Code window and assignments from a cross-application coordinator. Resolve application paths from this repository's Git root. No parent workspace file or sibling checkout is required for local implementation guidance.

## Implementation

- Before structural changes or architecture review, read [Architecture validation](.agents/skills/architecture-validation/SKILL.md) and its linked structure guidelines.
- Before implementation and at final review, apply [Sanity check](.agents/skills/sanity-check/SKILL.md). For delegated work, adopt the supplied criteria and report gaps to the lead; for direct work, establish the checklist from the user's request. Reconcile assigned criteria with implementation and verification evidence before handoff.
- Keep changes within the assigned repository. For delegated work, return cross-repository needs to the coordinator; for direct work, report the required contract or integration handoff to the user.
- Bootstrap only when implementation is requested and the needed stack decisions are established. Do not create another application directory inside this root.

The backend stack is not yet established. Use explicit task decisions or existing configuration; ask for missing stack decisions before bootstrapping. The structure reference is a responsibility guide, not a choice of framework or ORM.

When backend behavior changes, report the API contract: routes, methods, headers, request payloads, response schemas, and success/error status codes.

## Verification and delivery

- Read configured scripts and project documentation before running startup, type-check, lint, build, or test commands. Run checks appropriate to the change and report passed, failed, or unavailable status accurately.
- Keep this application's CI/CD workflows in its own `.github/workflows/` and use repository-owned scripts. Skills guide implementation; executable scripts and workflows enforce checks. Do not assume the coordinator's pipeline validates this application.
- Report modified files, behavior changes, acceptance coverage, checks, and blockers. Supply startup and test-data requirements for integration or manual QA without exposing credentials.
- Missing services, browser tools, access, or test data block affected verification. Automated tests do not count as completed manual scenarios.
- Run Git commands from this repository. Its commits and pushes are independent of any coordinator or other application repository.
