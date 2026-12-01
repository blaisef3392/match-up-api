# Match Up API

Backend API for Match Up, an application for organizing games with customizable rules.

## Current status

This repository currently contains agent instructions and architecture/acceptance guidelines. Application source code, dependency manifests, runtime commands, automated tests, and CI/CD pipelines have not been implemented yet.

The backend framework, database, and ORM have not been selected. The architecture guide describes responsibilities without committing to those tools.

## Working locally

Open this repository in its own VS Code window. From its root:

```bash
code --new-window .
```

Read [AGENTS.md](AGENTS.md) before implementation. Local guidance is self-contained; a parent coordination repository or multi-root workspace is not required. Cross-application tasks may also be assigned by the Match Up coordinator, which supplies scope, acceptance criteria, and integration contracts.

Before bootstrapping, establish the remaining stack decisions. Once implemented, document prerequisites, dependency installation, environment configuration, startup commands, and verification commands here. No runnable setup or test commands are available yet.

## Architecture and agent workflows

- [Architecture validation](.agents/skills/architecture-validation/SKILL.md) checks responsibilities, dependency boundaries, and applicable SOLID principles.
- [Structure guidelines](.agents/skills/architecture-validation/references/structure.md) describe the proposed directory layout and module ownership. Create directories only when needed.
- [Sanity check](.agents/skills/sanity-check/SKILL.md) maps acceptance criteria to implementation and verification evidence. Delegated work preserves the coordinator's criteria; direct work establishes criteria from the request.

The proposed request flow is **routes → services → repositories → ORM or database driver → database**. Services own business rules and persistence contracts; repository implementations own storage access.

When implementing an endpoint, document its route, HTTP method, headers, request payload, response schema, and success/error status codes for frontend integration.

## Reference directory layout

This is a baseline reference copied from the [architecture structure guidelines](.agents/skills/architecture-validation/references/structure.md), not a listing of currently implemented files. Create directories only when needed.

```text
<application repository root>/
├── .github/
│   └── workflows/          # CI checks and deployment workflows
├── docker-compose.yml      # Local application and database containers
├── package.json            # Dependencies and scripts
├── tsconfig.json           # TypeScript compiler settings
└── src/
    ├── app.ts              # Register routes/middleware; inject repositories into services
    ├── routes/             # HTTP input/responses; call services for business operations
    ├── middlewares/        # Authentication, request logging, and error handling
    ├── services/           # Business logic; define required persistence contracts
    ├── persistence/        # Storage layer; implement services' persistence contracts
    │   ├── client.ts       # Initialize the ORM client and database connection/pool
    │   ├── models/         # ORM models or entity mappings
    │   ├── repositories/   # Implement service contracts using ORM queries
    │   ├── migrations/     # Versioned database schema changes
    │   └── seeds/          # Initial or development data
    ├── configurations/     # Read and validate environment configuration
    ├── types/              # Shared types; keep feature-specific types near their owners
    └── utils/              # Small reusable helpers without business rules
```

## Verification and CI/CD

This repository owns its verification scripts and future `.github/workflows/` pipelines. The coordinator's pipeline does not validate or deploy this application.

Run configured checks appropriate to each change and report passed, failed, or unavailable results. Missing services, access, browser tools, or test data block the affected verification. Do not treat automated tests as completed manual verification.

## Git ownership

This application has its own Git history, commits, and remote configuration. Run Git commands from this repository:

```bash
git status
```

Committing or pushing the coordination repository does not include changes here. Keep application code, local agent guidance, and CI/CD changes in this repository.
