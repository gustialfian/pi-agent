---
name: ui-automation-contract
description: "UI automation contract: use when adding stable data-testid attributes, typed UI registries, entity-scoped Playwright locators, or a frontend contract for application-specific CLI automation."
---

# UI automation contract

Treat the automation interface as a public API: stable semantic identifiers, typed logical paths, and separately identified domain entities.

## 1. Discover and bound the migration

Inspect the frontend framework, TypeScript configuration, module resolution, package boundaries, component conventions, existing selectors, E2E setup, and package scripts. Search for an existing automation registry and its consumers; extend it when present.

Select the requested feature scope. Prioritize interaction points: authentication, navigation, forms, mutations, entity lists, dialogs, and observable success/error states. Use actual application domains.

**Complete when:** every selected interaction has a known component, existing selector/consumer inventory, and intended contract entry; the registry location and verification commands follow the project's architecture.

## 2. Establish the portable contract

Create or extend a runtime-independent TypeScript registry. Use `src/automation/` for a standalone frontend when consistent with its conventions; use an existing shared package boundary in a monorepo.

For registry types, runtime resolution, and entity attributes, read [contract.md](contract.md) before implementing this step.

- Use nested semantic keys and literal string leaves with `as const`.
- Derive `TestId` and dotted `UIPath` unions from the registry.
- Keep keys nonempty and dot-free; keep IDs nonempty and unique unless a compatibility alias is explicitly documented.
- Keep IDs stable across layout, styling, copy, and entity instances.
- Export the contract without importing components or browser-only modules.
- Resolve paths through own properties and require a string leaf. Validate external strings at runtime before accepting them as paths.

**Complete when:** selected paths resolve to their intended IDs, invalid external paths are rejected, and positive and negative type fixtures compile under the project's configuration.

## 3. Instrument the selected components

Import registry identifiers at meaningful interaction points. Preserve component interfaces, behavior, accessibility, and state management.

For repeated domain entities, use a structural `data-testid` plus `data-entity-type` and `data-entity-id`. Derive entity types from the existing domain schema where practical; otherwise declare only actual domains. Choose stable, non-sensitive identifiers and keep entity IDs separate from test IDs.

Scope repeated actions to their parent entity. Repeated DOM instances of one registry ID are valid; duplicate registry definitions are a separate validation concern.

Keep existing public identifiers and metadata compatible. Before replacing any, inventory consumers and plan their migration; prefer additive changes. Limit edits to the selected feature.

**Complete when:** every selected interaction uses its registry entry and every selected entity container carries correct metadata, without unrelated frontend changes.

## 4. Connect automation consumers

If Playwright exists, reuse its configuration and selector attribute. If test execution is requested and no setup exists, add only the necessary tooling. Otherwise leave Playwright installation out of scope.

When implementing Playwright helpers, read [playwright.md](playwright.md). Provide typed path locators and entity-scoped locators for repeated elements. Use auto-waiting and explicit assertions.

Keep contract exports consumable from Node.js. Implement CLI behavior or a persistent browser process only when explicitly requested.

**Complete when:** applicable consumers resolve logical paths through the shared resolver, repeated entity selection is unambiguous, and the contract can be imported independently of frontend runtime code.

## 5. Validate and document

Add checks appropriate to the selected scope:

- Flatten the registry and validate keys, leaf values, and duplicate IDs.
- Test valid paths, unknown paths, object-valued paths, and prototype-property attempts.
- Check TypeScript acceptance of valid paths and rejection of invalid ones.
- In applicable E2E states, assert required elements and correct entity metadata.
- Exercise entity selection with multiple rows, duplicate display names, and IDs requiring escaping.
- Run relevant existing tests, type checks, lint, and configured Playwright tests using actual project scripts.

If ESLint enforcement is appropriate, follow existing conventions and provide a migration plan for hardcoded IDs rather than breaking unrelated code.

Document the selected paths, entity metadata, compatibility aliases, and remaining migration scope in the project's existing documentation location.

**Complete when:** each selected contract behavior has applicable validation, executed checks have recorded outcomes, and unavailable checks have explicit reasons. Report failures rather than treating them as passes.

## Completion report

Report created/modified files, domains and paths added, components instrumented, tests and validation outcomes, remaining migration work, and compatibility risks. Keep the report proportional to the selected scope.
