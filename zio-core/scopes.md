# Scopes and resources

## `Cached` and `ScopedRef` (2026-12-27)

- `acquire.provideEnvironment(env)` with an `env` read inside a `Scope` captures that outer `Scope`, which wins over the
  one given later for a single value. `Cached` kept each refreshed connection open that way
  (https://github.com/zio/zio/issues/11568). Provide it with `env.add[Scope](valueScope)` instead.
- For a holder whose value changes, fork one scope at creation and a child of it for each value. A child forked directly
  from the enclosing scope at a refresh closes before the resources created after the holder, which may still use it.
- Release-then-acquire suits exclusive resources (`ScopedRef`), acquire-then-release suits a cache that promises to keep
  its previous value (`Cached`). After a failed `set`, `ScopedRef#get` dies in 2.2: it is a `UIO`, and the methods
  generated for reloadable services may have no error type (https://github.com/zio/zio/issues/11559).
