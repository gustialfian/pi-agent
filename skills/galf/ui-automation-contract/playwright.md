# Playwright integration reference

Use existing configuration, import paths, and test fixtures. Confirm `getByTestId` reads the attribute instrumented by the application; reconcile any custom `testIdAttribute` centrally.

## Typed logical locators

```ts
import type { Locator, Page } from '@playwright/test';
import type { UIPath } from './ui-contract';
import { resolveUI } from './resolve-ui';

export function ui(root: Page | Locator) {
  return {
    get(path: UIPath) {
      return root.getByTestId(resolveUI(path));
    },
  };
}
```

Accepting a locator root allows actions to be scoped to an entity or dialog. Keep strict locator behavior: ambiguous matches should expose missing scope rather than be hidden with positional selection.

## Entity selection

Match metadata on the entity container itself. `filter({ has: ... })` searches descendants, so it cannot match an attribute on that same container.

For modern browser targets, escape arbitrary attribute values using the browser's CSS serializer:

```ts
import type { Page } from '@playwright/test';
import { UI } from './ui-contract';

export async function customerRow(page: Page, customerId: string) {
  const escaped = await page.evaluate(id => CSS.escape(id), customerId);
  return page.getByTestId(UI.customer.row).and(
    page.locator(
      `[data-entity-type="customer"][data-entity-id="${escaped}"]`,
    ),
  );
}
```

Verify `CSS.escape` and locator intersection support against the project's browser targets and Playwright version. Reuse an existing tested CSS serializer if available. `JSON.stringify` is JavaScript serialization, not CSS escaping.

```ts
const row = await customerRow(page, customerId);
await expect(row).toHaveCount(1);
await ui(row).get('customer.open').click();
```

Test multiple rows, duplicate display names, and IDs containing quotes, backslashes, or whitespace when the domain permits them. Assert the intended entity is selected, not merely that clicking succeeds.

## Locator and assertion policy

Prefer contract IDs, scoped entity locators, accessible roles/labels, then stable attributes. Use accessible locators to verify accessible behavior even when contract IDs locate the interaction.

Use auto-waiting and state assertions rather than fixed sleeps. Keep generated classes, positional selectors, and transient snapshot references outside the persistent contract.

Required-element checks belong to explicit route, permissions, and application-state fixtures. Assert success/error states following the relevant action; a registry entry need not appear in every DOM state.
