# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

This is a multi-context repo: each submodule is its own context.

- **`GLOSSARY-MAP.md`** at the root: it points at one `GLOSSARY.md` per context. Read each one relevant to the topic.
- **`<submodule>/GLOSSARY.md`**: that project's terms.
- **`<submodule>/docs/adr/`**: decisions about that project. Read the ADRs that touch the area you're about to work in.
- **`docs/adr/`**: decisions that span projects. The root `docs/` is itself a submodule (`GetCommunity/docs`, public), which also holds these agent docs in `docs/agents/`.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

```
/
├── GLOSSARY-MAP.md                    ← in roots (public)
├── docs/adr/                          ← cross-project decisions, in the docs submodule (public)
├── apps/
│   └── backend/
│       ├── GLOSSARY.md
│       └── docs/adr/                  ← backend decisions
└── packages/
    └── gc-validators/
        ├── GLOSSARY.md
        └── docs/adr/
```

Write a term or decision in the submodule it belongs to and commit it there. `GLOSSARY-MAP.md` and the root `docs/adr/` are public: keep private project details in the private submodule.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in the relevant context's `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
