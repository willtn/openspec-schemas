# openspec-schemas

[![Validate schemas](https://github.com/willtn/openspec-schemas/actions/workflows/validate-schemas.yml/badge.svg?branch=main)](https://github.com/willtn/openspec-schemas/actions/workflows/validate-schemas.yml)

Custom [OpenSpec](https://github.com/Fission-AI/OpenSpec) workflow schemas.

Each schema is a self-contained bundle you copy into your project's
`openspec/schemas/<name>/` directory and select per change with
`--schema <name>`. A schema defines the artifact graph (which documents a
change produces and in what order) plus the instructions that drive each step.

## Schemas

| Schema | Purpose | Version |
|--------|---------|---------|
| [`superpowers-bridge`](./superpowers-bridge/) | Bridges OpenSpec's artifact governance with [obra/superpowers](https://github.com/obra/superpowers) execution skills (brainstorming, writing-plans, TDD-via-subagents, code review, finishing). Adds an evidence-first `retrospective` artifact. | `1.0.0` |

## Install

Each schema directory has its own `README.md` with a copy-paste Claude Code
prompt for one-shot installation, plus a manual `bash` alternative. See
[`superpowers-bridge/README.md#install`](./superpowers-bridge/README.md#install).

## Validation

[`.github/workflows/validate-schemas.yml`](./.github/workflows/validate-schemas.yml)
runs on every push and pull request: it installs the OpenSpec CLI, copies each
schema into a scratch project, and runs `openspec schema validate <name>` plus a
`openspec schemas` smoke test. Add new schemas to the workflow's `bridge` matrix.

To validate locally:

```bash
mkdir -p /tmp/oss-test/openspec/schemas
cp -R superpowers-bridge /tmp/oss-test/openspec/schemas/
cd /tmp/oss-test && openspec schema validate superpowers-bridge
```

## Attribution

`superpowers-bridge` is derived from
[JiangWay/openspec-schemas](https://github.com/JiangWay/openspec-schemas) (MIT).
See [NOTICE](./NOTICE) for the full attribution and the list of local
modifications.

## License

MIT — see [LICENSE](./LICENSE).
