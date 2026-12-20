# Project Guidance

## Observable Behavior

- `Result<T, E>` is a discriminated union of `{ ok: true, value }` and `{ ok: false, error }`.
- Failure payloads must be concrete and non-nullish, but do not have to extend `Error`.
- `ok()` and `normalizeResult()` recursively flatten nested successes and preserve failures nested within successes.
- Result recognition is structural. `isSuccess()` and `isFailure()` check the discriminator and corresponding payload property; they do not validate arbitrary external payloads.
- When `isFailure()` receives `unknown`, the narrowed failure payload remains `unknown`. When it receives a typed `Result<T, E>`, preserve the known `E` type.
- `tryResult()` handles synchronous callbacks only. `tryResultAsync()` awaits its callback and handles rejections.

## Side Effect

- Both try helpers execute the supplied callback and convert thrown/rejected non-nullish values to failures unless a mapper is supplied.
- Throwing or rejecting with `null` or `undefined` without a mapper throws/rejects `NullishFailureError`.
- Mapper exceptions propagate; they are not converted into another failure.
- A sync helper returning a promise does not catch a later promise rejection.

## Constraints

- Prefer `Result` for expected operation failures that callers can handle; leave unexpected programming defects and invariant violations as exceptions.
- Keep exception adapters narrow. Do not wrap broad business logic in a try helper merely to turn every defect into a normal failure.
- Prefer inference from `ok()` and `error()`. Use explicit `Result<T, E>` signatures when they clarify a public contract or are needed for conditional/overloaded APIs.
- Preserve concrete failure unions across layers. Do not widen them to `Error` without a deliberate boundary reason.
- Propagate an existing failure unchanged unless the current layer intentionally changes the failure contract.
- Treat the guards as structural narrowing, not runtime schema validation. Validate untrusted external data separately.

## Why

The package makes expected failures visible in TypeScript return contracts while keeping the runtime representation small and composable.

## Additional Info

- `docs/getting-started.md` describes the result shape, failure payload constraints, inference, and structural normalization behavior.
- `docs/error-flow.md` describes failure propagation, translation, and exhaustive handling.
- `docs/try-results.md` documents the synchronous/asynchronous boundary adapters.
