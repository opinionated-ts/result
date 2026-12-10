---
name: opinionated-ts-result
description: "Use when implementing, reviewing, or explaining TypeScript code with `@opinionated-ts/result` to represent expected operation failures as typed values, adapt exception-based boundaries, propagate or translate failures, and handle failure unions exhaustively."
---

# @opinionated-ts/result

`@opinionated-ts/result` represents expected operation failures explicitly as typed `Result` values. It does not replace exceptions for unexpected defects or programming errors.

The API is:

- `ok(value)` — success.
- `error(error)` — failure.
- `isSuccess(result)` — narrows to success.
- `isFailure(result)` — narrows to failure.

## Result shape

```ts
import type { FailureValue } from "@opinionated-ts/result";

type Success<T> = { ok: true; value: T };
type Failure<E = Error> = { ok: false; error: E };
type Result<T, E = Error> = [FailureValue<E>] extends [never] ? never : Success<T> | Failure<E>;
```

`E` does not have to extend `Error`. It must be a concrete, non-nullish value type; strings, numbers, objects, and custom errors are all valid. The package enforces this with `FailureValue<E>`, which rejects `any`, `unknown`, `null`, `undefined`, and unions that may contain nullish values.

Normally, let `ok()` and `error()` infer the concrete success and failure types:

```ts
function validateUser(user: User) {
  if (user.blocked) {
    return error(new UserBlockedError());
  }

  return ok(user);
}
```

An explicit `Result<T, E>` return type is useful when it documents a deliberate public contract, stabilizes an API boundary, or expresses a relationship that inference cannot preserve. For conditional APIs, check inference first; use overloads when callers need distinct return types based on their arguments and an inferred implementation signature cannot express that relationship. Do not add annotations that only repeat what TypeScript already knows.

## Expected failures and exceptions

Use `Result` for expected operation failures that callers can handle. Unexpected programming defects, invariant violations, and bugs should remain exceptions; do not convert every possible defect into an ordinary failure.

Use `error()` with a concrete failure value. It may be an `Error`, but it does not have to be:

```ts
return error(new UserNotFoundError());
return error({ kind: "not-found", id } as const);
```

Do not expose a generic caught value as the operation's public contract:

```ts
return error(cause); // `cause` is unknown and is not a valid failure type.
```

Translate an external or generic cause into the specific failure callers should handle:

```ts
try {
  const user = await database.findUser(id);

  if (!user) {
    return error(new UserNotFoundError());
  }

  return ok(user);
} catch (cause) {
  return error(new UserLoadFailedError("Could not load user.", { cause }));
}
```

Keep exception boundaries narrow. TypeScript does not track thrown exceptions, and a `Result<T, E>` return annotation only describes returned values.

## Adapting exception-based operations

Use `tryResult()` or `tryResultAsync()` when an operation can throw or reject:

```ts
const result = await tryResultAsync(
  () => database.findUser(id),
  (cause) => new UserLoadFailedError("Could not load user.", { cause }),
);
```

`tryResult()` is synchronous and does not await returned promises. A promise returned by its factory becomes the value inside `Success`; a later rejection is not captured. Use `tryResultAsync()` when the factory returns a promise because it awaits the operation and adapts rejections.

The optional mapper receives the original caught value as `unknown`. Its return value is passed to `error()`, so an existing `Failure` is preserved. The mapper must return a concrete, non-nullish value; TypeScript checks this contract, but the helper does not validate untyped values or unsafe casts at runtime. If the mapper throws, that exception propagates. Without a mapper, non-nullish thrown/rejected values are preserved as failures; `null` and `undefined` cause `NullishFailureError` to be thrown or returned as a rejected promise.

When both the caught value and the mapped value are `Error` instances, the helper copies the original error stack to the mapped error by default if the original stack exists. Pass `{ inheritStack: false }` as the third argument to disable this behavior.

## Consuming Results

Use the exported guards rather than checking `result.ok` manually:

```ts
const result = await operation();

if (isSuccess(result)) {
  return process(result.value);
}

return handleFailure(result.error);
```

Propagate failures unchanged when appropriate:

```ts
const result = await operation();

if (isFailure(result)) {
  return result;
}

return process(result.value);
```

## Structural guards and normalization

`isSuccess()` and `isFailure()` identify results structurally from their discriminator and payload property. They do not validate the runtime type of the payload. When an arbitrary `unknown` value passes `isFailure()`, its `error` remains `unknown`; validate untrusted external data separately before relying on it.

`ok()` normalizes its input: plain values become successes, nested successes are recursively flattened, and a failure nested inside a success is returned as the failure. `normalizeResult()` provides the same normalization explicitly. Recognition is structural, so an ordinary domain object with `ok: true` and `value`, or `ok: false` and `error`, can be interpreted as a result. Choose a different domain-object shape when that collision is possible.

## Propagation and translation

Propagate a failure unchanged when the current layer does not change its meaning:

```ts
async function getUser(id: string) {
  const result = await loadUser(id);

  if (isFailure(result)) {
    return result;
  }

  return validateUserAccess(result.value);
}
```

Translate only when the current layer intentionally changes its meaning:

```ts
if (isFailure(result)) {
  return error(
    new ApplicationLoadError("Unable to load user.", {
      cause: result.error,
    }),
  );
}
```

Do not reconstruct or wrap failures without a semantic reason.

## Exhaustive handling

Keep the inferred error union precise until the boundary:

```ts
if (isFailure(result)) {
  switch (result.error.code) {
    case "NOT_FOUND":
      return handleNotFound(result.error);

    case "BLOCKED":
      return handleBlocked(result.error);

    case "LOAD_FAILED":
      return handleLoadFailed(result.error);

    default:
      result.error.code satisfies never;
      return handleUnexpectedError(result.error);
  }
}
```

`satisfies never` is a compile-time exhaustiveness check: adding a new error to the union requires a corresponding case.

The runtime fallback is separate protection for values that violate the TypeScript contract, such as untyped code, unsafe casts, malformed values, or incompatible implementations.

At an external boundary, map the final `Result` to the required representation:

```ts
const result = await getUser(userId);

if (isSuccess(result)) {
  return Response.json(result, { status: 200 });
}

logError(result.error);

switch (result.error.code) {
  case "NOT_FOUND":
    return Response.json(result, { status: 404 });

  case "BLOCKED":
    return Response.json(result, { status: 403 });

  case "LOAD_FAILED":
    return Response.json(result, { status: 500 });

  default:
    result.error.code satisfies never;

    return Response.json(
      error(
        new UnexpectedApplicationError({
          cause: result.error,
        }),
      ),
      { status: 500 },
    );
}
```

Expected failures stay inside `Result`; constructors infer concrete types; failures are propagated unchanged unless translation is required; final consumers handle the union exhaustively.

## Flow

```text
operation
   ↓
inferred Result
   ↓
propagate / translate
   ↓
inferred Result
   ↓
boundary
   ↓
exhaustive handling
```

## Related & Optionally

Optionally, see the [`@opinionated-ts/result`](https://github.com/opinionated-ts/result) repository for more in-depth guidance about the package, only if this skill does not answer your question or you need additional details.

For typed errors with exact, automatic type inference, optionally pair `@opinionated-ts/result` with `@opinionated-ts/error-factory` when available.
