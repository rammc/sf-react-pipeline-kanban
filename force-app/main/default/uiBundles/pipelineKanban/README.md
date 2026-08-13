# Pipeline Kanban (UI Bundle)

The React app behind Sales Pipeline Kanban, deployed to Salesforce as the
`pipelineKanban` UIBundle. Built with Vite, TypeScript, Tailwind, shadcn/ui
and the Salesforce UI Bundle SDK.

This directory only covers the day-to-day commands. Repo-level documentation
lives in [`docs/`](../../../../../docs): [SETUP](../../../../../docs/SETUP.md),
[ARCHITECTURE](../../../../../docs/ARCHITECTURE.md) and
[TEACHING-NOTES](../../../../../docs/TEACHING-NOTES.md).

## Run (development)

From this directory (`force-app/main/default/uiBundles/pipelineKanban`):

```bash
npm install
npm run dev            # Vite dev server, http://localhost:5173
npm run dev:design     # design mode with mock data
```

## Build

```bash
npm run build          # tsc -b && vite build -> dist/
```

## Deploy

From the SFDX project root (the directory with `sfdx-project.json`):

```bash
cd force-app/main/default/uiBundles/pipelineKanban && npm install && npm run build && cd -
sf project deploy start --source-dir force-app --target-org <alias>
```

## Test and lint

```bash
npm run test           # Vitest unit tests
npm run lint           # ESLint
```

There is no end-to-end suite in this repo.

## GraphQL codegen (optional)

Hand-written types are the default (see
[ARCHITECTURE](../../../../../docs/ARCHITECTURE.md)). With a connected org:

```bash
npm run graphql:schema
npm run graphql:codegen
```
