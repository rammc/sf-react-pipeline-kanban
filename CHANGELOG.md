# Changelog

Notable changes to this project, newest first.

## 2026-12-27

### Security
- Updated all packages with known vulnerabilities, 107 findings in total. `npm audit` reports none in either project now.

### Changed
- GraphQL Code Generator 8. It creates the input types itself, so `graphql-codegen-typescript-operation-types` and `@graphql-codegen/typescript` are gone.
- Fields that can be empty are generated as `field: T | null` instead of `field?: T | null`. The app does not import these types.
- `@salesforce/ui-bundle` stays at 1.132.0, because the patch in `patches/` belongs to that version.
