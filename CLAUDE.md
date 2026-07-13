# CLAUDE.md

This repository is a catalog of custom OpenSpec workflow schemas. Each top-level
directory (e.g. `superpowers-bridge/`) is one self-contained schema bundle.

## Layout

- `<schema-name>/schema.yaml` — the artifact graph and per-step instructions (the contract).
- `<schema-name>/VERSION` — SemVer bundle release, scoped to the schema major in `schema.yaml`.
- `<schema-name>/templates/` — one markdown template per artifact the schema generates.
- `<schema-name>/README.md` — install, usage, and compatibility docs for that schema.
- `.github/workflows/validate-schemas.yml` — structural CI over every schema.

## Working here

- A schema is valid when `openspec schema validate <name>` passes against a project
  that has the bundle at `openspec/schemas/<name>/`. Validate locally before committing
  (see the repo README "Validation" section).
- When adding a new schema, add its name to the `bridge` matrix in
  `.github/workflows/validate-schemas.yml` and add a row to the repo README table.
- Editing a schema is prompt-layer work: most behavior lives in `schema.yaml`'s
  `instruction:` fields and the `templates/`. Keep template filenames in sync with the
  `template:`/`generates:` fields in `schema.yaml`.
- `superpowers-bridge` is derived from JiangWay/openspec-schemas (MIT); preserve the
  attribution in `LICENSE` and `NOTICE` when editing.
