# Web UI contract integration for verification CLIs

For stable IDs, typed logical paths, runtime resolution, entity metadata, and Playwright locators, follow [ui-automation-contract](../../ui-automation-contract/SKILL.md), [contract.md](../../ui-automation-contract/contract.md), and [playwright.md](../../ui-automation-contract/playwright.md). These are the authoritative implementation references; keep the verification CLI on the same contract as the frontend and tests.

## Decide before instrumenting

- **Registry exists.** Reuse it and document its actual path in the verification guide. Preserve compatibility with existing consumers.
- **No registry.** Propose the contract and get user approval before changing product components. Until approved, use accessible roles and names and record the missing contract in the guide's Maintenance section.
- **Scope.** Instrument only interactions and observable states required by the seeded feature recipes.

## Connect the CLI

Accept logical paths at the command boundary and validate them with `parseUIPath` before resolving IDs. Use the shared resolver and entity-scoped Playwright helpers rather than implementing separate traversal or selector logic.

If generic CLI actions need capability metadata, maintain a separate typed mapping keyed by `UIPath`, compatible with the existing registry. Validate supported actions before touching the page. Keep action metadata separate from the string-leaf contract; extend an existing metadata convention when the project already has one.

Provide an `inspect <path>` command that reports the logical path, resolved test ID, and supported actions. Entity commands should select a record by stable identity, then scope the action to that entity container.

Check that the contract imports in the CLI's actual Node.js runtime; TypeScript path mappings alone do not establish runtime resolution. Confirm production builds retain the contract attributes when verification targets deployed builds.

## Document maintenance

Name the registry, resolver, applicable validation tests, and any lint enforcement in the guide's Maintenance section. Changes to public paths or IDs require coordinated updates to consumers and feature recipes. Record remaining selector migration and compatibility risks.
