# Getting Started

`@opinionated-ts/result` makes operation outcomes explicit as typed values.

The key benefit is the contract visible to the caller: **TypeScript can infer the exact success type and the exact failure types a function can return.**

That means callers do not have to read the implementation to discover which expected failures they need to handle.

[Documentation index](./index.md)

## Install

Install with your preferred package manager:

```bash
bun add @opinionated-ts/result

# pnpm add @opinionated-ts/result
# yarn add @opinionated-ts/result
# npm install @opinionated-ts/result
```

## Create a Result

A `Result` represents the outcome of an operation: either a success value or a failure value.

Use `ok()` for success and `error()` for failure:

```ts
import { error, ok } from "@opinionated-ts/result";

type User = {
  id: string;
  blocked: boolean;
};

class UserBlockedError extends Error {
  readonly code = "BLOCKED";
}

function validateUser(user: User) {
  if (user.blocked) {
    return error(new UserBlockedError());
  }

  return ok(user);
}
```

Both `ok()` and `error()` create `Result` values. TypeScript infers the concrete success and failure types from the values returned by the function.

A `Result<T, E = Error>` is a discriminated union of a success value and a failure value:

```ts
import type { FailureValue } from "@opinionated-ts/result";

type Success<T> = { ok: true; value: T };
type Failure<E = Error> = { ok: false; error: E };
type Result<T, E = Error> = [FailureValue<E>] extends [never] ? never : Success<T> | Failure<E>;
```

The failure type `E` is not restricted to `Error`. It can be any concrete, non-nullish value, including a string, number, object, or custom error class. The package enforces that constraint through `FailureValue<E>`: it rejects `any`, `unknown`, `null`, `undefined`, and unions that may contain nullish values. This keeps failure contracts specific without requiring every failure to inherit from `Error`.

For example, the `validateUser()` function above is inferred as a result with two possible outcomes:

```ts
{
  ok: true;
  value: User;
}
```

or:

```ts
{
  ok: false;
  error: UserBlockedError;
}
```

The value passed to `ok()` determines the success type, while the value passed to `error()` determines the failure type. TypeScript combines those possibilities automatically into the function's return type.

## Consume a Result

Use the exported guards to narrow the result:

```ts
import { isFailure, isSuccess } from "@opinionated-ts/result";

const result = validateUser(user);

if (isSuccess(result)) {
  return result.value;
}

return handleError(result.error);
```

`isSuccess()` narrows to the success branch and `isFailure()` narrows to the failure branch. These guards recognize the structural shape and discriminator; they do not validate the runtime type of a failure payload. When an arbitrary `unknown` value passes `isFailure()`, its `error` remains `unknown`; when the input already has a known `Result<T, E>` type, the concrete `E` is preserved. Validate untrusted external data separately before relying on its contents.

## Expected failures and exceptions

Use `Result` for expected operation failures: conditions the caller can reasonably handle, such as a missing user, invalid input, or denied access. Keep unexpected programming defects as exceptions. A `Result` return type describes returned values; TypeScript does not track exceptions thrown by a function.

When an external dependency throws or rejects, adapt that boundary and translate its cause into the failure the current operation promises:

```ts
class UserLoadFailedError extends Error {
  readonly code = "LOAD_FAILED";

  constructor(message: string, options?: ErrorOptions) {
    super(message, options);
  }
}

async function loadUser(id: string) {
  const query = await tryResultAsync(
    () => database.findUser(id),
    (cause) => new UserLoadFailedError("Could not load user.", { cause }),
  );

  if (isFailure(query)) {
    return query;
  }

  if (!query.value) {
    return error(new UserNotFoundError());
  }

  return ok(query.value);
}
```

Keep the exception boundary narrow. Do not wrap an entire business operation in a broad `try` helper just to make every defect look like an expected failure. Do not expose a generic caught value as the public failure contract; translate it into the concrete failure callers should handle.

## Inference and explicit contracts

Let TypeScript infer the success and failure union from return branches whenever that expresses the intended API clearly. An explicit `Result<T, E>` return type is appropriate when it documents a stable public contract or intentionally limits the failures exposed by a boundary:

```ts
function loadUser(id: string): Result<User, UserNotFoundError | UserLoadFailedError> {
  // Return ok(user) or error(specificError).
}
```

For conditional APIs, first check whether inference from the branches already preserves the relationship you need. Add overloads only when callers need different return types for different arguments and the inferred implementation signature cannot express that relationship:

```ts
import type { Result } from "@opinionated-ts/result";

import { error, ok } from "@opinionated-ts/result";

class SettingsError extends Error {}

type Theme = { mode: "light" | "dark" };
type Locale = { language: string };

declare const settings: { theme?: Theme; locale?: Locale };

function getSetting(key: "theme"): Result<Theme, SettingsError>;
function getSetting(key: "locale"): Result<Locale, SettingsError>;
function getSetting(key: "theme" | "locale"): Result<Theme | Locale, SettingsError> {
  if (key === "theme") {
    const setting = settings.theme;

    return setting === undefined ? error(new SettingsError()) : ok(setting);
  }

  const setting = settings.locale;

  return setting === undefined ? error(new SettingsError()) : ok(setting);
}
```

The overloads preserve the relationship between each argument and its return type. Avoid annotations or overloads that merely repeat what TypeScript already knows.

## Normalize nested results

`ok()` normalizes its input. A plain value becomes a success; nested successes are recursively flattened; and a failure nested inside a success is returned as the failure. Use this when a value may already be a `Result`. The package also exports `normalizeResult()` for explicit normalization. The internal `success()` constructor, by contrast, only wraps its value and is not part of the public API.

Recognition is structural: objects with `ok: true` and a `value` property, or `ok: false` and an `error` property, are treated as results. A domain value with the same shape can therefore be normalized as a result rather than wrapped as ordinary data. Use a different object shape when that collision is possible.

## Related guides

**Recommended next:**

- [Error Flow](./error-flow.md) — compose results across functions without losing their concrete failure types.

**Other guides:**

- [Try Helpers](./try-results.md) — adapt throwing or rejecting operations and translate caught values into concrete failures.
