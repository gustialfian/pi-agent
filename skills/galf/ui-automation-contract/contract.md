# Contract implementation reference

Adapt names and imports to the application. The domain below is illustrative, not a feature to introduce.

## Registry and derived types

```ts
export const UI = {
  customer: {
    name: 'customer-name',
    save: 'customer-save',
    row: 'customer-row',
    open: 'customer-open',
  },
} as const;

export type DeepValue<T> =
  T extends string ? T :
  T extends Record<string, unknown> ? DeepValue<T[keyof T]> : never;

export type TestId = DeepValue<typeof UI>;

export type LeafPaths<T> = {
  [K in keyof T & string]:
    T[K] extends string ? K :
    T[K] extends Record<string, unknown> ? `${K}.${LeafPaths<T[K]>}` : never;
}[keyof T & string];

export type UIPath = LeafPaths<typeof UI>;
```

Keep this module free of framework and browser runtime dependencies. Verify recursive types against the installed TypeScript version.

## Trusted and external path resolution

One runtime traversal is the source of truth for both callers:

```ts
import { UI, type TestId, type UIPath } from './ui-contract';

function lookup(path: string): TestId {
  let current: unknown = UI;

  for (const part of path.split('.')) {
    if (
      !part ||
      typeof current !== 'object' ||
      current === null ||
      !Object.prototype.hasOwnProperty.call(current, part)
    ) {
      throw new Error(`Unknown UI element: ${path}`);
    }
    current = (current as Record<string, unknown>)[part];
  }

  if (typeof current !== 'string' || current.length === 0) {
    throw new Error(`Invalid UI element: ${path}`);
  }

  // Traversal reached a string leaf in this literal registry.
  return current as TestId;
}

export function resolveUI(path: UIPath): TestId {
  return lookup(path);
}

export function parseUIPath(input: unknown): UIPath {
  if (typeof input !== 'string') {
    throw new Error('UI path must be a string');
  }
  lookup(input);
  // Successful lookup proves this is a leaf path.
  return input as UIPath;
}
```

Use `parseUIPath` at CLI or other untrusted-input boundaries. Keep exact matching; normalization can conceal malformed input. Own-property traversal prevents inherited-property access; use no dynamic code execution.

## Entity attributes

```ts
import type { TestId } from './ui-contract';

// Prefer an existing shared domain type when it fits.
export type EntityType = 'customer';

export function automationEntity(
  testId: TestId,
  type: EntityType,
  id: string,
) {
  return {
    'data-testid': testId,
    'data-entity-type': type,
    'data-entity-id': id,
  };
}
```

Use the helper only for elements representing domain entities:

```tsx
<tr {...automationEntity(UI.customer.row, 'customer', customer.id)}>
  <td>{customer.name}</td>
  <td><button data-testid={UI.customer.open}>Open</button></td>
</tr>
```

Validate ID representation against the real domain. Avoid exposing sensitive identifiers or state merely to support automation.

## Registry validation

Flatten the registry into `{ path, testId }` entries. Reject empty or dotted keys, non-string leaves, empty IDs, and duplicate values except documented aliases. Use the existing ID convention or establish a documented one; keep logical paths and DOM identifier formats distinct.

Type fixtures should include a valid assignment and an invalid assignment guarded by `@ts-expect-error`. Ensure fixtures are included in the actual type-check command.
