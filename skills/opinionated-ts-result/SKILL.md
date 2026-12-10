---
name: opinionated-ts-result
description: Model expected operation failures as precise TypeScript values and compose them with `@opinionated-ts/result`.
trigger: When designing, implementing, reviewing, or explaining TypeScript error handling with `@opinionated-ts/result`.
---

# Modeling operation outcomes with Result

Use `@opinionated-ts/result` to make expected operation failures explicit in function return types. Keep unexpected programming defects, broken invariants, and bugs as exceptions; a `Result` type does not describe exceptions thrown by a function.

## Define the failure contract

A result is a discriminated union:

```ts
import type { FailureValue } from "@opinionated-ts/result";

type Success<T> = { ok: true; value: T };
type Failure<E> = { ok: false; error: E };
type Result<T, E = Error> = [FailureValue<E>] extends [never] ? never : Success<T> | Failure<E>;
```

A failure payload must be a concrete, non-nullish value. It may be an `Error`, string, number, object, or another concrete value; it does not have to extend `Error`. The package's `FailureValue<E>` type rejects `any`, `unknown`, `null`, `undefined`, and unions that may contain nullish values.

Do not expose a caught `unknown` value directly as an operation's failure contract. Translate it into the specific failure callers are expected to handle.

## Create results with the public constructors

Use `ok(value)` for success and `error(failure)` for failure:

```ts
import { error, ok } from "@opinionated-ts/result";

class UserNotFoundError extends Error {
  readonly code = "USER_NOT_FOUND";
}

function findUser(id: string) {
  const user = users.get(id);

  if (!user) {
    return error(new UserNotFoundError());
  }

  return ok(user);
}
```

Let TypeScript infer the success and concrete failure types from the returned branches. Preserve those failure unions across layers instead of widening them to `Error`.

The constructors have distinct behavior:

- `ok(value)` normalizes its input. Plain values become successes, nested successes are recursively flattened, and a failure nested inside a success is returned as a failure.
- `error(value)` wraps a concrete non-nullish failure value. When passed an existing failure, it returns that failure unchanged.

Use `normalizeResult(value)` when normalization is needed explicitly. Do not import or recommend the package's internal `success` or `failure` helpers; they are not part of its public API.

## Infer first; declare contracts intentionally

Prefer inference from `ok()` and `error()` when it accurately expresses the function's return contract.

Use an explicit `Result<T, E>` return type when it documents a deliberate public contract, stabilizes an API boundary, or expresses a relationship inference cannot preserve. For conditional APIs, use overloads only when callers need different return types based on their arguments and the implementation's inferred type cannot express that relationship.

Keep failure types concrete. Do not annotate every function as `Result<T, Error>` when it can expose the actual failure classes or values.

## Narrow results safely

Use `isSuccess()` and `isFailure()` to narrow result branches:

```ts
import { isFailure, isSuccess } from "@opinionated-ts/result";

const result = findUser(userId);

if (isSuccess(result)) {
  return result.value;
}

return handleUserFailure(result.error);
```

The guards are structural checks. They require a non-null object, the matching payload property, and the corresponding `ok` discriminator. They do not validate the payload's runtime type or validate arbitrary external data.

When `isFailure()` receives `unknown`, the narrowed `error` remains `unknown`. When it receives a typed `Result<T, E>`, the known `E` is preserved. Validate untrusted data separately before relying on its contents.

Normalization and guards recognize results by shape. An ordinary domain object with `ok: true` and `value`, or `ok: false` and `error`, can be interpreted as a result. Avoid those shapes for domain objects that must remain ordinary data.

## Propagate or translate failures intentionally

When a layer does not change the meaning of a failure, return the existing failure unchanged. This preserves its identity and concrete type.

Translate a failure only when the current layer intentionally changes the contract exposed to its caller, such as hiding an internal detail or replacing a lower-level failure with a domain-level one. Preserve the original value as `cause` when that is appropriate. Do not reconstruct or wrap failures merely because they crossed a layer.

At the boundary that owns the decision, handle the concrete failure union exhaustively:

```ts
if (isFailure(result)) {
  switch (result.error.code) {
    case "USER_NOT_FOUND":
      return handleNotFound(result.error);

    case "USER_BLOCKED":
      return handleBlocked(result.error);

    default:
      result.error.code satisfies never;
  }
}
```

Use literal error codes and `satisfies never` when the union supports exhaustive checking. Map the final result to the required external representation there, such as an HTTP response, CLI exit status, or UI state.

## Adapt exception-based operations at narrow boundaries

Use `tryResult()` for synchronous callbacks that may throw:

```ts
const result = tryResult(
  () => JSON.parse(input),
  (cause) => new InvalidInputError("Invalid JSON", { cause }),
);
```

Use `tryResultAsync()` for callbacks that return promises and may reject:

```ts
const result = await tryResultAsync(
  () => fetchUser(userId),
  (cause) => new UserLoadFailedError("Could not load the user", { cause }),
);
```

Both helpers normalize successful returned values. Their exception behavior differs:

- `tryResult()` is synchronous and does not await a returned promise. A returned promise is the success value; a later rejection is not caught.
- `tryResultAsync()` awaits the returned promise and converts its rejection using the same rules as a synchronous throw.

Without a mapper, a thrown or rejected non-nullish value is preserved as a failure, even when it is not an `Error`. A thrown or rejected `null` or `undefined` cannot be a failure payload, so the helper throws or rejects with `NullishFailureError`, preserving the original value as `cause`.

Provide a mapper when the caught value must become the specific failure promised by the operation. The mapper receives the original value as `unknown` and must return a concrete, non-nullish failure value. If it returns an existing failure, that failure is preserved. If the mapper throws, its exception propagates; it is not caught and converted again. The helper relies on TypeScript for the mapper contract and does not validate unsafe or untyped return values at runtime.

When both the caught value and the mapped value are `Error` instances, the helper copies the original stack to the mapped error by default when the original stack exists. Pass `{ inheritStack: false }` as the third argument to disable this behavior.

Keep these adapters around the smallest operation that genuinely has an exception-based contract. Do not wrap broad business logic merely to turn programming defects into ordinary failures.

## Public API

The package exports `ok`, `error`, `isSuccess`, `isFailure`, `normalizeResult`, `tryResult`, `tryResultAsync`, `NullishFailureError`, `NULLISH_FAILURE_ERROR_MESSAGE`, and the types `Success`, `Failure`, `FailureValue`, `Result`, `Normalize`, and `NormalizedResult`.
