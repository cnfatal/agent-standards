---
trigger: glob
globs: "**/*.go, **/go.mod"
description: Core Go coding rules for exported surface, package organization, dependency assembly, error flow, and naming.
---

# Go coding rules

Applies to any task that reads, writes, reviews, or refactors Go code. More
specific project rules take precedence when they conflict. Project-specific Go
conventions live in the owning repository's `AGENTS.md`.

For variadic options, completion and modernization checks, supported-version
migrations, formatting examples, and `xiaoshiai.cn/common/store` persistence
models, use the `go-engineering` skill.

## Exported surface

- Decide visibility from the package interface and caller value, not from file
  placement. Files organize one package implementation; crossing a file does
  not by itself justify exporting a declaration.
- Export a declaration when callers must name, construct, configure, embed,
  wrap, inspect, or branch on it as part of the supported package interface.
- Export built-in and default adapters as ordinary concrete types when they
  occupy an open interface seam. Make their zero value usable when practical,
  and have constructors return the concrete type so callers can compose or
  wrap it without losing capabilities.
- Prefer accepting interfaces and returning concrete types. Return an interface
  only when the concrete identity is intentionally outside the contract and
  exposing it would provide no supported caller operation.
- Keep compiled representations, parser state, reflection metadata, routing,
  merge machinery, caches, and other invariant-bearing implementation details
  unexported, even when several files in the package collaborate through them.
- Expose fields callers are expected to configure on exported structs. Keep
  fields private only when direct construction or mutation would bypass an
  invariant; document that invariant on the type or field.
- Export constructors and operations needed to use an exported type without
  duplicating package logic. Do not export implementation helpers merely to
  make package-internal reuse visible.
- Write Go code comments in English. Document every exported type, interface,
  function, method, constant, variable, and struct field at its declaration,
  including each interface method. Begin declaration comments with the declared
  name and explain its domain meaning and caller contract (references, units,
  sign rules, allowed values, zero or omitted semantics). Check all affected
  declarations and fields for missing or stale comments before completing a
  public-interface change.
- Treat every exported declaration as a compatibility commitment. Document it
  and test its observable behavior through an external-package test.

## Package organization

- Never create or use a Go `internal` package, and never place Go code under an
  `internal/` directory. This prohibition applies in all scenarios, including
  production code, tests, generated code, shared implementations, adapters,
  and development tooling. Put shared or implementation-specific code in a
  regular package whose name describes its responsibility.
- Organize files by owned behavior, not by declaration kind. A file named after
  its package is a conceptual entry point only; use it for package docs,
  primary domain types, and primary interface when cohesive.
- Do not create `types.go` by default; keep a type with the interface or
  behavior that owns it unless a substantial set of domain types is shared by
  several equally important implementations.
- Do not create generic `helper.go`, `helpers.go`, `misc.go`, or `utils.go`
  files. Keep a small helper with its primary caller; extract a file only for
  a named, cohesive responsibility such as `validation.go` or `pagination.go`.
- When a package owns an HTTP adapter, `api.go` may contain it and its route
  registration (`API` if HTTP is the only protocol adapter; `HTTPAPI` when
  multiple protocol adapters exist or are expected).
- Maintain strict implementation/test file pairs (`foo.go` and `foo_test.go`).
  Do not create a test file without its corresponding implementation file, or
  generic test files such as `extension_test.go`, `misc_test.go`, or
  `helpers_test.go`. When renaming, moving, splitting, merging, or deleting an
  implementation file, update its paired test file in the same change and check
  for orphaned `*_test.go` files before finishing.

## Entry points and dependency assembly

- Do not define `init()` functions in new code (including production code,
  tests, generated code, tools, and examples) and do not create global
  singleton package variables. Perform setup through explicit constructors
  called from the composition root (`Run`).
- Keep `cmd/...` limited to process configuration, context, logging, error
  reporting, and dispatch to `Run` or `Run<Role>`. Options contain
  configuration, not constructed dependencies; `context.Context` controls
  lifetime and is not a dependency container.
- Organize files by runtime or domain behavior rather than splitting
  mechanically by options, dependencies, constructors, or startup declarations.

## Core style and error flow

- Format Go source with `gofmt` (tabs in `.go` source; spaces in Markdown Go
  examples).
- Declare every local variable as close as possible to its first use.
- Name functions and methods by their complete domain operation or returned
  concept (avoid vague names such as `Process`, `Handle`, `Execute`,
  `Configuration`, or `Data`). Rename a function in the same change when its
  responsibility or return concept changes.
- Never write success-path checks such as `if err == nil` (including
  `if err == nil { ... } else { ... }`). Handle `err != nil` first—including
  expected errors such as not-found inside the `err != nil` branch—and let the
  successful path continue linearly.
- Keep short, readable declarations, literals (2–3 short fields), and call
  chains on one line; expand only when length, nesting, or comments harm
  readability.
- Keep function return lists small (typically `(T, error)` or
  `(T, func(), error)`). When a function would return four or more values,
  group the result into a named struct.
- Encapsulate resource cleanup and post-processing inside the producer as an
  opaque, idempotent `destroy`/`cleanup` callback (for example via
  `sync.OnceFunc`) or on the returned handle rather than returning internal
  paths, handles, or teardown flags for callers to clean up.
