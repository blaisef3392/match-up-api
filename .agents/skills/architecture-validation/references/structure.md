# API structure guidelines

Apply these guidelines within this application repository. Resolve paths from its Git root and read its `AGENTS.md` before changing code. These instructions are self-contained and do not require a coordination workspace or sibling repository.

## Directory tree

Use this tree to assign responsibilities. Create folders only when needed; it does not require scaffolding empty directories or selecting an ORM.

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

`persistence/` is the database layer previously described as `databases/`; these are alternative names for the same responsibility, not two required layers.

## Runtime flow and dependency boundaries

Runtime flow: **routes → services → repositories → ORM → database**.

- Routes handle HTTP concerns and call services. Keep business rules and direct database queries out of routes.
- Services own business behavior and define the narrow persistence contracts they need, colocated with the owning service or feature. Services must not import concrete repositories, ORM clients, or ORM-specific types and query APIs.
- Repository implementations depend on those service-owned contracts and use the ORM to fulfill them. Map storage representations to service-facing types at this boundary so ORM details do not leak into business logic.
- `app.ts` acts as the composition root: construct concrete dependencies, inject repositories into services, and register routes and middleware. Keep business rules out of this wiring.
- Middleware owns cross-cutting request behavior. Keep feature-specific business decisions in services.
- Configuration owns environment parsing and validation. Pass validated configuration to consumers rather than scattering environment reads across layers.
- Keep feature-specific types and helpers with their owners. Use shared `types/` and `utils/` only when multiple modules actually need them.

Runtime calls into repositories do not mean services depend on repository implementations: service-owned contracts provide the Dependency Inversion boundary. Review the remaining SOLID principles using the requirements in [SKILL.md](../SKILL.md).

## Tooling adaptations

Follow the selected ORM's conventions for schema files, models, generated clients, migrations, and seeds; these may live outside `src/persistence/`. Record how those locations map to the responsibilities above when reviewing an alternative layout. Do not duplicate schemas or generated models to match the diagram.

If the application uses a database driver or query builder instead of an ORM, initialize it in the persistence layer and keep the same repository boundary. Adapt file names and locations to established application conventions while preserving ownership and dependency direction.
